处理器流水线级数如何设计？

处理器流水线级数不是固定的，经典 RISC 设计通常是 5 级，包括取指、译码、执行、访存和写回。实际设计中，流水线级数主要由目标频率、关键路径、分支预测代价、数据冒险处理复杂度以及功耗面积决定。加深流水线可以缩短每一级组合逻辑、提高主频，但会增加分支 mispredict penalty、forwarding 复杂度和流水线寄存器开销。因此设计时通常先做时序分析，找到 critical path，再决定是否把 IF、EX、MEM 等阶段进一步拆分


<img width="1002" height="573" alt="image" src="https://github.com/user-attachments/assets/10c41873-6eb3-437a-8709-75eba67a9c29" />


