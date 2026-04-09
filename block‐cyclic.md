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


