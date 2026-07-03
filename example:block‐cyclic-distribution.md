# 1) 2D distribution

Scalapack使用一维或者二维block-cyclic distribution来处理稠密矩阵。
一维情况下，行块大小为MB，或者列块大小为NB来在进程间分发稠密矩阵。二维情况下，按照MBxNB块来分配矩阵。

![A 9x9 matrix decomposed into 2x2 blocks mapped onto a 2x3 process grid](https://github.com/user-attachments/assets/a7d7cb4d-52e0-4394-a820-9c84e38f58cd)

矩阵按照分块scatter以后，在每个rank的本地存储，需要考虑leading dimension问题，所以针对具有本地矩阵，又LLD参数，具体计算参考cublasMpNumproc用于计算本地矩阵块行和列

**计算local矩阵行和列数**
```
int64_t cublasMpNumroc(
        int64_t n,      //Number of rows or columns in the global distributed matrix.
        int64_t nb,     //Row or column blocking size of the global matrix.
        uint32_t iproc, //The coordinate of the process whose local array row or column is to be determined.
        uint32_t isrcproc, //The coordinate of the process that owns the first row or column of the distributed matrix
        uint32_t nprocs); //The total number of row or column processes over which the matrix is distributed.
```

The number of rows of a matrix     and the number of columns of a matrix that a specific process owns, denoted LOCtex2html_wrap_inline12112 and LOCtex2html_wrap_inline12114 respectively, may differ from process to process in the process grid. Likewise, there is a local leading dimension LLD_  for each process in the process grid. This value may be different on each process in the process grid. For example, we can see on the right of figure [4.6](https://www.netlib.org/scalapack/slug/node78.html#figmat9) that the local array stored in process row 0 must have a local leading dimension LLD_ greater than or equal to 5, and greater than or equal to 4 in the process row 1.


![Size of the local arrays](https://www.netlib.org/scalapack/slug/img306.gif)



# 2) 如何描述一个全局子矩阵

描述一个全局矩阵的子矩阵，通常用到6个参数(M, N, A, IA, JA, DESCA)

* M, N为全局子矩阵的行(M)或者列数(N)
* 一个指针A，指向存储全局矩阵空间首地址
* (IA, JA)表示子矩阵起始行或者列位置，1-based
* descA 矩阵描述符

## 2.1) 描述符desc参数如下

![Content of the array descriptor for in-core dense matrices](https://www.netlib.org/scalapack/slug/img303.gif)

关于，cublasMpGemm(hanlde, transA, transB, m, n, k, alpha, a, ia, ja, descA...)

描述符descA里的M和N表示实际A矩阵的存储是尺寸， 但跟cublasMpGemm外面的m，n不是一个意思。外面做的是：

C=αop(A)op(B)+βC

其中 op(A) 是 m×k，op(B) 是 k×n，C 是 m×n。
