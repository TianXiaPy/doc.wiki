# 根据 cuBLASMpGemm 反汇编确认 GPU 实现流程

> 目的：说明如何通过 `ldd`、`readelf`、`nsys`、`ncu`、`cuobjdump`、`nvdisasm` 等工具，分析 `cublasMpGemm` 的 GPU 执行流程、通信行为和底层 kernel 指令特征。

---

## 1. 结论概述

可以通过反汇编**部分确认** `cublasMpGemm` 的 GPU 实现细节，但不能只靠反汇编完整还原其整体实现流程。

```text
反汇编可以看到：
- 实际 GPU kernel 的 SASS 指令
- 是否使用 Tensor Core 指令
- 是否使用 FP64 FMA 指令
- 是否存在 load/store/reduction/atomic 等行为
- 某些 kernel 的底层访存和计算特征

反汇编很难直接看到：
- host 侧完整算法调度逻辑
- 通信阶段如何组织
- 是否使用 SUMMA / Cannon / GCannon / AllGather + GEMM / ReduceScatter 等整体算法
- stream 如何编排
- workspace 如何复用
- 不同 rank 之间如何交换 panel
```

推荐证据链：

```text
ldd / readelf       -> 确认链接了哪些库
Nsight Systems      -> 看整体 timeline、通信和计算顺序
Nsight Compute      -> 看具体 kernel 的性能指标
cuobjdump/nvdisasm  -> 看底层 SASS 指令
NCCL_DEBUG          -> 看通信拓扑和 collective 行为
```

---

## 2. 为什么不能只靠反汇编判断整体算法

`cublasMpGemm` 是闭源库，很多关键逻辑位于 host 侧：

```text
- rank 间如何通信
- 每轮使用哪个 panel
- A/B/C 子矩阵如何调度
- 是否通信计算 overlap
- 是否使用 NCCL collective
- 是否使用多个 CUDA stream
- 是否做 AllGather、ReduceScatter、AllReduce
- 是否根据矩阵尺寸和数据类型选择不同算法
```

反汇编更适合回答：

```text
这个 kernel 使用了什么指令？
这个 kernel 是计算 kernel 还是搬运 kernel？
有没有 Tensor Core 指令？
有没有 FP64 FMA 指令？
有没有 global load/store？
有没有 barrier、atomic、reduction？
```

但不适合单独回答：

```text
整个 cublasMpGemm 到底是不是 GCannon？
整个 cublasMpGemm 到底是不是 SUMMA？
每一轮 A/B panel 怎么通信？
```

---

## 3. 分析流程总览

推荐流程：

```text
Step 1: 查可执行文件链接库
Step 2: 查 libcublasMp.so 本身依赖
Step 3: 用 Nsight Systems 看整体执行流程
Step 4: 用 NCCL_DEBUG 看通信行为
Step 5: 用 Nsight Compute 分析具体 kernel
Step 6: 用 cuobjdump / nvdisasm 反汇编 kernel
Step 7: 综合 timeline + kernel + 通信日志推断实现流程
```

---

## 4. 查可执行文件实际链接了哪些库

```bash
EXE=./build/test/gemm/test_distributed_gemm

ldd $EXE | grep -Ei "cublasmp|cublas|cublaslt|nccl|cuda|mpi|ucc|ucx"
```

重点关注：

```text
libcublasMp.so
libcublas.so
libcublasLt.so
libnccl.so
libmpi.so
libcuda.so
libcudart.so
libucc.so
libucp.so
```

查看 ELF 中写死的 `NEEDED` 项：

```bash
readelf -d $EXE | grep -Ei "NEEDED|cublasmp|cublas|cublaslt|nccl|mpi|ucc|ucx"
```

定位 `libcublasMp.so` 路径：

```bash
ldd $EXE | grep -i cublasmp
```

或者：

```bash
find /usr /opt /usr/local -name "libcublasMp.so*" 2>/dev/null
```

---

## 5. 查 libcublasMp.so 本身的依赖

```bash
LIB_CUBLASMP=/path/to/libcublasMp.so

ldd $LIB_CUBLASMP | grep -Ei "mpi|cal|ucc|ucx|nccl|cublas|cuda"
```

查看直接依赖：

```bash
readelf -d $LIB_CUBLASMP | grep NEEDED
```

如果没有看到 `libmpi.so`，并不一定说明 cuBLASMp 不需要 MPI。更准确地说：

```text
cuBLASMp 本身可能不直接链接 MPI。
应用程序可能使用 MPI 来 bootstrap 通信句柄。
```

同时检查可执行文件：

```bash
ldd $EXE | grep -i mpi
readelf -d $EXE | grep -i mpi
nm -D $EXE 2>/dev/null | grep -i MPI_
```

