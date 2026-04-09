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

# global2local
global -> owner/local

br = i / mb

bc = j / nb

pr = br % Pr

pc = bc % Pc

lr = (br / Pr) * mb + (i % mb)

lc = (bc / Pc) * nb + (j % nb)

# local -> global
local/process -> global

lbr = lr / mb

lbc = lc / nb

br = lbr * Pr + pr

bc = lbc * Pc + pc

i = br * mb + (lr % mb)

j = bc * nb + (lc % nb)




