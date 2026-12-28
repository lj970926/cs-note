---
title: Agent Log
tags:
  - agent
  - meta
  - log
draft: true
created: 2026-08-11
---

# Agent Log —— 时间线

> 追加式（append-only）日志，记录 Agent 对笔记库的操作。
> 只在用户明确要求记录后才新增条目；不要改写历史记录。

| 前缀 | 含义 |
|------|------|
| `ingest` | 收录外部资料（文章/论文/网页），整理成笔记 |
| `note` | 新建一篇笔记 |
| `update` | 更新已有笔记 |
| `query` | 一次值得留痕的查询/综合（可选） |
| `lint` | 健康检查（查死链、孤儿页、矛盾等） |
| `init` | 结构/约定变更 |

> 最近 5 条：`grep "^## \[" log.md | tail -5`

## [2026-09-04] update | AIPerf 笔记归档

- 将 [[MLSys/压测工具/AIPerf：压测 LLM Serving 与多轮数据集]] 归入新增的 `MLSys/压测工具/`：AIPerf 是通用 LLM serving 压测工具，不限于 vLLM；保留与 [[MLSys/vllm/vLLM 监控：使用 Binary 部署 Prometheus + Grafana]] 的关联示例。
- 更新标题、标签与索引，兼容旧标题别名。

## [2026-09-04] note | AIPerf：压测 vLLM 与多轮数据集

- 新建 [[MLSys/vllm/AIPerf：压测 vLLM 与多轮数据集]]：整理 AIPerf 直接压测 vLLM 的基线命令、TTFT/ITL/吞吐指标、服务端与 GPU telemetry、产物解释及并发 sweep 原则。
- 覆盖 `single_turn`、运行时真实回复驱动的 `multi_turn`、固定完整请求的 `raw_payload`、`inputs_json` 重放，以及 trace/public dataset 的选型；关联 [[MLSys/vllm/vLLM 监控：使用 Binary 部署 Prometheus + Grafana]]，并同步更新 `.agent/index.md`。

## [2026-09-04] note | 普通对话与 Deep Research：从 Agent 架构理解差异

- 新建 [[AI-agent/普通对话与 Deep Research：从 Agent 架构理解差异]]：从目标、工具调用闭环、证据要求和适用任务对比普通对话与 Deep Research；将后者解释为规划—检索—评估—再检索—综合的研究型 Agent。
- 用长上下文/Agent serving benchmark 选型示例说明 Deep Research 的适用边界，并关联 [[Cursor Agent Best Practice]]、[[LLM Wiki]]、[[Claude Code Loop 工程：loop、goal 与 schedule]] 与 [[MLSys/vLLM 监控：使用 Binary 部署 Prometheus + Grafana]]；同步更新 `.agent/index.md`。

## [2026-09-03] note | Claude Code 快捷键

- 新建 [[AI-agent/claude-code/Claude Code 快捷键]]：整理输入框编辑（readline/emacs 风格，Ctrl+U/K/W/Y）、发送与换行、会话控制（Esc、Ctrl+C/D/L、Shift+Tab、Ctrl+B/T）与 `#`/`!`/`@`/`/` 特殊前缀。
- 关联 [[命令行工具/shell 快捷键]] 与 [[AI-agent/claude-code/Claude Code Loop 工程：loop、goal 与 schedule]]；同步更新 `.agent/index.md`。

## [2026-09-03] note | CUDA Tiling

- 新建 [[MLSys/算子/CUDA Tiling]]：梳理 tiling 的六类作用——数据复用、工作集裁剪、IO 感知（online softmax）、并行化与延迟隐藏、coalescing、算术强度。链接到 [[paper/FlashAttention- Fast and Memory-Efficient Exact Attention with IO-Awareness]]、[[MLSys/算子/多头潜在注意力 (MLA)]]、[[MLSys/算子/Linear Attention]]、[[book-notes/Programming Massively Parallel Processors/Chapter 1 Introduction]] 等。

## [2026-09-02] note | C++ 预定义宏（__FILE__、__LINE__ 等）

- 新建 [[language/C++/C++ 预定义宏（__FILE__、__LINE__ 等）]]：标准/编译器扩展预定义宏一览，日志断言、唯一变量名拼接、条件编译等典型用法，以及 C++20 `std::source_location` 替代方案。链接到 [[source-code/folly/SCOPE_EXIT]]。

## [2026-09-01] update | 多头潜在注意力 (MLA)：Prefill 的 absorb 取舍

- 在 [[MLSys/算子/多头潜在注意力 (MLA)]] 中区分压缩 cache 写入与 attention 的 MHA / MQA 计算路径；记录长 dense Prefill 通常更适合 MHA 展开 + FlashAttention，而 Decode 更适合 absorb，Sparse / chunked Prefill 则应按 kernel benchmark 选择。

## [2026-09-01] update | 多头潜在注意力 (MLA)：显式多头 matrix absorption

- 修正 [[MLSys/算子/多头潜在注意力 (MLA)]] 的 matrix absorption 推导：按 head 切分 $W_i^{UK}$、$W_i^{UV}$ 与 $W_i^O$，明确各 head 分别吸收 Key / Value 投影，而只共享 latent cache $c^{KV}$。

## [2026-09-01] note | 多头潜在注意力 (MLA)

