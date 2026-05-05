`
blasMp/
├── .github/                 # GitHub 配置文件 (如果是 GitLab 则用 .gitlab-ci.yml)
│   ├── ISSUE_TEMPLATE/      # Issue 模板
│   └── workflows/           # CI/CD 自动化流水线 (编译测试、代码格式化检查、发布 Release)
├── cmake/                   # 自定义 CMake 脚本和模块
│   ├── Find依赖.cmake       # 寻找外部依赖的脚本 (如 MPI, OpenMP, 等)
│   └── blasMpConfig.cmake.in # 用于导出给其他项目 find_package(blasMp) 使用的配置文件模板
├── docs/                    # 项目文档
│   ├── Doxyfile.in          # Doxygen 配置文件模板 (用于自动生成 API 文档)
│   ├── api/                 # API 参考文档
│   └── tutorial/            # 使用教程
├── include/                 # 核心公共头文件 (对外暴露的 API)
│   └── blasMp/              # 建议加一层以项目名命名的目录，防止头文件冲突 (如 #include <blasMp/gemm.h>)
│       ├── types.h          # 基础数据类型定义
│       ├── level1.h         # BLAS Level 1 接口 (向量-向量)
│       ├── level2.h         # BLAS Level 2 接口 (矩阵-向量)
│       └── level3.h         # BLAS Level 3 接口 (矩阵-矩阵)
├── src/                     # 核心私有源代码 (不暴露给用户)
│   ├── level1/              # Level 1 具体实现
│   ├── level2/              # Level 2 具体实现
│   ├── level3/              # Level 3 具体实现
│   ├── utils/               # 内部辅助工具函数 (如内存分配、多线程调度)
│   └── CMakeLists.txt       # 负责将 src 下的代码编译为 libblasMp.a / libblasMp.so
├── test/                    # 单元测试与正确性测试 (推荐使用 GTest 或 Catch2 + CTest)
│   ├── test_level1.cpp
│   ├── test_level3.cpp
│   └── CMakeLists.txt       # 编译测试用例
├── benchmark/               # 性能基准测试 (推荐使用 Google Benchmark)
│   ├── bench_gemm.cpp       # 矩阵乘法性能测试
│   └── CMakeLists.txt       # 编译 Benchmark
├── examples/                # 提供给用户的简单上手代码
│   ├── simple_gemm.cpp      # 基础调用演示
│   └── CMakeLists.txt       
├── third_party/             # 存放必须捆绑的第三方依赖 (如果不用包管理器的话)
├── CMakeLists.txt           # 项目根 CMake 构建文件，负责统筹管理全局构建配置
├── .clang-format            # C/C++ 代码格式化规范 (保证团队代码风格统一)
├── .gitignore               # Git 忽略文件配置
├── LICENSE                  # 开源许可证 (如 BSD, MIT, Apache 2.0)
└── README.md                # 项目主页说明文档 (构建指南、依赖要求、项目简介)
`