# 什么是block-cyclic？
这个拼写有2部分含义，一是block，二是cyclic。 
**block表示数据不是按照1个1个元素的分，而是把数据切成一个个块，然后在分给每个进程。**
比如一个长度为 16 的数组，块大小 nb = 4，就切成：
block 0: 元素 0~3
block 1: 元素 4~7
block 2: 元素 8~11
block 3: 元素 12~15
**cyclic表示数据轮流分给不同的进程：**
比如有 3 个进程 P0, P1, P2：
block 0 → P0
block 1 → P1
block 2 → P2
block 3 → P0
block 4 → P1
block 5 → P2

**所以，block-cyclic表示先分块-再轮流分给不同的进程。**

# 为什么不是纯block，或者纯cyclic？
纯block，有点是数据连续，局部性好，缺点是负载不均衡；
纯cyclic，元素一个一个的分配给不同进程，有点是负载均衡，缺点是数据太碎，访存局部性差，通信开销大。

# 8x8矩阵，按照2x2切块，在2x2进程网格上的图
## 先把8x8块按照2x2切块，行方向有4个块，列方向也有4个块。
<img width="402" height="231" alt="image" src="https://github.com/user-attachments/assets/ea810cdb-8f2d-4d8b-ba3a-4124a8d92f87" />

## block cyclic 分配规则
对于块 (br, bc)：
owner = (br % 2, bc % 2)

# 块级别分布图
<img width="507" height="283" alt="image" src="https://github.com/user-attachments/assets/c1f5668b-ffcc-4e3b-b676-65fc218d2f82" />


这就是二维 block cyclic 的“棋盘轮转感”。

## 展开成 8×8 元素级别图
每个大格子对应一个 2×2 小块。
下面我把整个 8×8 矩阵按元素位置展开：
<img width="807" height="442" alt="image" src="https://github.com/user-attachments/assets/f9995d52-6402-4639-adff-d79be10ca1f2" />


# 最核心的公式
block_row = i / mb

block_col = j / nb

proc_row  = block_row % Pr

proc_col  = block_col % Pc

# 相关链接

推荐度 | 资料 | 为什么看
-- | -- | --
⭐⭐⭐⭐⭐ | ScaLAPACK Users’ Guide: The Two-dimensional Block-Cyclic Distribution | 最官方、最核心。直接解释 2D block-cyclic 是 ScaLAPACK dense matrix 的标准布局，包含进程网格、块大小 MB/NB、为什么比 1D 更平衡。(Netlib)
⭐⭐⭐⭐⭐ | ScaLAPACK Users’ Guide: Local Storage Scheme and Block-Cyclic Mapping | 你现在纠结的 “global block 怎么映射到本地内存 / local index” 就该看这个。它讲同一进程上的块如何在 local memory 里排列。(Netlib)
⭐⭐⭐⭐ | ScaLAPACK Users’ Guide: Example | 有具体例子，说明 1D/2D block-cyclic 是 block/cyclic distribution 的推广，适合配合手画 4×4、8×8 小矩阵理解。(Netlib)
⭐⭐⭐⭐ | Netlib ScaLAPACK project page | 官方入口。说明 ScaLAPACK 的核心思想包括 dense matrix 使用 block-cyclic distribution，以及它面向 distributed-memory linear algebra。(Netlib)
⭐⭐⭐⭐ | LAPACK Working Note / ScaLAPACK design paper | 更偏论文背景，讲为什么 block-cyclic 对 load balance、communication、scalability 重要。适合写文档或给算法设计找引用。(GWDG User)
⭐⭐⭐⭐ | Intel oneMKL: ScaLAPACK Array Descriptors | 很实用，官方解释 ScaLAPACK descriptor 里保存了 global matrix 到 process/memory location 的映射信息。适合理解 DESCINIT, LLD, MB, NB, RSRC, CSRC。(Intel)
⭐⭐⭐⭐ | NVIDIA cuBLASMp documentation | 如果你在做 NCCL + cuBLASMp / GPU distributed GEMM，这个最贴近你的场景。cuBLASMp 明确兼容 2D block-cyclic layout，并提供 PBLAS-like C API。(NVIDIA Docs)
⭐⭐⭐⭐ | cuBLASMp Getting Started / Introduction | NVIDIA 官方入门，说明 cuBLASMp 用 2D block-cyclic 做 load balancing，并保持与 PBLAS routines 的兼容。(NVIDIA Docs)
⭐⭐⭐ | NVIDIA nvmath-python distributed operand distribution | 讲 distributed dense linear algebra 时输入矩阵必须符合 cuBLASMp 支持的 PBLAS 2D block-cyclic distribution。适合看现代 API 怎么抽象 distribution。(NVIDIA Docs)
⭐⭐⭐ | SLATE Users’ Guide | SLATE 是更现代的 dense linear algebra 库，默认也使用类似 ScaLAPACK 的 2D block-cyclic tile distribution。适合对比传统 ScaLAPACK 和现代 tile/task-based 设计。(icl.utk.edu)
⭐⭐⭐ | MathWorks codistributor2dbc | 文档比较直观，讲 2-D block-cyclic codistributor 如何按矩形 worker grid 和 block size 分布二维矩阵。适合快速看概念图和 API 表达。(MathWorks)
⭐⭐⭐ | Berkeley CS267 / Demmel lecture notes | 学术课件风格，讲 1D vs 2D block cyclic 对并行度和 Gaussian elimination 的影响。适合理解“为什么不是简单按行/列切”。(people.eecs.berkeley.edu)

