# 如何实现一个传输计算并行的分布式矩阵乘？

两个 stream + event， 下面给出一个简单实例

`

    for (int k = 0; k < num_panels; ++k) {
        int cur  = k % 2;
        int next = (k + 1) % 2;
        // 当前 panel 已经 ready，compute stream 计算
        cudaStreamWaitEvent(compute_stream, panel_ready[cur], 0);

        cublasSetStream(cublas_handle, compute_stream);
        cublasZgemm(
            cublas_handle,
            ...,
            A_panel[cur],
            B_panel[cur],
            C_local);

        cudaEventRecord(compute_done[cur], compute_stream);

        // 同时 comm stream 接收下一轮 panel
        if (k + 1 < num_panels) {
            cudaStreamWaitEvent(comm_stream, compute_done[next], 0);

            ncclGroupStart();
            ncclRecv(A_panel[next], ..., comm_stream);
            ncclRecv(B_panel[next], ..., comm_stream);
            ncclGroupEnd();

            cudaEventRecord(panel_ready[next], comm_stream);
        }
    }
`

buffer 0 正在算
buffer 1 正在收

下一轮：

buffer 1 正在算
buffer 0 正在收