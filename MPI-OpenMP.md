# MPI和OpenMP
* MPI（message passing interface）负责进程级并行，通常用于多节点、多进程通信。
* OpenMP（负责线程级并行，通常用于单节点内多核加速）

比如，一台服务器里有很多 CPU 核心多台服务器组成一个集群，MPI 管“服务器之间怎么分工、怎么通信”，OpenMP 管“一台服务器内部多个 CPU 核怎么一起干活”