- 新增 [[MLSys/算子/多头潜在注意力 (MLA)]]：整理 DeepSeek MLA 的 K/V 低秩联合压缩、matrix absorption 与 Decoupled RoPE，并从推理引擎视角说明 `$[c^{KV}, k^R]$` KV Cache 布局和 HBM 带宽收益。
- 关联 [[DeepSeek R1]]、[[DeepSeek-V3 Technical Report]]、[[Rotary Embedding]]、[[source-code/vllm/DeepSeekV4 KV Cache 管理]] 与 [[Model Quantization#KV Cache 量化]]；同步更新 `.agent/index.md`。

## [2026-09-01] note | 行主序与列主序 (row-major 与 column-major)

- 新增 [[MLSys/算子/行主序与列主序 (row-major 与 column-major)]]：解释 `major` 指外层、变化较慢的高位维度，而非重要性；给出两种布局的线性偏移公式、连续访问方向和常见语言约定。
- 关联 [[Warp Shuffle]]，说明矩阵布局会影响 GPU 内存访问及布局重排；同步更新 `.agent/index.md`。

---

## [2026-08-25] ingest | Git LFS

- 基于 ChatGPT 分享对话整理 [[命令行工具/git/Git LFS]]，并结合 Git LFS、GitHub 官方文档核对关键行为。
- 覆盖 pointer/LFS 存储机制、安装与跟踪、克隆与验证、GitHub 查看入口、现有文件与历史迁移，以及 GitHub Pages、配额和历史重写等注意事项。
- 链接到 [[命令行工具/git/git 常用命令]]，并同步更新 `.agent/index.md` 的命令行工具条目。

## [2026-08-11] init | 建立 Agent 工作目录与索引

- 新增 `content/AGENTS.md`、`content/CLAUDE.md`，规定回答前先检索笔记、仅在用户明确要求时写笔记。
- 新增 `.agent/index.md`（导航目录，按主题收录全部已发布笔记的一行摘要）与本日志。
- `quartz.config.yaml` 的 `ignorePatterns` 加入 `.agent`、`AGENTS.md`、`CLAUDE.md`，移除已失效的 `llm-wiki`。
- `scripts/prepare-new-content-notes.mjs` 同步忽略这些路径，避免把 Agent 工作文件当作新笔记检查。

## [2026-08-11] update | 补充 MoE 量化粒度

- 在 [[MLSys/Model Quantization]] 的"KV Cache 量化"前新增 `MoE 量化的粒度：per-(expert, channel/block)` 小节：per-channel-per-expert 的 scale 形状 `[E, out_features]`、FP8 MoE 的 128×128 block quant、激活用 per-token-per-expert。

## [2026-08-11] note | 算法导论 (CLRS) 阅读路线

- 新增 [[book-notes/算法导论 (CLRS) 阅读路线]]：把 CLRS 35 章按"地基(Ch1–5) → 核心(Ch6–16) → 进阶图算法(Ch21–26) → 选读(Ch18–20,27–35)"四阶段组织，附阅读建议和与 LeetCode 的配合策略。
- 同步更新 `.agent/index.md` 的 book-notes 条目。

## [2026-08-12] note | DeepEP normal dispatch 各 rank 不同 token 数

- 新增 [[MLSys/DeepEP normal dispatch 各 rank 不同 token 数]]：normal(高吞吐) dispatch/combine 天然支持各 rank 不同 token 数，靠 count all-to-all/notify 协商收发布局；`num_tokens_per_rank` 等是可选预计算元信息而非等长约束；等长只在叠加 CUDA Graph 时由上层 padding 强加。
- 区分 V1 `Buffer` 与 V2 `ElasticBuffer`，并链接到 [[vLLM DP 协调、CUDA Graph 与 DeepEP Low Latency]] 说明 LL 路径的固定容量协议差异。
- 同步更新 `.agent/index.md` 的 MLSys 条目。

## [2026-08-13] note | 双调排序 (Bitonic Sort)

- 新增 [[MLSys/算子/双调排序 (Bitonic Sort)]]：整理双调序列、双调合并、伪代码、复杂度及其适合 GPU 并行执行的原因。
- 补充它与 [[top_k_top_p sampling]] 中小规模候选集排序/选择的联系，并说明 Top-k 不一定需要完整排序。
- 同步更新 `.agent/index.md` 的 MLSys 条目。

## [2026-08-13] note | Warp Shuffle

- 新增 [[MLSys/算子/Warp Shuffle]]：整理 CUDA warp 内寄存器交换机制、四类 shuffle intrinsic、warp reduce 与蝶形通信。
- 重点记录参与 mask、部分 warp、分支发散、无效来源 lane 以及 `_sync` 不等于内存屏障等易错点。
- 补充 `__shfl_xor_sync` 与 [[双调排序 (Bitonic Sort)]] 比较伙伴选择的联系，并同步更新 `.agent/index.md`。

## [2026-08-14] note | DeepSeek Harness 四种 Agent 模式

- 新增 [[AI-agent/DeepSeek Harness/DeepSeek Harness 四种 Agent 模式]]：整理标准、PTC、极简、创造四个内置 agent preset 的能力差异、Cordis/preset 机制与选型建议。
- 说明 PTC 是 Programmatic Tool Calling：通过 Code Mode SDK / TypeScript 程序组合多步工具调用。
- 同步更新 `.agent/index.md` 的 AI-agent 条目。

## [2026-08-14] note | vLLM Quantization Config、Method 与 Scheme

- 新增 [[source-code/vllm/vLLM Quantization Config、Method 与 Scheme]]：梳理 `QuantizationConfig → QuantizeMethodBase` 的通用主干，以及权重创建、加载后处理和 forward 生命周期。
- 说明 `Scheme` 不是所有量化后端共有的抽象，而是 compressed-tensors 为复用 Method 外壳、拆分具体 W/A 组合而设置的内部策略层；同时区分声明式 `QuantizationArgs` 与执行实现。
- 同步更新 `.agent/index.md` 的 source-code/vllm 条目。

## [2026-08-14] note | DSH 插件系统

- 新增 [[AI-agent/DeepSeek Harness/DSH 插件系统]]：基于本机 `@deepseek-ai/dsh@0.1.0-rc.6` npm 包探索整理。
- 覆盖 Cordis 基础概念、profile/bundle/patch 三层叠加、dual-face 插件（Node 半 `exports["."]` + Client 半 `exports["./client"]`）、`dsh.client` 字段约定、`window.__ModuleLoader__` factory-form CJS 模块表、client UI slot 系统、HMR 流程与触发条件。
- 给出第三方 client-only 插件骨架与 `dsh plugin --profile web add` 启用方式，并列了关键源码文件速查表。
- 在 [[DeepSeek Harness 四种 Agent 模式]] 的延伸阅读里加上互链；同步更新 `.agent/index.md`。

## [2026-08-14] update | DeepSeek Harness 内容归档

- 将 [[AI-agent/DeepSeek Harness/DeepSeek Harness 四种 Agent 模式]] 与 [[AI-agent/DeepSeek Harness/DSH 插件系统]] 迁入 `AI-agent/DeepSeek Harness/` 独立目录，便于后续集中收录 DSH 相关笔记。
- 同步更新 `.agent/index.md` 中的导航路径。

## [2026-08-14] note | PyTorch Dispatcher 机制

- 新增 [[source-code/Pytorch/PyTorch Dispatcher 机制]]：以 `torch.add` 和自定义 `mylib::scaled_add` 为主线，梳理 operator schema、DispatchKeySet、优先级选择与 redispatch 调用链。
- 补充 CPU/CUDA/Meta/Composite 注册、C++ `TORCH_LIBRARY_IMPL`、fallback/fallthrough、boxed/unboxed、`TorchDispatchMode`、`__torch_dispatch__` 及 Dispatcher 与 DispatchStub 的区别。
- 同步更新 `.agent/index.md` 的 source-code/Pytorch 条目。

## [2026-08-15] note | 单调栈

- 新增 [[算法/单调栈]]：整理单调栈的适用题型、识别特征、单调性维护、常用 C++ 模板，以及它与单调队列、堆、区间数据结构的区别。
- 同步更新 `.agent/index.md` 的算法条目。

## [2026-08-15] update | 算法目录

- 新建 `算法/` 目录，将 [[算法/单调栈]] 作为算法与数据结构笔记的归档位置。
- 删除旧路径的迁移提示文件，[[算法/单调栈]] 作为唯一正文。

## [2026-08-15] note | Python __new__ 方法

- 新增 [[language/Python/Python __new__ 方法]]：说明 `__new__` 创建实例、`__init__` 初始化实例的调用顺序，以及 `__new__` 返回非本类实例时 `__init__` 不执行的规则。
- 补充不可变内置类型子类和单例/实例复用两类使用场景，并链接到 [[Python dict key：__hash__与 __eq__]]。
- 同步更新 `.agent/index.md` 的 Python 条目。

## [2026-08-17] note | 一行执行多个命令

- 新增 [[language/shellscript/一行执行多个命令]]：整理 `;`、`&&`、`||`、`&`、`|` 等命令连接符的语义，以及 `{}` 与 `()` 分组的区别。
- 链接到 [[shell expansion]]，并同步更新 `.agent/index.md` 的 shell 条目。

## [2026-08-17] note | Programming Massively Parallel Processors 第一章

- 新增 [[book-notes/Programming Massively Parallel Processors/Chapter 1 Introduction]]：整理 CPU multicore 与 GPU many-core 的设计取舍、典型 CUDA GPU 架构、GPU 适用场景、Amdahl 定律、内存带宽瓶颈、CPU/GPU 异构协作，以及 MPI/OpenMP/CUDA/OpenCL 的定位。
- 标注 G80/GT200 数字为历史背景，并链接到 [[MLSys/算子/Warp Shuffle]] 与 [[MLSys/CUDA Graph]] 作为后续延伸阅读。
- 同步更新 `.agent/index.md` 的 book-notes 条目。

## [2026-08-17] update | Programming Massively Parallel Processors 第一章：SP 与 warp

- 在 [[book-notes/Programming Massively Parallel Processors/Chapter 1 Introduction]] 的 GPU 架构小节补充 SP、thread、warp、lane 的层次关系。
- 说明 G80/GT200 中 8 SP 与 32-thread warp 的关系、warp 调度和 latency hiding，并强调 SP 与线程不是固定一一绑定。

## [2026-08-18] note | GPT-J 与 GPT-NeoX RoPE 配对布局

- 新增 [[MLSys/算子/GPT-J 与 GPT-NeoX RoPE 配对布局]]：记录 GPT-J/interleaved 与 GPT-NeoX/non-interleaved 的维度配对、`rotate` 结果及对应实现开关。
- 说明两者共享同一 RoPE 二维旋转数学形式，但训练和推理必须使用一致的 tensor layout；补充 `rotary_dim` 的作用。
- 同步更新 `.agent/index.md` 的 MLSys 条目。

## [2026-08-19] note | UVA、UVM 与 GPUDirect RDMA

- 新增 [[MLSys/UVA、UVM 与 GPUDirect RDMA]]：以“地址怎么表示 / 数据放在哪 / 数据怎么跨机器搬”区分 UVA、UVM 与 GDR，说明其数据路径、API 和 NCCL 语境。
- 关联 [[IBGDA]] 与 [[NIXL]]，并同步更新 `.agent/index.md` 的 MLSys 条目。

## [2026-08-19] update | UVA、UVM 与 GPUDirect RDMA：底层机制

- 补充 UVA 的 VA 划分、CPU/GPU 各自页表与 TLB 翻译、`cudaMalloc` 映射、pinned host memory、P2P 映射，以及它与 UVM 页迁移的边界。
- 说明 64 位 VA 的容量与“预留 VA 不等于分配物理内存”，记录 CUDA VMM 的 `cuMemAddressReserve()` / `cuMemMap()` 分离模型；同步更新 `.agent/index.md` 摘要。

## [2026-08-20] update | CUDACachingAllocator：Tensor.record_stream

- 扩写 [[source-code/Pytorch/CUDACachingAllocator]]，整理 `Tensor.record_stream()` 在跨 CUDA stream 使用中的显存生命周期管理作用。
- 区分 `wait_stream()` 的执行依赖与 `record_stream()` 的内存生命周期依赖，并补充 creation stream、foreign stream user、allocator block 心智模型及显式 event/wait 替代方案。
- 关联 [[source-code/vllm/DBO 源码梳理]]，同步更新 `.agent/index.md` 摘要。

## [2026-08-20] update | CUDACachingAllocator：通信场景

- 补充 `record_stream()` 对 NCCL 输入、输出、原地及临时通信 buffer 的生命周期保护，并说明执行依赖与 allocator safety 必须分别处理。
- 说明通信 kernel 下发后调用最直观，但本质是登记 foreign stream，而不是记录某个 kernel 的完成点。
- 记录当前 `ProcessGroupNCCL` 主要通过 `WorkNCCL` / `TensorShelf` 保存 Tensor 强引用来替代直接 `recordStream()` 的实现，并同步更新 `.agent/index.md`。

## [2026-08-20] update | git 常用命令：追踪单个文件历史

- 在 [[命令行工具/git/git 常用命令]] 中补充 `git log --follow -p -- path/to/file` 主用法，以及 `show`、`blame`、`diff` 和 `tig` 的配套用法。
- 记录 `--follow` 的单文件限制和 rename 相似度推断边界，关联 [[其他/大型项目源码阅读方法论]]，并同步更新 `.agent/index.md`。

## [2026-08-26] update | Git 笔记目录整理

- 将 [[命令行工具/git/Git LFS]]、[[命令行工具/git/git 常用命令]] 和 [[命令行工具/git/pre-commit]] 移至 `命令行工具/git/` 子目录。
- 同步更新 `.agent/index.md` 与相关 wikilink。

## [2026-08-28] update | Claude Code Loop 工程：后台运行

- 在 [[AI-agent/claude-code/Claude Code Loop 工程：loop、goal 与 schedule]] 补充 `claude --bg`、`/background` / `/bg`、`claude agents`、attach/logs/stop 的后台会话工作流。
- 区分后台会话、后台 Bash 命令（`Ctrl+B` / `/tasks`）、`/loop`、云端 routine 与 `tmux` 的适用边界，补充后台权限限制和官方文档链接。
- 同步更新 `.agent/index.md` 条目。

## [2026-08-30] note | IILE（立即调用的 Lambda 表达式）

- 新增 [[language/C++/IILE（立即调用的 Lambda 表达式）]]：说明 IILE 的语法、立即调用时机，以及将多步初始化保持为 `const` 表达式的用途。
- 记录其在收紧中间变量/RAII 资源作用域、构造函数实参等表达式位置和就地表达依赖方面的优势，并说明何时应改用命名函数。
- 与 [[source-code/folly/SCOPE_EXIT]] 互链，区分立即执行与作用域退出时执行。
- 同步更新 `.agent/index.md` 的 C++ 条目。

## [2026-09-03] update | Vim 基础命令：重构

- 重构 [[coding-tools/VIM使用/基础命令]]：按模式与功能分组改为表格，清理 Obsidian 反斜杠转义残留（`\^`、`\<C-a\>` 等）并改用行内代码。
- 修正事实错误：数字减一为 `<C-x>`（原文误作 `<C-b>`）；表达式寄存器为 `<C-r>=`；`:[range]t{address}` 是复制而非移动。
- 修正错别字（插入「模式」、address、删除缓冲区等），补全 `q:` 条目，并补充 `hjkl`/`w`/`gg`/`dd`/`yy`/`p`/`u` 等基础命令。
- 同步更新 `.agent/index.md` 摘要。

## [2026-09-03] note | Programming Massively Parallel Processors 第二章

- 新增 [[book-notes/Programming Massively Parallel Processors/Chapter2 Data parallel computing]]：记录 CUDA 的 grid/block/thread 两级线程层级、`gridDim`/`blockDim` 的含义，以及 block 固定大小与边界线程处理。
- 说明 block 是 SM 调度单位、线程通常按 warp 执行，并关联 [[book-notes/Programming Massively Parallel Processors/Chapter 1 Introduction]] 的 GPU 线程化模型。
- 同步更新 `.agent/index.md` 的 book-notes 条目。

## [2026-09-04] update | Programming Massively Parallel Processors 第二章：SPMD 与 SIMD

- 在 [[book-notes/Programming Massively Parallel Processors/Chapter2 Data parallel computing]] 中补充 SPMD 与 SIMD 的定义、对比表和核心区别：同一程序不等于同一时刻执行同一条指令。
- 补充 CUDA 3.0 及之后每个 block 最多 1024 个线程、部分更早版本最多 512 个线程的历史版本说明，并同步更新 `.agent/index.md` 摘要。

## [2026-09-04] update | Programming Massively Parallel Processors 第二章：Block size 与 warp 对齐

- 补充 block 线程总数通常选择为 32 的倍数，以免最后一个 warp 出现未使用的 lane。
- 辨析“每个维度都是 32 的倍数”的误读，以 `dim3(16, 16)` 和 `dim3(32, 8)` 说明真正参与 warp 划分的是各维度乘积，并记录 block size 还受内存访问、资源用量和 occupancy 影响。
- 关联 [[MLSys/算子/Warp Shuffle]]，同步更新 `.agent/index.md` 摘要。

## [2026-09-04] update | Programming Massively Parallel Processors 第二章：CUDA 内建坐标变量

- 补充 `blockDim`、`blockIdx`、`threadIdx` 的类型、含义、取值范围及 `x`/`y`/`z` 分量，并明确它们是 kernel 内建变量而非操作系统环境变量。
- 通过一维数组与二维图像示例说明全局线程坐标、向上取整的 grid size 和边界检查，并补充相关的 `gridDim` 与 `warpSize`。
- 同步更新 `.agent/index.md` 摘要。

## [2026-09-04] update | Programming Massively Parallel Processors 第二章：内建变量的硬件实现

- 补充 CUDA 内建坐标变量从 CUDA C++、NVVM、PTX special register 到 SASS `S2R` 的降低路径，以及 `threadIdx`/`blockDim`/`blockIdx`/`gridDim` 与 `%tid`/`%ntid`/`%ctaid`/`%nctaid` 的对应关系。
- 说明这些值来自 kernel launch 与 CTA/thread 调度状态，不是内存变量或通常意义上的编译时常量；同时区分 PTX 保证的特殊寄存器接口与未公开保证的芯片物理实现。
- 添加 PTX 与 SASS 形式示例、NVIDIA PTX ISA 官方参考，并同步更新 `.agent/index.md` 摘要。

## [2026-09-04] update | Programming Massively Parallel Processors 第二章：CUDA 函数限定符

- 根据教材 Figure 2.13 补充 `__host__`、`__device__`、`__global__` 函数的执行位置、调用端和调用方式，并加入完整代码示例。
- 记录 `__global__` 必须返回 `void`、execution configuration、异步 launch 和 CUDA Dynamic Parallelism 例外。
- 补充 `__host__ __device__` 双端编译、`__CUDA_ARCH__`，以及函数限定符和变量 memory space specifier 的区别；同步更新 `.agent/index.md` 摘要。

## [2026-09-04] update | Programming Massively Parallel Processors 第二章：修复中文加粗渲染

- 在 SPMD 与 SIMD 定义的闭合 `**` 后补充空格，避免紧邻中文字符时 CommonMark 无法识别强调定界符。
- 仅修复 Markdown 渲染，未改动段落语义；`.agent/index.md` 现有摘要无需调整。

## [2026-09-04] update | Programming Massively Parallel Processors 第二章：每线程自动局部变量

- 补充 kernel 中 automatic local variable 的每线程私有语义：一次 launch 中每个逻辑线程拥有独立副本，线程间不能通过普通局部变量交换数据。
- 区分逻辑副本数与同时驻留线程数，并说明局部变量可能放入寄存器、因 spilling 等原因进入每线程 local memory，或被编译器优化消除。
- 强调 private 作用域不等于 local-memory 存储，添加 NVIDIA Programming Guide 与 Best Practices Guide 参考，并同步更新 `.agent/index.md` 摘要。

## [2026-09-04] update | Programming Massively Parallel Processors 第二章：Loop Parallelism 与调度自由

- 整理教材“线程网格替代顺序循环”的核心观点，将循环迭代、索引、循环体和边界逐项映射到 CUDA thread、内建坐标、kernel 与边界检查。
- 澄清这不是硬件暗中执行原 `for` 循环，而是程序员显式声明逻辑工作网格，再由 runtime 和硬件把 block/warp 映射到有限 SM 并分批调度。
- 补充“相信硬件”的准确含义：以迭代和 block 独立性换取执行顺序、SM 分配、resident warp 与延迟隐藏方面的调度自由，同时保留程序员对划分、访存、同步和边界的责任。
- 记录 grid-stride loop，说明线程网格只替代适合并行展开的外层循环，kernel 内仍可使用循环；关联 [[MLSys/算子/CUDA Tiling]] 并同步更新 `.agent/index.md` 摘要。

## [2026-09-04] update | Programming Massively Parallel Processors 第二章：Block 执行顺序与硬件可扩展性

- 收录教材关于 thread block 的原文：各 block 处理向量不同部分、可以任意顺序执行，程序员不得假设执行顺序。
- 记录小 GPU 可能只并行 1～2 个 block、大 GPU 可并行 64 或 128 个 block 的对比，说明 CUDA kernel 随硬件规模自动伸缩的可扩展性。
- 补充 warning：隐含依赖 block 执行先后会在不同硬件/调度下产生隐蔽 bug，跨 block 依赖需用多 kernel、atomic 或 cooperative groups 显式表达；同步微调 `.agent/index.md` 摘要。

## [2026-09-06] update | include directory

- 补充 `target_include_directories()` 的 `PUBLIC` / `PRIVATE` / `INTERFACE` 传播范围对比：是否自己用、是否传播给链接它的 target，以及各自典型场景。
- 给出 `mylib` + `app` 的示例说明 PUBLIC 的继承行为，并总结经验法则（公开头文件用 PUBLIC、仅 .cpp 内部用 PRIVATE、header-only 库用 INTERFACE）。
- 指出同一机制同样适用于 `target_link_libraries` / `target_compile_definitions` / `target_compile_options`；同步更新 `.agent/index.md` 摘要。

## [2026-09-07] note | PTC 模式与推理框架 tool_call 的兼容性

- 整理 PTC 与推理框架 tool_call 的分层关系：PTC 是 harness 编排层概念，对 vLLM/SGLang 而言只是一次普通单工具 tool_call，parser 负担反而变小。
- 记录压力转移点：长代码字符串参数的 JSON 转义与流式增量解析、constrained decoding 约束不到 TS 语法、parallel tool calls 特性用不上。
- 指出真正瓶颈在模型侧（是否训练过程序化工具调用格式），并标注框架侧论断为未对照源码验证的通用知识；关联 [[DeepSeek Harness 四种 Agent 模式]] 与 [[vllm 源码随手记]]，更新 `.agent/index.md`。

## [2026-09-07] note | PR Review：单栏与双栏 diff 的选择

- 整理单栏与双栏的阅读侧重点、按屏幕宽度与改动类型选择视图的经验，以及复杂重构需查看完整上下文的注意事项。
- 收录 GitHub 官方视图设置说明，关联 [[git 常用命令#查看单个文件的修改历史]]，并更新 `.agent/index.md`。

## [2026-09-07] note | Subagent 的好处与适用边界

- 整理大模型 Agent 委派 subagent 的六项收益：保护主上下文（对比有损 compaction）、并行加速、规避长上下文劣化、角色与模型异构、故障隔离、主 agent 认知简化。
- 记录三项代价与适用边界：上下文不共享需自包含 prompt、只有结果回流、小任务的协调开销；总结「subagent 本质是用上下文隔离换主 agent 专注力」。
- 关联 [[Cursor Agent Best Practice]]、[[DeepSeek Harness 四种 Agent 模式]]、[[Claude Code Loop 工程：loop、goal 与 schedule]] 与 [[普通对话与 Deep Research：从 Agent 架构理解差异]]，更新 `.agent/index.md`。

## [2026-09-08] note | 通信时间的组成与 α-β 模型

- 整理网络传输时间的二分：传输时延（数据量÷带宽）与传播时延（距离÷传播速度），对应集合通信 α-β 模型 T(n)=α+nβ 与临界消息大小 n*=α/β。
- 记录 NCCL 侧的术语对应：algbw/busbw、Ring vs Tree、Simple/LL/LL128 协议分档，以及小消息下有效 α 被协议开销放大 5–10 倍的经验结论。
- 关联到 DeepEP 两类 kernel 的分工（小消息 decode 优化 α、大消息训练优化 β）与 hook 式通信-计算重叠，链接 [[IBGDA]]、[[DeepEP normal dispatch 各 rank 不同 token 数]]、[[vLLM DP 协调、CUDA Graph 与 DeepEP Low Latency]]，更新 `.agent/index.md`。

## [2026-09-08] note | Recurrent Depth（深度递归）

- 新增 [[MLSys/Recurrent Depth（深度递归）]]：将 recurrent depth 解释为沿网络深度复用参数、迭代更新隐藏表示的 depth-wise recurrence，并用公式和流程图区分普通 Transformer。
- 对比传统 RNN 的时间 / token 方向递推，辨析 reasoning tokens、Agent loop 与 [[MLSys/算子/Linear Attention#3. RNN 形态：推理时只维护一个固定大小的记忆|Linear Attention 的序列递推]]。
- 记录公开信息边界：截至 2026-09-08，OpenAI 官方未确认 GPT-6 Astra 采用 recurrent-depth 架构；同步更新 `.agent/index.md`。

## [2026-09-09] update | vLLM prefix cache 全命中时的末 token 重算

- 在 [[source-code/vllm/vllm 源码随手记#Prefix cache 全命中时仍要重算最后一个 token]] 记录 prefix cache 只复用 KV state、不保存采样所需 logits，因此 prompt 全命中时仍需重算最后一个 token。
- 说明 `allocate_slots()` 对 `num_computed_tokens` 的 block-size aligned 约束会使已计算前缀回退整块，并用 block size 16、prompt 长度 32 的例子区分“获取 logits 只需末 token”与“当前实现可能重算整块”。
- 同步更新 `.agent/index.md` 摘要。

## [2026-09-10] note | AI 代码 Review 策略

- 新建 [[AI-agent/AI 代码 Review 策略]]：针对「AI 产出速率超过人工审查带宽」，把解法从「读得更快」重构为四层分流——机器可验证信号、独立 agent 评审、计划阶段前置拦截、高危代码人眼逐行。
- 记录两条关键推论：「不可验证 = 不可 review」（无测试/无 lint 的改动应先补测试）；「不可 review 就不合并」；以及并行度应由 review 带宽倒推而非机器上限。
- 综合 [[Cursor Agent Best Practice]]、[[Subagent 的好处与适用边界]]、[[Claude Code Loop 工程：loop、goal 与 schedule]]、[[PR Review：单栏与双栏 diff 的选择]]，并将 agent 自审失效挂到 [[Debug 时如何不被思维定势影响]] 的锚定效应与主动证伪上（人机同源失效模式）；同步更新 `.agent/index.md`。

## [2026-09-11] note | Claude Code -p 非交互模式

- 新建 [[AI-agent/claude-code/Claude Code -p 非交互模式]]：记录 `claude -p`/`--print` headless 用法——一次性提问与管道输入、`-c`/`--continue`、`-r`/`--resume`、`--output-format`（text/json/stream-json）、退出码与 `ANTHROPIC_API_KEY` 等环境变量，以及交互模式 vs 脚本调用的选型。
- 关联 [[Claude Code 快捷键]] 与 [[Claude Code Loop 工程：loop、goal 与 schedule]]，更新 `.agent/index.md`。

## [2026-09-11] update | Claude Code Loop 工程：补后台会话实现机制

- 在 [[AI-agent/claude-code/Claude Code Loop 工程：loop、goal 与 schedule]] 第 4 节新增「实现机制」小节：per-user 按需 supervisor 守护进程（闲置自退、respawn/孤儿 adopt/roster、预热 spare 池）、attach 走 PTY 转发故与 `--resume` 互斥、macOS `_daemon_macos_aqua_wrap`、总开关 `CLAUDE_CODE_DISABLE_AGENT_VIEW=1`。
- 依据社区逆向 [how-claude-code-works ch.21](https://github.com/Windy3f3f3f3f/how-claude-code-works/blob/main/en/docs/21-background-fleet.md)（泄露源码 + 二进制字符串），并在笔记中标注证据边界：supervisor 状态机为推断层，非官方文档。

## [2026-09-15] note | 不要努力成为一个比 AI 更好的 AI

- 新建 [[其他/不要努力成为一个比 AI 更好的 AI]]：整理和 AI 相处的六条原则——不比原子能力、当外骨骼、不外包思考、目标变成理解判断负责、不找永恒护城河、把能力和人的价值分开。
- 关联 [[AIPerf：压测 LLM Serving 与多轮数据集]]、[[vllm 源码随手记]]、[[Subagent 的好处与适用边界]]、[[Cursor Agent Best Practice]]、[[AI 代码 Review 策略]]；同步更新 `.agent/index.md`。

## [2026-09-12] note | 双指针

- 新建 [[算法/双指针]]：整理双指针成立的核心前提（指针单调不回头、淘汰即永久），分三种典型形态——有序数组对撞指针、连续区间滑动窗口、链表快慢指针（靠相对位置关系而非单调性）。
- 给出正向识别特征（连续/有序 + 性质随端点单调变化）与反向判断（需要回头找已扫位置时换哈希表/排序二分/DP）。
- 关联 [[算法/单调栈]]（同源的均摊 O(n) 思想），在单调栈笔记补互链，更新 `.agent/index.md`。

## [2026-09-16] note | LRU 抖动（LRU Thrashing）与 KV Cache

- 新建 [[LRU 抖动（LRU Thrashing）与 KV Cache]]：用容量 3、循环访问 `A → B → C → D` 的例子解释 LRU 为何会反复淘汰下一刻就要访问的对象，并区分缓存容量占比与实际命中率。
- 映射到 LLM serving 的 session / prefix KV：活跃工作集略超 GPU KV 容量且请求均匀轮转时，会形成 eviction → prefill/recompute → 再 eviction 的反馈环，令 TTFT、传输流量与吞吐出现临界点附近的非线性退化。
- 记录观测信号和缓解方向，关联 [[vllm 源码随手记]]、[[DeepSeekV4 KV Cache 管理]] 与 [[NIXL]]，并更新 `.agent/index.md`。

## [2026-09-23] note | Claude Code statusline 脚本（含 Kimi 额度显示）

- 新建 [[Claude Code statusline 脚本（含 Kimi 额度显示）]]：沉淀自用 `~/.claude/statusline.sh` 全文，含 cwd/git/模型/推理指标（首字、cache 命中、tok/s）/ctx 占用各段。
- 重点记录 Kimi 额度段：非官方 `coding/v1/usages` 接口的字段结构（limit_5h / limit_month_total / limit_month_code）、60s 缓存 + 后台异步刷新避免阻塞渲染、按 5h 用量变色告警。
- 记录依赖与坑（jq/bc、macOS `date -j` 与 `stat -f` 语法、接口失效时静默消失），关联 [[Claude Code Loop 工程：loop、goal 与 schedule]] 等 claude-code 笔记，并更新 `.agent/index.md`。
## [2026-10-02] note | Performance Analysis and Tuning on Modern CPUs - Chapter 1 Introduction

- 新建 [[book-notes/Performance Analysis and Tuning on Modern CPUs/Chapter 1 Introduction]]：按第一章 1.1–1.7 整理性能低效来源、性能工作的成本/体验/能耗价值、分析与调优的分工、工程投入边界、全书路线和范围。
- 将“测量目标工作负载、以证据定位瓶颈、验证收益并适时停止”总结为本章的实践闭环；关联 [[system-programming/x86 registers]]，同步更新 `.agent/index.md`。

## [2026-10-08] note | Performance Analysis and Tuning on Modern CPUs - Chapter 2 Measuring Performance

- 新建 [[book-notes/Performance Analysis and Tuning on Modern CPUs/Chapter 2 Measuring Performance]]：收录对 §2.5 引文「System-wide high-resolution timer … since an arbitrary starting date」的问答——关机时单调时钟（TSC/HPET 计数器）确实冻结，不跨重启连续；墙上时间由 RTC 纽扣电池 + NTP 校时接力维持，测耗时应用单调时钟（`steady_clock` / `CLOCK_MONOTONIC`）。
- 顺带记录书中 system timer（clock_gettime，约 500ns）与 TSC（__rdtsc，约 5ns）的选型原则；关联 [[book-notes/Performance Analysis and Tuning on Modern CPUs/Chapter 1 Introduction]]，同步更新 `.agent/index.md`。

## [2026-10-08] update | Performance Analysis and Tuning on Modern CPUs - Chapter 2 Measuring Performance

- 在 [[book-notes/Performance Analysis and Tuning on Modern CPUs/Chapter 2 Measuring Performance]] 新增「辨析：两种计时器其实是同一个计数器」：Linux clocksource 优先选 TSC（要求跨核同步 + invariant），`clock_gettime` 读的还是 TSC tick，只是换算成纳秒再经 vDSO/syscall 暴露；两者区别在抽象层次与读取成本，不在计数器本身。
- 补充书中 "nanosecond resolution" 的措辞辨析：resolution 是分辨率/粒度，不等于精度，故几十纳秒级测量不可靠、短事件应用 RDTSC。

## [2026-10-11] note | TUN 模式与系统代理

- 新建 [[system-programming/TUN 模式与系统代理]]：整理 TUN 虚拟网卡接收 IP 数据包的机制、与系统代理的接管范围差异，以及“开启 TUN 不等于全局代理”的两个维度。
- 引用 Linux 内核与 Mihomo 官方文档，关联 [[SSH 端口转发#动态(SOCKS)端口转发]]，同步更新 `.agent/index.md`。

## [2026-10-12] note | Debug 复盘：从寻找答案，到系统性消除不确定性

- 收录用户提供的 Debug 复盘全文至 [[其他/Debug 复盘：从寻找答案，到系统性消除不确定性]]，保留经历、道与术、七步工作流及长期成长总结。
- 补齐 frontmatter，关联 [[Debug 时如何不被思维定势影响]] 与 [[大型项目源码阅读方法论]]，同步更新 `.agent/index.md`。

## [2026-10-14] note | Ego：理解自我形象与应对防御

- 整理本次讨论至 [[生活/Ego：理解自我形象与应对防御]]：以日常自我形象理解 ego，明确这是讨论视角而非严格心理学定义或个人性格判断。
- 记录察觉保护对象、分开事件与评价、延迟回应及允许不完美的四步练习，并保留面对羞辱、抢功和越界时的合理边界。
- 关联 [[如何快速摆脱内耗]]，同步更新 `.agent/index.md`。

## [2026-10-15] ingest | DeepSeek V4.1 Flash 模型架构 Highlights

- 基于用户提供的论文 PDF 与开头截图，新建 [[MLSys/Models/DeepSeek V4.1 Flash 模型架构 Highlights]]：沿 Basic / Architecture 展开 CED、CSA2、分层索引、FP4 KV、SWA Bounded Replay、Single-Pass mHC、Engram、DSpark 和多模态入口。
- 从论文提取 Figure 2–5 到 `assets/MLSys/Models/DeepSeek V4.1 Flash/`；逐节标注章节与页码，区分 global / SWA / persistent KV 口径，说明 bounded replay 的近似性与性能数字的适用范围。
- 关联现有 MLA、DeepSeek V4、KV Cache 管理、DSpark 与 DFlash 笔记，同步更新 `.agent/index.md`。

## [2026-10-15] note | Rendezvous 协议：数据传输与分布式会合

- 新建 [[MLSys/Rendezvous 协议：数据传输与分布式会合]]：整理 MPI / UCX 的握手与数据传输流程、Eager 对比，以及 PyTorch / torchrun 的任务成员会合；区分协议协调与 RDMA 数据搬运。
- 引用 UCX 与 PyTorch 官方文档，关联 [[通信时间的组成与 α-β 模型]]，同步更新 `.agent/index.md`。

## [2026-10-17] update | Performance Analysis and Tuning on Modern CPUs - Chapter 2 Measuring Performance

- 基于用户提供的第二版 PDF 第 23–37 页，将 [[book-notes/Performance Analysis and Tuning on Modern CPUs/Chapter 2 Measuring Performance]] 从计时器问答补全为全章重点笔记，按 §2.1–2.7 用通俗解释、对比表和例子说明公平测量、生产监控、持续测试、分布与加速比、计时器、微基准和主动基准测试。
- 保留并整理关机与时钟问答，依据 Linux / Intel / Google Benchmark 文档修正固定计时开销、跨核 TSC 同步及防优化措施等过于绝对的表述；标清补充内容与原书页码。
- 关联已有 objdump、Debug 复盘及 AIPerf 笔记，同步更新 `.agent/index.md`。

## [2026-10-18] note | AI Pipeline 工作流学习

- 新建 [[AI-agent/Harness Engineering：以 Agent 为中心的工程实践]]：记录学习搭建 AI pipeline 工作流的目标，整理上下文、工具执行、验证反馈、状态与终止条件的初步框架，保留待实践问题。
- 附 Harness Engineering 中英文链接，关联 LLM Wiki、AI 代码 Review、Claude Code Loop 与 Subagent 笔记，同步更新 `.agent/index.md`。

## [2026-10-18] update | Harness Engineering：以 Agent 为中心的工程实践

- 按用户反馈，将“AI Pipeline 工作流学习”重命名为 [[AI-agent/Harness Engineering：以 Agent 为中心的工程实践]]，让标题对应原文主题；同步文件名、正文标题和索引，保留旧标题为 alias。

## [2026-10-18] update | Performance Analysis and Tuning on Modern CPUs

- 将本书现有的第 1、2 章笔记集中到 `book-notes/Performance Analysis and Tuning on Modern CPUs/`，并更新 `.agent/index.md`、历史日志链接与章节间链接。

## [2026-10-19] note | Codex CLI 权限模式速查

- 新建 [[AI-agent/Codex CLI 使用指南#权限模式|Codex CLI 权限模式速查]]，记录 `--yolo` 与 `--dangerously-bypass-approvals-and-sandbox` 的等价关系及权限影响；关联 [[Harness Engineering：以 Agent 为中心的工程实践]] 和 [[LLM Wiki]]，同步更新 `.agent/index.md`。

## [2026-10-20] note | Codex Plan mode：先规划再执行

- 新建 [[AI-agent/Codex CLI 使用指南#Plan mode：先规划再执行|Codex Plan mode：先规划再执行]]，依据 OpenAI 官方说明记录 App、CLI 和 IDE 插件的 `/plan` 入口、先规划再执行的工作方式及适用场景。
- 关联 [[Cursor Agent Best Practice#Plan Mode]] 与 [[Codex CLI 使用指南#权限模式|Codex CLI 权限模式速查]]，同步更新 `.agent/index.md`。

## [2026-10-20] ingest | KernelAgent：硬件反馈驱动的 GPU Kernel 优化

- 基于 PyTorch 文章、固定版本的 KernelAgent 主仓库与公开 H100 运行产物，新建 [[MLSys/KernelAgent：硬件反馈驱动的 GPU Kernel 优化]]，包含整体闭环和 matvec 工作划分两张 Mermaid 图。
- 对照 manager、beam search、orchestrator、验证与测速模块，追踪二维 tile 到一行一个 program 的代码变化；标注 LLM 复盘与源码不一致、SOL 代理指标、`do_bench` 时间单位及停止条件的实际调用路径。
- 关联 Harness Engineering、Subagent、CUDA Tiling 与性能测量读书笔记，同步更新 `.agent/index.md`；本次为静态阅读，未在 H100 上复现实验。

## [2026-10-20] note | Codex CLI 恢复会话（resume）

- 新建 [[AI-agent/Codex CLI 使用指南#恢复会话（resume）|Codex CLI 恢复会话（resume）]]，整理 `codex resume`、`--last`、`--all` 与指定会话 ID 的用法，说明当前工作目录的筛选规则。
- 依据 OpenAI 官方文档及本机 CLI 帮助，关联 [[Codex CLI 使用指南#权限模式|Codex CLI 权限模式速查]]，同步更新 `.agent/index.md`。

## [2026-10-20] update | Codex CLI 使用指南

- 将权限模式、Plan mode 与恢复会话三篇笔记合并为 [[AI-agent/Codex CLI 使用指南]]，保留原有内容、来源和旧标题 aliases，移除独立旧文件。
- 更新历史日志中的链接至对应章节，将 `.agent/index.md` 的三个条目收敛为统一入口。

## [2026-10-20] ingest | KDA：Agent 驱动的 CUDA Kernel 开发工作流

- 基于固定版本的 KDA 主仓库、两个 skill 子模块、技术报告与后续案例，新建 [[MLSys/KDA：Agent 驱动的 CUDA Kernel 开发工作流]]，整理任务契约、计划—执行—验证循环、Humanize、KernelWiki、NCU 与 shape-aware 调优。
- 区分公开工作流、报告实践和后续工具版本，记录实践 roadmap、实验状态与 baseline/NaN/输入分布等验收陷阱；关联 Harness Engineering、LLM Wiki、KernelAgent 与 CUDA 基础笔记，同步更新 `.agent/index.md`。
- 本次为静态阅读与笔记整理，未在 GPU 上复现性能实验。

## [2026-10-20] update | KDA：Agent 驱动的 CUDA Kernel 开发工作流

- 补充 Agent 视角的文件输入关系图，明确 basic-flow 由使用者传递，agent-flow 与 KDA 的 CLAUDE.md 均非独立任务会话保证读取的材料；区分模板、draft 与 plan 的职责和手动交接。
- 固定 Humanize v1.16.0 源码版本，记录 KDA 的三处文档引用及未在代码中调用的边界，追踪计划加载、RLCR Stop hook、独立 Codex 进程、反馈续跑、代码 review 与状态/经验文件。
- 修正“每个候选后自动 review”的潜在误读，标注当前命令的轮次定义与技术报告职责描述的差异，同步更新 `.agent/index.md`。

## [2026-10-22] note | Supermemory 与 Basic Memory：Agent 记忆方案对比

- 新建 [[AI-agent/Supermemory 与 Basic Memory：Agent 记忆方案对比]]，对比两类 Agent 记忆方案的定位、数据模型与接入面：Supermemory 的 namespace / id / taskType / dreaming / searchMode 与隐式抽取，Basic Memory 的 file-first 架构、entity-observation-relation 格式与 MCP 工具面。
- 记录各自优劣与选型分水岭（怕记错 vs 怕没记住），补充组合用法：长期知识层放 Basic Memory，会话记忆层交给 Supermemory；并与 [[AI-agent/LLM Wiki]] 模式做了对照。
- 标注两处实施坑：Supermemory README 示例仍是 v3/v4 写法而主线已到 v5；Basic Memory 安装需 `--prerelease=allow`。
- 来源为两者仓库 README 与官方文档（2026-10），未实际跑通验证；检索质量与性能结论引用官方口径，已记入「待确认」。

## [2026-10-23] ingest | Chapter 3 CPU Microarchitecture

- 基于用户提供的《Performance Analysis and Tuning on Modern CPUs》第二版 PDF 第 38–76 页，新建 [[book-notes/Performance Analysis and Tuning on Modern CPUs/Chapter 3 CPU Microarchitecture]]，按 §3.1–3.9 整理流水线、依赖与重命名、ILP/SIMD/TLP、缓存与主存、虚拟内存和 PMU。
- 核对原书流水线图和 Golden Cove 核心图，绘制简化功能关系图，区分执行与退休、TLB miss 与缺页、指令/µop/字节带宽，以及乱序执行与跨核内存顺序；附自测题和页码索引。
- 关联第二章、x86 registers、objdump、memory order 与 LRU 抖动笔记，同步更新 `.agent/index.md`；未进行硬件性能实验。

## [2026-10-24] note | AI 时代，为什么还要深读技术书籍

- 根据用户提供的思考，新建 [[其他/AI 时代，为什么还要深读技术书籍]]，保留学习四层次、心智模型、认知盲区、阅读方式、能力空心化、选书标准与成长衡量的七部分论述，修复原文对比表格。
- 将 Prefix Cache 例子标为待验证的候选解释，关联 AI 时代的个人原则、源码阅读方法论与 Debug 复盘，同步更新 `.agent/index.md`。

## [2026-10-28] ingest | Ansor：自动生成高性能张量程序

- 基于用户提供的 Ansor OSDI 2020 PDF，新建 [[paper/Ansor：自动生成高性能张量程序]]：从数学定义与 schedule 的区别讲起，整理 sketch 推导、SSRSRS、多级分块、rfactor、进化操作、GBDT 损失和任务预算调度。
- 在 `assets/paper/Ansor：自动生成高性能张量程序/` 保存原论文图 2–11 和表 1、3 的高清截取；逐图解释读法，保留图注、原文章节与印刷/PDF 页码对应。
- 区分推理性能与调优时间、最高值与整体结论，标注 CPU 型号的正文/图注矛盾、AVX-512 设置、FP32/静态 shape 等边界；关联 CUDA Tiling、FlashAttention 和 KernelAgent，并同步更新 `.agent/index.md`。未复现硬件性能实验。

## [2026-10-30] note | argparse 子命令：add_subparsers 与 add_parser

- 新建 [[language/Python/argparse 子命令：add_subparsers 与 add_parser]]，记录「一次开槽、多次填候选」的对象关系、注册与解析的区别、循环注册示例，以及 required、dest 和 set_defaults 的用法。
- 说明同一个 parser 只能建立一次子命令入口、子 parser 可继续嵌套，以及解析后需要显式调用处理函数；关联 [[Codex CLI 使用指南#恢复会话（resume）]] 的子命令用例，同步更新 `.agent/index.md`。

## [2026-10-30] update | Harness Engineering：以 Agent 为中心的工程实践

- 依据 OpenAI 官方中英文原文，将 [[AI-agent/Harness Engineering：以 Agent 为中心的工程实践]] 从学习提纲补充为阅读笔记，涵盖知识导航、应用可读性、可执行架构约束、审查反馈与持续清理。
- 保留原有学习目标及待实践清单，区分原文经验与个人概念拆解、闭环图、任务契约和实践指标；注明效率数字及合并策略的适用边界，标注与既有 Review 笔记的取舍差异。
- 关联 KernelAgent、KDA 等已有案例，补充来源与更新日期，同步更新 `.agent/index.md`；未复现原文内部工程与效率数据。

## [2026-11-07] note | Mamba 的状态转移与短卷积

- 新建 [[MLSys/Mamba 的状态转移与短卷积]]，整理 SSM 全称、Mamba-1 / Mamba-2 的推理缓存形状和逐 token 状态转移。
- 用同一个点积说明时间轴上的 `kernel_size=4` 与窗口展开后通道轴上的分组 `kernel_size=1` 如何等价，并记录二维卷积的对应布局。

## [2026-11-13] note | vLLM vs SGLang：Prefix Cache 管理机制对比

- 根据用户粘贴的讨论新建 [[MLSys/vLLM vs SGLang：Prefix Cache 管理机制对比]]，补全 Trie 压缩与 token 路径示例，整理链式 Block Hash、最长前缀匹配、淘汰与调度的取舍。
- 用官方文档和源码核对匹配粒度与配置条件，记录 103 token 的对齐示例和多轮 Agent 压测口径，同步更新 `.agent/index.md`。

## [2026-11-13] update | vLLM vs SGLang：Prefix Cache 管理机制对比

- 补充 [[MLSys/vLLM vs SGLang：Prefix Cache 管理机制对比]] 中 SGLang 的两处哈希用途，说明树内局部键如何依赖当前节点，以及 HiCache 外部存储如何用上一页哈希编码前缀。

## [2026-11-17] update | Claude Code Loop 工程：loop、goal 与 schedule

- 补充 [[AI-agent/claude-code/Claude Code Loop 工程：loop、goal 与 schedule]] 中 Ralph Loop 自动续跑的用途、原版 Bash 循环和插件的区别，以及 Stop hook 如何识别 Claude 输出的完成标记。
- 按官方文档更新 `/goal` 的三种判定结果、默认 Haiku 与证据来源，并同步更新索引。

## [2026-11-19] note | Agent Harness 文章收集

- 新建 [[AI-agent/Agent Harness 文章收集]]，收录 Anthropic 的上下文工程文章，关联已有 Harness Engineering 阅读笔记并更新索引。

## [2026-11-19] update | Agent Harness 文章收集

- 在 [[AI-agent/Agent Harness 文章收集]] 的「多 Agent 协作」小节收录 Anthropic 的 Claude Research 架构文章，并更新索引。

## [2026-11-19] ingest | Agent 上下文工程：Anthropic 阅读笔记

- 根据 Anthropic 原文新建 [[AI-agent/Agent 上下文工程：Anthropic 阅读笔记]]，整理上下文选择、按需检索和三种长任务策略，补充仓库迁移示例，并更新文章收藏与索引。

## [2026-12-11] update | Linear Attention

- 在 [[MLSys/算子/Linear Attention#5.1 补丁一：Delta Rule（增量更新）]] 补充为什么让 $Sk$ 接近 $v$，用端口更新示例串起残差写入与后续查询，并同步更新索引。

## [2026-12-27] note | CUDA IPC 与 cudaIpcGetMemHandle

- 新建 [[MLSys/CUDA IPC 与 cudaIpcGetMemHandle]]，跟读 NVSHMEM-Tutorial 的缓冲区布局、句柄交换和节点内发送流程，关联 [[UVA、UVM 与 GPUDirect RDMA]]，同步更新目录。

## [2026-12-27] update | CUDA IPC 与 cudaIpcGetMemHandle

- 在 [[MLSys/CUDA IPC 与 cudaIpcGetMemHandle]] 补充 `cudaIpcOpenMemHandle` 的参数和跨进程地址映射示例，说明 P2P 访问方向、barrier 信号区偏移与关闭映射的配对规则。

## [2026-12-28] note | PCIe BAR：CPU 和 RDMA 网卡如何访问 GPU 显存

- 新建 [[MLSys/PCIe BAR：CPU 和 RDMA 网卡如何访问 GPU 显存]]，用地址计算和用户态示例说明 BAR1 映射，区分 nvidia-peermem 与 DMA-BUF 注册路径，跟读 mlx5 从提交 SEND 到读取显存的过程，并更新索引。