---

## 6. 用 Nsight Systems 看整体 GPU 流程

`Nsight Systems` 是判断整体流程最关键的工具。它能看到：

```text
- CUDA kernel 调用顺序
- NCCL kernel 调用顺序
- cuBLAS API 调用
- MPI 调用
- 多 stream 是否 overlap
- 通信和计算是否重叠
```

推荐命令：

```bash
export NCCL_DEBUG=INFO
export NCCL_DEBUG_SUBSYS=INIT,GRAPH,COLL

nsys profile \
  -t cuda,nvtx,cublas,nccl,mpi \
  --mpi-impl=openmpi \
  --force-overwrite=true \
  -o cublasmp_gemm_trace \
  mpirun -np 4 ./build/test/gemm/test_distributed_gemm \
    --gtest_filter="*your_case*"
```

查看统计信息：

```bash
nsys stats cublasmp_gemm_trace.nsys-rep
```

如果不确定 MPI 类型，可以去掉 `--mpi-impl`：

```bash
nsys profile \
  -t cuda,nvtx,cublas,nccl,mpi \
  --force-overwrite=true \
  -o cublasmp_gemm_trace \
  mpirun -np 4 ./build/test/gemm/test_distributed_gemm \
    --gtest_filter="*your_case*"
```

---

## 7. Nsight Systems 中重点观察什么

### 7.1 kernel 调用顺序

重点看 timeline 中是否出现类似结构：

```text
NCCL communication -> GEMM kernel -> NCCL communication
```

这可能说明：

```text
先通信收集 A/B panel
然后执行 local GEMM
最后对 C 做规约或分发
```

如果出现：

```text
NCCL communication overlap GEMM kernel
```

说明可能有通信计算重叠。

### 7.2 是否存在 NCCL collective

关注：

```text
ncclKernel_AllGather
ncclKernel_ReduceScatter
ncclKernel_AllReduce
ncclKernel_Broadcast
ncclKernel_SendRecv
```

实际 kernel 名称可能不同，但通常会包含 `nccl` 字样。

### 7.3 多 stream 行为

关注：

```text
- GEMM kernel 在哪个 stream
- NCCL kernel 在哪个 stream
- 不同 stream 是否并发
- 是否存在大量 cudaStreamSynchronize / cudaEventSynchronize
```

---

## 8. 用 NCCL_DEBUG 看通信行为

```bash
export NCCL_DEBUG=INFO
export NCCL_DEBUG_SUBSYS=INIT,GRAPH,COLL

mpirun -np 4 ./build/test/gemm/test_distributed_gemm \
  --gtest_filter="*your_case*"
```

关注日志中：

```text
- NCCL 初始化信息
- rank 拓扑
- channel 数量
- 通信路径
- collective 类型
- 是否使用 P2P
- 是否跨 NUMA / PCIe / NVLink
```

更详细可以使用：

```bash
export NCCL_DEBUG=TRACE
```

`TRACE` 输出会非常多，建议只在小 case 上使用。

---

## 9. 用 Nsight Compute 分析具体 kernel

```bash
ncu \
  --target-processes all \
  --set full \
  --kernel-name regex:".*gemm.*|.*Gemm.*|.*matmul.*|.*Matmul.*" \
  -o cublasmp_gemm_ncu \
  mpirun -np 4 ./build/test/gemm/test_distributed_gemm \
    --gtest_filter="*your_case*"
```

如果 kernel 名称不包含 gemm/matmul，可以先用 `nsys` 找 kernel 名称，然后再传给 `ncu`。

重点指标：

```text
sm__throughput
dram__throughput
l1tex__throughput
smsp__inst_executed_pipe_tensor
smsp__inst_executed_pipe_fp64
smsp__inst_executed_pipe_fma
smsp__sass_thread_inst_executed_op_dadd_pred_on
smsp__sass_thread_inst_executed_op_dfma_pred_on
smsp__sass_thread_inst_executed_op_hmma_pred_on
```

不同数据类型关注点：

```text
double / complex double:
- 重点看 FP64 / DFMA 指令

float:
- 重点看 FP32 / FFMA 指令

half / bf16 / tf32:
- 重点看 Tensor Core / MMA / HMMA / WGMMA 指令
```

---

## 10. 使用 cuobjdump 反汇编动态库

定位库路径：

```bash
EXE=./build/test/gemm/test_distributed_gemm

LIB_CUBLASMP=$(ldd $EXE | grep -i libcublasMp | awk '{print $3}' | head -1)
LIB_CUBLAS=$(ldd $EXE | grep -i "libcublas.so" | awk '{print $3}' | head -1)
LIB_CUBLASLT=$(ldd $EXE | grep -i "libcublasLt.so" | awk '{print $3}' | head -1)

echo $LIB_CUBLASMP
echo $LIB_CUBLAS
echo $LIB_CUBLASLT
```

