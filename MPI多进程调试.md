MPI的日志打印选项支持每个进程的打印信息输出到各自的文件中，不会混在一起。

`mpirun -np 4 --output file=logs/gemm ./build/test/gemm/cublasmp_gemm`

or

`mpirun -np 4 --output-filename logs/gemm ./build/test/gemm/test_cublasmp_gemm`

[OpenMPI网站](https://www.open-mpi.org/)
这个网站包含MPI标准文档