</body></html><!--EndFragment-->
</body>
</html>| 推荐度   | 资料                                                                        | 为什么看                                                                                                                                                 |
| ----- | ------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| ⭐⭐⭐⭐⭐ | **ScaLAPACK Users’ Guide: The Two-dimensional Block-Cyclic Distribution** | 最官方、最核心。直接解释 2D block-cyclic 是 ScaLAPACK dense matrix 的标准布局，包含进程网格、块大小 MB/NB、为什么比 1D 更平衡。([[Netlib](https://www.netlib.org/scalapack/slug/node75.html?utm_source=chatgpt.com)][1])                                               |
| ⭐⭐⭐⭐⭐ | **ScaLAPACK Users’ Guide: Local Storage Scheme and Block-Cyclic Mapping** | 你现在纠结的 “global block 怎么映射到本地内存 / local index” 就该看这个。它讲同一进程上的块如何在 local memory 里排列。([[Netlib](https://www.netlib.org/scalapack/slug/node76.html?utm_source=chatgpt.com)][2])                                                      |
| ⭐⭐⭐⭐  | **ScaLAPACK Users’ Guide: Example**                                       | 有具体例子，说明 1D/2D block-cyclic 是 block/cyclic distribution 的推广，适合配合手画 4×4、8×8 小矩阵理解。([[Netlib](https://www.netlib.org/scalapack/slug/node78.html?utm_source=chatgpt.com)][3])                                                       |
| ⭐⭐⭐⭐  | **Netlib ScaLAPACK project page**                                         | 官方入口。说明 ScaLAPACK 的核心思想包括 dense matrix 使用 block-cyclic distribution，以及它面向 distributed-memory linear algebra。([[Netlib](https://www.netlib.org/scalapack/?utm_source=chatgpt.com)][4])                            |
| ⭐⭐⭐⭐  | **LAPACK Working Note / ScaLAPACK design paper**                          | 更偏论文背景，讲为什么 block-cyclic 对 load balance、communication、scalability 重要。适合写文档或给算法设计找引用。([[GWDG User](https://wwwuser.gwdguser.de/~parallel/parallelrechner/scalapack/lawns/lawn80.pdf?utm_source=chatgpt.com)][5])                                                 |
| ⭐⭐⭐⭐  | **Intel oneMKL: ScaLAPACK Array Descriptors**                             | 很实用，官方解释 ScaLAPACK descriptor 里保存了 global matrix 到 process/memory location 的映射信息。适合理解 `DESCINIT`, `LLD`, `MB`, `NB`, `RSRC`, `CSRC`。([[Intel](https://www.intel.com/content/www/us/en/docs/onemkl/developer-reference-c/2023-0/scalapack-array-descriptors.html?utm_source=chatgpt.com)][6])     |
| ⭐⭐⭐⭐  | **NVIDIA cuBLASMp documentation**                                         | 如果你在做 NCCL + cuBLASMp / GPU distributed GEMM，这个最贴近你的场景。cuBLASMp 明确兼容 2D block-cyclic layout，并提供 PBLAS-like C API。([[NVIDIA Docs](https://docs.nvidia.com/cuda/cublasmp/index.html?utm_source=chatgpt.com)][7])                  |
| ⭐⭐⭐⭐  | **cuBLASMp Getting Started / Introduction**                               | NVIDIA 官方入门，说明 cuBLASMp 用 2D block-cyclic 做 load balancing，并保持与 PBLAS routines 的兼容。([[NVIDIA Docs](https://docs.nvidia.com/cuda/cublasmp/getting_started/index.html?utm_source=chatgpt.com)][8])                                                |
| ⭐⭐⭐   | **NVIDIA nvmath-python distributed operand distribution**                 | 讲 distributed dense linear algebra 时输入矩阵必须符合 cuBLASMp 支持的 PBLAS 2D block-cyclic distribution。适合看现代 API 怎么抽象 distribution。([[NVIDIA Docs](https://docs.nvidia.com/cuda/nvmath-python/latest/distributed-apis/distribution.html?utm_source=chatgpt.com)][9])          |
| ⭐⭐⭐   | **SLATE Users’ Guide**                                                    | SLATE 是更现代的 dense linear algebra 库，默认也使用类似 ScaLAPACK 的 2D block-cyclic tile distribution。适合对比传统 ScaLAPACK 和现代 tile/task-based 设计。([[icl.utk.edu](https://icl.utk.edu/files/publications/2020/icl-utk-1664-2020.pdf?utm_source=chatgpt.com)][10]) |
| ⭐⭐⭐   | **MathWorks codistributor2dbc**                                           | 文档比较直观，讲 2-D block-cyclic codistributor 如何按矩形 worker grid 和 block size 分布二维矩阵。适合快速看概念图和 API 表达。([[MathWorks](https://www.mathworks.com/help/parallel-computing/codistributor2dbc.html?utm_source=chatgpt.com)][11])                                     |
| ⭐⭐⭐   | **Berkeley CS267 / Demmel lecture notes**                                 | 学术课件风格，讲 1D vs 2D block cyclic 对并行度和 Gaussian elimination 的影响。适合理解“为什么不是简单按行/列切”。([[people.eecs.berkeley.edu](https://people.eecs.berkeley.edu/~demmel/cs267/lecture13X/lecture13X.html?utm_source=chatgpt.com)][12])                                    |

[1]: https://www.netlib.org/scalapack/slug/node75.html?utm_source=chatgpt.com "The Two-dimensional Block-Cyclic Distribution"
[2]: https://www.netlib.org/scalapack/slug/node76.html?utm_source=chatgpt.com "Local Storage Scheme and Block-Cyclic Mapping"
[3]: https://www.netlib.org/scalapack/slug/node78.html?utm_source=chatgpt.com "Example"
[4]: https://www.netlib.org/scalapack/?utm_source=chatgpt.com "ScaLAPACK — Scalable Linear Algebra PACKage"
[5]: https://wwwuser.gwdguser.de/~parallel/parallelrechner/scalapack/lawns/lawn80.pdf?utm_source=chatgpt.com "THE DESIGN AND IMPLEMENTATION OF THE SCALAPACK ..."
[6]: https://www.intel.com/content/www/us/en/docs/onemkl/developer-reference-c/2023-0/scalapack-array-descriptors.html?utm_source=chatgpt.com "ScaLAPACK Array Descriptors"
[7]: https://docs.nvidia.com/cuda/cublasmp/index.html?utm_source=chatgpt.com "cuBLASMp: A High-Performance CUDA Library for ..."
[8]: https://docs.nvidia.com/cuda/cublasmp/getting_started/index.html?utm_source=chatgpt.com "Getting Started — cuBLASMp"
[9]: https://docs.nvidia.com/cuda/nvmath-python/latest/distributed-apis/distribution.html?utm_source=chatgpt.com "Operand distribution — NVIDIA nvmath-python"
[10]: https://icl.utk.edu/files/publications/2020/icl-utk-1664-2020.pdf?utm_source=chatgpt.com "10 SLATE Users' Guide"
[11]: https://www.mathworks.com/help/parallel-computing/codistributor2dbc.html?utm_source=chatgpt.com "codistributor2dbc - 2-D block-cyclic distribution scheme for ..."
[12]: https://people.eecs.berkeley.edu/~demmel/cs267/lecture13X/lecture13X.html?utm_source=chatgpt.com "CS267: Notes for Lecture 13, Feb 28, 1995 (cont)"

