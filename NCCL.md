# NCCL是什么
The NVIDIA Collective Communications Library (NCCL, pronounced “**Nickel**”) is 
a library providing inter-GPU communication primitives that are topology-aware 
and can be easily integrated into applications.

NCCL支持GPU两类通信：
1)Collective Communication; 集合通信，多rank一起参与；
2) Point-to-Point send/recv primitives：点对点通信，指定2个rank之间收发；

# 集合通信
同一个 communicator 内的所有 rank 通常都要调用同一个 collective API
root/count/datatype/op 等参数要匹配
NCCL 内部自动选择 ring/tree/channel 等算法
```
 ncclAllReduce(...)
 ncclBroadcast(...)
 ncclReduce(...)
 ncclAllGather(...)
 ncclReduceScatter(...)
```
## Broadcast
一个root把数据发给组内所有rank，非root-rank的sendbuff会被忽略。
```
ncclBroadcast(
    sendbuf,
    recvbuf,
    count,
    ncclDouble,
    root,
    comm,
    stream
);
```
广播
```
before:

rank0/root: [ ]
rank1:      [A]
rank2:      [ ]
rank3:      [ ]

after Broadcast root=1:

rank0: [A]
rank1: [A]
rank2: [A]
rank3: [A]
```
## ncclReduce
所有rank把数据做reduction，例如sum/min/max, 然后把结果放到root-rank。
官方定义是：Reduce 和 AllReduce 类似，但只把结果存到指定 root rank 的 recvbuff。
适用场景：
把多个 GPU 的局部结果汇总到一个 root。
例如：
    loss 求和到 rank0
    error norm 汇总到 rank0
    某些矩阵块归约到一个 owner rank

```
ncclResult_t ncclReduce(
    const void* sendbuff,
    void* recvbuff,
    size_t count,
    ncclDataType_t datatype,
    ncclRedOp_t op,
    int root,
    ncclComm_t comm,
    cudaStream_t stream
);
```

### 常见op
```
ncclSum
ncclProd
ncclMax
ncclMin
ncclAvg
```
比如
```
before:

rank0: [x0]
rank1: [x1]
rank2: [x2]
rank3: [x3]

after Reduce SUM root=0:

rank0: [x0+x1+x2+x3]
rank1: undefined / ignored recv
rank2: undefined / ignored recv
rank3: undefined / ignored recv
```
### 例子
```
ncclReduce(
    d_local,
    d_root_result,
    count,
    ncclDouble,
    ncclSum,
    0,
    comm,
    stream
);
```

## AllReduce
所有 rank 都有一份数据，把它们加起来，再把结果发回所有 rank
```
rank0: x0
rank1: x1
rank2: x2
rank3: x3

AllReduce sum 后：

rank0: x0+x1+x2+x3
rank1: x0+x1+x2+x3
rank2: x0+x1+x2+x3
rank3: x0+x1+x2+x3
```
深度学习训练里的梯度同步经常用 ncclAllReduce。

## ncclAllGather
作用是每个rank提供一段数据，所有rank都收集到完整拼接结果。
官方定义是：AllGather 会从 k 个 ranks 各收集 N 个值，输出大小为 k*N，并把这个聚合结果分发给所有 rank；输出按 rank index 排序
图示：
```
before:

rank0: [a0]
rank1: [a1]
rank2: [a2]
rank3: [a3]

after AllGather:

rank0: [a0, a1, a2, a3]
rank1: [a0, a1, a2, a3]
rank2: [a0, a1, a2, a3]
rank3: [a0, a1, a2, a3]
```
例子
```
ncclAllGather(
    d_send,      // count elements
    d_recv,      // nranks * count elements
    count,
    ncclInt,
    comm,
    stream
);
```

## ncclReduceScatter
先对所有rank的长buffer做reduction，然后把结果按块scatter到各rank。
官方定义是：ReduceScatter 会把所有 GPUs 上的 sendbuff 做 reduction，然后把归约结果分散到各设备，使 rank i 的 recvbuff 包含第 i 个结果块。
```
ncclResult_t ncclReduceScatter(
    const void* sendbuff,
    void* recvbuff,
    size_t recvcount,
    ncclDataType_t datatype,
    ncclRedOp_t op,
    ncclComm_t comm,
    cudaStream_t stream
);
```
### 图示：
假设 4 个 rank，每个 rank 的输入是 4 块：
```
rank0 send: [a00, a01, a02, a03]
rank1 send: [a10, a11, a12, a13]
rank2 send: [a20, a21, a22, a23]
rank3 send: [a30, a31, a32, a33]
ReduceScatter SUM 后：
rank0 recv: a00+a10+a20+a30
rank1 recv: a01+a11+a21+a31
rank2 recv: a02+a12+a22+a32
rank3 recv: a03+a13+a23+a33
```
和 AllReduce 的关系: AllReduce 常可分解为：ReduceScatter + AllGather
很多高性能实现会利用这个思想。
分布式梯度分片
每个 rank 只需要归约结果的一部分
ZeRO / FSDP 类似思想
分布式矩阵算法中分块归约


# Point-to-point

## ncclSend 和 ncclRecv


# Performance
NCCL 集体所获得的性能取决于计算机的具体拓扑结构。在最好的情况下，所有GPU共享对等访问。这在配备少量GPU的工作站中最为常见。大型服务器通常配备双CPU，有些GPU则分隔在不同的IO集线器上