查看库中包含哪些 GPU code：

```bash
cuobjdump --list-elf "$LIB_CUBLASMP"
cuobjdump --list-elf "$LIB_CUBLAS"
cuobjdump --list-elf "$LIB_CUBLASLT"
```

dump SASS：

```bash
cuobjdump --dump-sass "$LIB_CUBLASMP" > libcublasMp.sass 2>/dev/null
cuobjdump --dump-sass "$LIB_CUBLAS" > libcublas.sass 2>/dev/null
cuobjdump --dump-sass "$LIB_CUBLASLT" > libcublasLt.sass 2>/dev/null
```

指定架构：

```bash
cuobjdump --dump-sass --gpu-architecture sm_80 "$LIB_CUBLAS" > libcublas_sm80.sass
```

---

## 11. 使用 nvdisasm 反汇编 cubin

`cuobjdump` 可以先抽取 cubin，然后用 `nvdisasm` 分析。

```bash
mkdir -p cubin_dump
cd cubin_dump

cuobjdump --dump-elf "$LIB_CUBLAS" 2>/dev/null
```

对抽出来的 cubin：

```bash
nvdisasm -g -c some_kernel.cubin > some_kernel.sass
```

`nvdisasm` 通常比直接 `cuobjdump --dump-sass` 更适合深入看控制流。

---

## 12. SASS 中常见指令关键词

```bash
grep -Ei "HMMA|MMA|WGMMA|DMMA|FFMA|DFMA|LDG|STG|BAR|MEMBAR|RED|ATOM" libcublas*.sass | head -100
```

| 关键词 | 含义 |
|---|---|
| `HMMA` | Tensor Core matrix multiply-accumulate，常见于 FP16 / TF32 / BF16 |
| `MMA` | Matrix multiply-accumulate |
| `WGMMA` | Hopper 架构上的 warp-group matrix multiply-accumulate |
| `DMMA` | double precision matrix multiply-accumulate，部分架构可能出现 |
| `FFMA` | FP32 fused multiply-add |
| `DFMA` | FP64 fused multiply-add |
| `LDG` | global memory load |
| `STG` | global memory store |
| `LDS` | shared memory load |
| `STS` | shared memory store |
| `BAR` | thread block 内同步 |
| `MEMBAR` | memory barrier |
| `RED` | reduction |
| `ATOM` | atomic 操作 |

---

## 13. 如何根据 profile 推断流程

### 13.1 AllGather + GEMM

Timeline 可能类似：

```text
NCCL AllGather
local GEMM
```

含义可能是：

```text
先把需要的 A 或 B panel 收集到本地
然后每个 rank 做 local GEMM
```

### 13.2 GEMM + ReduceScatter

Timeline 可能类似：

```text
local GEMM
NCCL ReduceScatter
```

含义可能是：

```text
每个 rank 先计算部分 C
然后通过 ReduceScatter 把结果规约并分发到目标 rank
```

### 13.3 AllGather + GEMM + ReduceScatter

Timeline 可能类似：

```text
NCCL AllGather
local GEMM
NCCL ReduceScatter
```

含义可能是：

```text
先收集 A/B panel
再进行 local GEMM
最后对 C 结果做规约和分发
```

### 13.4 通信和计算 overlap

Timeline 可能类似：

```text
stream 0: NCCL communication  [--------]
stream 1: GEMM kernel              [--------]
```

说明可能做了 pipeline：

```text
第 t 轮 GEMM 正在计算
第 t+1 轮 panel 正在通信
```

---

## 14. 如何判断是否是 GCannon

不能只通过某个 GEMM kernel 的 SASS 判断是否为 GCannon。

更可靠的判断依据：

```text
1. 每个 rank 每轮使用的 A/B block index 是否符合 GCannon 的错位规则
2. 通信是否主要是规则的环形移位 / 点对点交换
3. 是否没有明显的大规模 broadcast / allgather
4. 每轮 A/B 的 k index 是否一致
5. 每个 C(i,j) 是否遍历完整 k 维度
```

如果有源码或可加日志，可以在每轮打印：

```text
rank(i,j), iter=t:
A block = A(i, kA)
B block = B(kB, j)
```

正确条件：

```text
kA == kB
```

并且所有迭代中：

```text
kA / kB 覆盖完整 reduction block 集合
```

对于 GCannon，还应观察通信模式是否类似：

```text
A 沿进程行方向循环移动
B 沿进程列方向循环移动
```

---

## 15. 推荐证据链表

