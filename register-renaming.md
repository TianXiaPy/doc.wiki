1. Architectural registers 是程序员看得见的寄存器

ARCHITECTURAL REGS = REGS PROGRAMMER / COMPILER USE 架构寄存器是程序员或编译器在指令里能直接写到的寄存器。
R1, R2, R3, R4, R5 就是 architectural registers。
它们是 ISA 定义的“门牌号”。程序员只能看见这些名字。

2. Physical registers 是 CPU 内部真正存值的地方

物理寄存器是 CPU 内部真正可以存放值的所有寄存器位置。
比如程序员只看到 32 个寄存器：
R0 ~ R31
但 CPU 内部可能有更多物理寄存器：
P0 ~ P127
这些 P0 ~ P127 不是程序员直接使用的，而是 CPU 内部偷偷调度用的。像后台仓库货架，店面只挂 32 个标签，仓库里其实有一整墙格子


3. Register renaming 是把架构寄存器映射到物理寄存器

比如原程序：

`

    I1: ADD R1, R2, R3
    I2: SUB R1, R4, R5
    I3: MUL R6, R1, R7

`

这里 R1 被写了两次。表面上看，有冲突。
CPU 内部可能重命名成：

`

    I1: ADD P10, P2, P3
    I2: SUB P11, P4, P5
    I3: MUL P12, P11, P7

`

4. 它主要解决 WAR 和 WAW 假依赖

5. 测试
Register renaming 之后，false dependencies 是否还存在？性能会变好吗？
答案是：false dependencies 基本被消掉了，所以 CPI 从 1 降到 2/6 = 0.33。

<img width="958" height="491" alt="image" src="https://github.com/user-attachments/assets/b0e01570-9428-488e-ba0d-7bc5ed407b6b" />
