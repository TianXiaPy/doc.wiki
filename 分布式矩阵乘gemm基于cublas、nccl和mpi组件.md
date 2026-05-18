# 如何实现一个传输计算并行的分布式矩阵乘？

两个 stream + event， 下面给出一个简单实例

`
#include <cuda_runtime.h>
#include <cstdio>
#include <cstdlib>
#include <algorithm>

#define CUDA_CHECK(cmd)                                                   \
    do {                                                                  \
        cudaError_t err = (cmd);                                          \
        if (err != cudaSuccess) {                                         \
            fprintf(stderr, "CUDA error %d (%s) at %s:%d in %s\n",         \
                    (int)err, cudaGetErrorString(err),                    \
                    __FILE__, __LINE__, #cmd);                            \
            std::exit(EXIT_FAILURE);                                      \
        }                                                                 \
    } while (0)

__global__ void scale_kernel(double* data, int n, double alpha)
{
    int idx = blockIdx.x * blockDim.x + threadIdx.x;
    if (idx < n) {
        data[idx] *= alpha;
    }
}

int main()
{
    CUDA_CHECK(cudaSetDevice(0));

    const int N = 1 << 24;
    const int chunk_elems = 1 << 20;
    const int num_chunks = (N + chunk_elems - 1) / chunk_elems;

    const size_t total_bytes = N * sizeof(double);
    const size_t chunk_bytes = chunk_elems * sizeof(double);

    double* h_in = nullptr;
    double* h_out = nullptr;

    CUDA_CHECK(cudaMallocHost(&h_in, total_bytes));
    CUDA_CHECK(cudaMallocHost(&h_out, total_bytes));

    for (int i = 0; i < N; ++i) {
        h_in[i] = 1.0;
        h_out[i] = 0.0;
    }

    double* d_buf[2] = {nullptr, nullptr};
    CUDA_CHECK(cudaMalloc(&d_buf[0], chunk_bytes));
    CUDA_CHECK(cudaMalloc(&d_buf[1], chunk_bytes));

    cudaStream_t streams[2];
    CUDA_CHECK(cudaStreamCreate(&streams[0]));
    CUDA_CHECK(cudaStreamCreate(&streams[1]));

    int block = 256;

    for (int chunk = 0; chunk < num_chunks; ++chunk) {
        int b = chunk % 2;
        cudaStream_t s = streams[b];

        int offset = chunk * chunk_elems;
        int this_elems = std::min(chunk_elems, N - offset);
        size_t this_bytes = this_elems * sizeof(double);

        // 确保这个 ping-pong buffer 上前一次任务完成
        CUDA_CHECK(cudaStreamSynchronize(s));

        // H2D
        CUDA_CHECK(cudaMemcpyAsync(
            d_buf[b],
            h_in + offset,
            this_bytes,
            cudaMemcpyHostToDevice,
            s));

        // kernel
        int grid = (this_elems + block - 1) / block;
        scale_kernel<<<grid, block, 0, s>>>(d_buf[b], this_elems, 2.0);
        CUDA_CHECK(cudaGetLastError());

        // D2H
        CUDA_CHECK(cudaMemcpyAsync(
            h_out + offset,
            d_buf[b],
            this_bytes,
            cudaMemcpyDeviceToHost,
            s));
    }

    CUDA_CHECK(cudaStreamSynchronize(streams[0]));
    CUDA_CHECK(cudaStreamSynchronize(streams[1]));

    printf("h_out[0] = %f\n", h_out[0]);
    printf("h_out[N-1] = %f\n", h_out[N - 1]);

    CUDA_CHECK(cudaStreamDestroy(streams[0]));
    CUDA_CHECK(cudaStreamDestroy(streams[1]));
    CUDA_CHECK(cudaFree(d_buf[0]));
    CUDA_CHECK(cudaFree(d_buf[1]));
    CUDA_CHECK(cudaFreeHost(h_in));
    CUDA_CHECK(cudaFreeHost(h_out));

    return 0;
}
`