| 目标 | 工具 | 证据 |
|---|---|---|
| 确认可执行文件链接库 | `ldd`, `readelf` | 是否链接 `libcublasMp.so`, `libcublas.so`, `libnccl.so`, `libmpi.so` |
| 确认 cuBLASMp 库直接依赖 | `ldd libcublasMp.so`, `readelf -d` | 是否直接依赖 `libmpi.so`, `libnccl.so`, `libcublas.so` |
| 确认整体 GPU 流程 | `nsys` | kernel timeline、通信和计算顺序 |
| 确认通信行为 | `nsys`, `NCCL_DEBUG` | collective 类型、rank 拓扑、通信路径 |
| 确认 kernel 性能特征 | `ncu` | FP64、Tensor Core、访存吞吐、occupancy |
| 确认底层指令 | `cuobjdump`, `nvdisasm` | SASS 指令，如 `DFMA`, `HMMA`, `LDG`, `STG` |
| 推断算法流程 | 综合 timeline + 日志 + 矩阵分布 | AllGather+GEMM / GEMM+ReduceScatter / pipeline / 其他 |

---

## 16. 推荐命令合集

### 16.1 链接库检查

```bash
EXE=./build/test/gemm/test_distributed_gemm

echo "========== linked libs =========="
ldd $EXE | grep -Ei "cublasmp|cublas|cublaslt|nccl|mpi|cuda|ucc|ucx"

echo
echo "========== ELF needed =========="
readelf -d $EXE | grep -Ei "NEEDED|cublasmp|cublas|cublaslt|nccl|mpi|ucc|ucx"

echo
echo "========== MPI symbols =========="
nm -D $EXE 2>/dev/null | grep -i MPI_ | head
```

### 16.2 Nsight Systems

```bash
export NCCL_DEBUG=INFO
export NCCL_DEBUG_SUBSYS=INIT,GRAPH,COLL

nsys profile \
  -t cuda,nvtx,cublas,nccl,mpi \
  --force-overwrite=true \
  -o cublasmp_gemm_trace \
  mpirun -np 4 $EXE --gtest_filter="*your_case*"

nsys stats cublasmp_gemm_trace.nsys-rep
```

### 16.3 Nsight Compute

```bash
ncu \
  --target-processes all \
  --set full \
  --kernel-name regex:".*gemm.*|.*Gemm.*|.*matmul.*|.*Matmul.*" \
  -o cublasmp_gemm_ncu \
  mpirun -np 4 $EXE --gtest_filter="*your_case*"
```

### 16.4 反汇编

```bash
LIB_CUBLASMP=$(ldd $EXE | grep -i libcublasMp | awk '{print $3}' | head -1)
LIB_CUBLAS=$(ldd $EXE | grep -i "libcublas.so" | awk '{print $3}' | head -1)
LIB_CUBLASLT=$(ldd $EXE | grep -i "libcublasLt.so" | awk '{print $3}' | head -1)

cuobjdump --dump-sass "$LIB_CUBLASMP" > libcublasMp.sass 2>/dev/null
cuobjdump --dump-sass "$LIB_CUBLAS" > libcublas.sass 2>/dev/null
cuobjdump --dump-sass "$LIB_CUBLASLT" > libcublasLt.sass 2>/dev/null

grep -Ei "HMMA|MMA|WGMMA|DMMA|DFMA|FFMA|LDG|STG|RED|ATOM" libcublas*.sass | head -100
```

---

## 17. 报告中可以这样写

```markdown
不能仅根据 `cublasMpGemm` 的反汇编完整确认其 GPU 实现流程。反汇编可以用于确认底层 kernel 的 SASS 指令特征，例如是否使用 FP64 FMA、Tensor Core、global load/store、atomic 或 reduction 等操作。

为了推断 `cublasMpGemm` 的整体执行流程，需要结合 `Nsight Systems` 的 kernel timeline、`NCCL_DEBUG` 的通信日志、`Nsight Compute` 的 kernel 指标，以及 `cuobjdump/nvdisasm` 的 SASS 结果。通过这些信息可以分析其是否存在 AllGather、ReduceScatter、AllReduce、通信计算 overlap 等行为，但不能在缺少源码的情况下严格证明其完整内部算法实现。
```

---

## 18. 最终总结

```text
反汇编看 kernel 肌肉：
- 指令类型
- 访存方式
- 计算单元
- reduction / atomic / barrier

profile 看执行编排：
- 通信顺序
- kernel 顺序
- stream overlap
- rank 间行为
- collective 类型
```

简短结论：

```text
可以用反汇编辅助确认底层 GPU kernel 特征，
但不能仅靠反汇编完整确认 cublasMpGemm 的整体算法流程。
最可靠的方法是 nsys + ncu + cuobjdump/nvdisasm + NCCL_DEBUG 联合分析。
```
