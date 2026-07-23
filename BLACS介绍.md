# BLACS简介
全拼为Basic Linear Algebra Communication Subprograms, 基本线性代数通信子程序，是一层面向分布式内存线性代数的通信抽象层，不是MPI的替代品，而是把MPI的底层通信封装成对PBLAS和ScaLAPACk更友好的原语。

## 进程网格管理

### API清单

```
int Cblacs_pinfo(int *mypnum, int *nprocs);
void Cblacs_get(int icontxt, int what, int *val);
void Cblacs_gridinit(int *icontxt, char *order, int nprow, int npcol);
void Cblacs_gridmap(int *icontxt, int *usermap, int ldumap, int nprow, int npcol);
void Cblacs_gridinfo(int icontxt, int *nprow, int *npcol, int *myprow, int *mypcol);
int Cblacs_pnum(int icontxt, int prow, int pcol);
void Cblacs_pcoord(int icontxt, int pnum, int *prow, int *pcol);
void Cblacs_gridexit(int icontxt);
void Cblacs_exit(int cont);
```

### 数据类型




## 通信上下文隔离


## P2P通信

## 全局-局部索引转换辅助

## 