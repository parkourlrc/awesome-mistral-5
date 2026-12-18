# Awesome Mistral 5

[English](README.md) | **简体中文**

Mistral 5 Nano 与 Mistral 5 Flash（代号 NemoChonk）相关资源合集，收录官方文档、部署方案、量化权重、基准与文章。这两款开放权重的多模态 MoE 模型由 Mistral AI 于 2026 年 12 月 17 日发布预览版。

Mistral 5 Nano（API 模型名 `mistral-5-nano`，Hugging Face 名称 `NemoChonk-Nano-95B-A7B-Preview`）总参数 95.2B、激活参数 6.7B，单张 H100 或 H200 即可运行。Mistral 5 Flash（`mistral-5-flash`，`NemoChonk-Flash-422B-A24B-Preview`）总参数 422.1B、激活参数 24.1B，需要 8× H100、4× H200 或 2× B200/B300。两款模型都支持文本与图像输入、1,048,576 token 上下文窗口、low/high/max 三档推理强度，并且是 Mistral 与英伟达通过 Nemotron Coalition 联合预训练的首批模型。两者均为预览版，采用 Mistral 5 Ecosystem Open-Weight License（修改版 MIT 许可），若对外提供模型服务（MaaS）或年营收超过 10 亿美元，需要另行签署商业许可。

收录标准是链接可访问、内容可复现。本清单所有条目都原生面向 Mistral 5 Nano 或 Mistral 5 Flash；社区方案只支持其中一款时，会在说明中标注。快照时间：2026 年 12 月 19 日。预览版价格与限额变动频繁，上线前请核对官方页面。

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0--1.0-lightgrey.svg)](#许可证)

## 目录

- [推广](#推广)
- [模型信息](#模型信息)
- [主要能力与关键事实](#主要能力与关键事实)
- [官方资源](#官方资源)
- [教程与文档](#教程与文档)
- [工具与 SDK](#工具与-sdk)
- [量化权重与检查点](#量化权重与检查点)
- [提示词与配置](#提示词与配置)
- [基准与分析](#基准与分析)
- [文章与评测](#文章与评测)
- [参与贡献](#参与贡献)
- [许可证](#许可证)

## 推广

> 本段为推广内容，不影响清单的收录标准。

[bestapi.fugue.pro](https://bestapi.fugue.pro) 是一个 AI API 中转站，服务方主打稳定、安全和低价，提供主流模型的统一接口，按量计费。

第三方服务，使用前请自行确认可用性、密钥处理方式和计费规则。

## 模型信息

| 项目 | Mistral 5 Nano | Mistral 5 Flash |
| --- | --- | --- |
| API 模型名 | `mistral-5-nano` | `mistral-5-flash` |
| Hugging Face | `mistralai/NemoChonk-Nano-95B-A7B-Preview` | `mistralai/NemoChonk-Flash-422B-A24B-Preview` |
| 发布 | 2026-12-17，Mistral AI（权重 12-16 上传） | 同日 |
| 状态 | 预览版，开放权重 | 预览版，开放权重 |
| 架构 | Gated DeltaProduct（GDP）线性注意力 + 稀疏 MQA（DSA）混合架构；稀疏 MoE，512 个路由专家取前 10，另加 1 个共享专家 | 同系列 |
| 总参数 / 激活参数 | 95.2B / 6.7B | 422.1B / 24.1B |
| 上下文窗口 / 最大输出 | 1,048,576 / 256K token | 同左 |
| 模态 | 文本与图像输入（Pixtral 编码器，最高 1540 px），文本输出 | 同左 |
| 推理强度 | `low`、`high`（默认）、`max` | 同左 |
| 检查点 | 原生 MXFP4 专家权重 + 内置 3 token MTP 草稿头，约 58 GiB（63.3 GB） | 原生 MXFP4 专家权重 + 内置 3 token MTP 草稿头，约 241 GiB（258.3 GB） |
| 最低硬件 | 1× H100 或 H200，或 1× Blackwell GPU（TP=1） | 2× B200/B300（推荐 4 卡）、4× H200 或 8× H100 |
| 许可证 | Mistral 5 Ecosystem Open-Weight License（修改版 MIT） | 同左 |
| API 价格（每百万 token） | 输入 $0.105 / 缓存输入 $0.0125 / 输出 $0.30 | 输入 $0.21 / 缓存输入 $0.025 / 输出 $0.60 |
| Artificial Analysis 智能指数 v5.0.2 | 35.7（Max 档） | 40.4（Max 档） |

数据来自 Mistral 发布博客、两张 Hugging Face 模型卡和官方 vLLM 分支的 README。价格为 2026-12-18 核对的预览版首发价。许可证规定：经营模型服务（MaaS）业务或年营收超过 10 亿美元，须与 Mistral 另行签订商业许可。

## 主要能力与关键事实

- **面向 1M 上下文设计的混合注意力**：40 个解码块由 32 层 Gated DeltaProduct 线性注意力和 8 层 NoPE 稀疏 MQA 组成，另含 28 层潜空间捷径 MoE 和 4 层稠密 FFN。
- **原生 MXFP4 MoE**：512 个路由专家取前 10，外加 1 个共享专家；Blackwell 上走 FlashInfer CuTe-DSL W4A8 内核，Hopper 上走 Humming 内核。
- **内置多 token 预测（MTP）**：两个检查点都自带 3 token MTP 草稿头，官方服务命令为 `--speculative-config '{"method": "mtp", "num_speculative_tokens": 3}'`。
- **推理强度**：`reasoning_effort` 可选 `low`、`high`、`max`。模型卡默认 `high`，官方 vLLM 分支在未传该字段时默认 `low`。`--reasoning-parser mistral` 会把 `[THINK]...[/THINK]` 思考过程放进 `message.reasoning`。
- **视觉**：30 层 Pixtral 视觉编码器，支持原生分辨率最高 1540 px。
- **工具调用**：在 OpenAI 兼容服务上通过 `--tool-call-parser mistral --enable-auto-tool-choice` 启用原生函数调用。
- **分词器**：`n4-v6`，词表约 262K（`tekken.json` v15，需要 `mistral-common` ≥ 2.0.0rc1）。
- **推荐采样参数**：`temperature=1.0`、`top_p=1.0`、`min_p=0.005`。把 `top_p` 降到 0.95 这类更低值会增加无限生成的概率。
- **参考推理引擎**：Mistral 维护的 vLLM 分支，只支持 Hopper（SM90）和数据中心 Blackwell（SM100/SM103）；目前只验证了张量并行；官方明确称其为参考实现，不是追求极限吞吐的版本。
- **运行环境**：Python 3.11–3.14、CUDA 13.x 工具链、PyTorch 2.14.0、FlashInfer 0.7.6.post1。
- **厂商报告成绩**（Artificial Analysis，Max 档）：智能指数 Nano 35.7、Flash 40.4（DeepSeek V4.1 Flash 1214 为 40.6）；编程 Agent 指数 31.1 / 43.1；网络安全指数 64.4 / 65.0。
- **Mistral 参考 vLLM 实测结果**（GB300，`reasoning_effort="high"`）：GSM8K avg@4 97.0（Nano）/ 97.6（Flash）；AIME25 avg@8 94.2 / 93.8；AIME24 avg@8 96.7 / 99.2。
- **预训练**：Mistral 与英伟达通过 Nemotron Coalition 联合预训练的首批模型；第三方汇总称 Nano 预训练用 21T token，Flash 用 30T token。

## 官方资源

- [Mistral 5: Nano and Flash（发布博客）](https://mistral.ai/news/mistral-5/)：官方公告，含基准图表、价格、硬件要求与下载链接（2026-12-17）。
- [Mistral 5 Nano 模型卡](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)：规格、推理强度说明、Artificial Analysis 基准表和 vLLM 用法示例。
- [Mistral 5 Flash 模型卡](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview)：规格、与 DeepSeek V4.1 Flash 1214、GLM-5.3、Amazon Ergo 的对比表以及使用说明。
- [Mistral5-NemoChonk-Preview（vLLM 分支）](https://github.com/mistral/Mistral5-NemoChonk-Preview)：Mistral 维护的 vLLM 分支，含模型实现、MXFP4 内核、稀疏注意力内核和安装服务命令。
- [Mistral 5 Ecosystem Open-Weight License](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/blob/main/LICENSE.md)：修改版 MIT 许可证全文，含模型服务与 10 亿美元营收条款。
- [Mistral 文档：模型总览](https://docs.mistral.ai/getting-started/models/)：官方模型目录与 API 模型标识。
- [Mistral La Plateforme 控制台](https://console.mistral.ai/)：申请 API 密钥并调用 `mistral-5-nano` 与 `mistral-5-flash`。
- [Mistral Vibe](https://github.com/mistralai/mistral-vibe)：Mistral 官方终端编程 Agent；Artificial Analysis 的 Mistral 5 编程 Agent 评测即以 Mistral Vibe 为运行环境。

## 教程与文档

- [Mervin Praison：Mistral 5 Flash 与 Nano 速查](https://mer.vin/news/mistral-5-flash-nano-open-weights-1m-context-pricing-benchmarks/)：一页表汇总参数、价格、基准成绩、拒答率和硬件要求。
- [Apidog：本地运行 Mistral 5 Nano](https://apidog.com/blog/run-mistral-5-nano-locally/)：vLLM 部署步骤、在 80 GB H100 上分配显存的算法，以及何时该用托管 API。
- [aimagick：Mistral 5 Nano 与 Flash 实测、价格与基准](https://aimagick.cc/en/mistral-5-nemochonk-nano-flash/)：解读 Mistral 自建的 monorepo 基准和 301 项多步 Agent 任务测试。
- [dev.to：单张 H100 跑 Mistral 5 Flash 与 Nano](https://dev.to/mmontuori/mistral-5-flash-and-nano-95b-model-fits-on-a-single-h100-and-beats-mistral-large-4-e00)：解释 95B 模型如何放进单张 80 GB 显卡，并与 Mistral Large 4 对比。
- [LiteLLM：Mistral 5 Nano 价格页](https://models.litellm.ai/models/mistral-5-nano)：机器可读的价格参考，含上下文、最大输出和缓存读取价，2026-12-18 核对。

## 工具与 SDK

以下为 Mistral 5 Nano 与 Mistral 5 Flash 的推理引擎和部署方案。除特别说明外均为社区项目，多数在发布后 24 小时内写成，速度数据均为作者自测。

- [tonyd2wild/Mistral5-NemoChonk-Nano-DGX-Spark](https://github.com/tonyd2wild/Mistral5-NemoChonk-Nano-DGX-Spark)：在单台 DGX Spark 上以完整 1,048,576 token 上下文运行 Nano 的 vLLM 方案，支持 MTP、视觉和工具调用（作者称单用户解码 71.5 tok/s）。
- [tonyd2wild/Mistral5-NemoChonk-Flash-4x-DGX-Spark](https://github.com/tonyd2wild/Mistral5-NemoChonk-Flash-4x-DGX-Spark)：用 4 台 DGX Spark、200 GbE RoCE 上张量并行 4 运行 Flash，支持 1M 上下文与 MTP。
- [tonyd2wild/Mistral5-NemoChonk-Nano-4x-RTX3090](https://github.com/tonyd2wild/Mistral5-NemoChonk-Nano-4x-RTX3090)：4 张 RTX 3090 上的 vLLM TP4 方案，Marlin MXFP4 专家、默认 262K 上下文、MTP 3。
- [boomskats/gufochonk](https://github.com/boomskats/gufochonk)：AMD Strix Halo（`gfx1151`）上的 Gufo 文本生成扩展，支持深度 3 的 MTP；作者称 30.6K 上下文下预填充 597 tok/s、解码 41.4 tok/s。
- [constantix/radiance-nemochonk](https://github.com/constantix/radiance-nemochonk)：Radiance C++20/HIP 推理服务的分支，新增 Nano 95B-A7B 支持及 AMD 显卡 TP1/TP2/TP4 基准。
- [GaetanLepage/nemochonk.nix](https://github.com/GaetanLepage/nemochonk.nix)：Nix flake，基于 Mistral 的 vLLM 分支构建，支持 Nano 与 Flash，目标 CUDA 架构 12.0/12.1。
- [benjaminpetit/nemochonk-gb10](https://github.com/benjaminpetit/nemochonk-gb10)：Docker 镜像，在 NVIDIA GB10（DGX Spark、华硕 Ascent GX10）上走分支的 Hopper 内核路径运行 Nano。
- [davidkinnes/NemoChonk-Nano-95B-DGX-Spark](https://github.com/davidkinnes/NemoChonk-Nano-95B-DGX-Spark)：单台 DGX Spark 部署方案，可选 TensorFold 引擎 + NVFP4 专家权重，或 vLLM Docker 后端。
- [lucasmcoleman/nemochonk-gufo-extension](https://github.com/lucasmcoleman/nemochonk-gufo-extension)：实验性 Gufo 扩展，直接读取官方 safetensors 在 Strix Halo 上运行 Nano（作者称 2 草稿 token 时 53–61 tok/s）。
- [V3sr/chonk.cpp](https://github.com/V3sr/chonk.cpp)：修改版 llama.cpp 构建，在单张 24 GB RTX 3090 上运行 Nano，MXFP4 专家放在内存（作者称解码 107.9 tok/s）。
- [PaulWCZ/nemochonk_mlx](https://github.com/PaulWCZ/nemochonk_mlx)：Apple Silicon 的 MLX 移植，带 OpenAI 与 Anthropic 兼容服务（作者称开启 MTP 后 56–58 tok/s，含 30 层视觉通路）。
- [arnavprabhu/Machonk](https://github.com/arnavprabhu/Machonk)：Metal 4 / Apple M5 NAX 推理引擎和 ≤45 GB 的 MXFP3/MXFP4 量化器，让 Nano 能装进 64 GB 的 Mac。
- [totally-tim/chonkengine-dual-sparks](https://github.com/totally-tim/chonkengine-dual-sparks)：C++20/CUDA 引擎，支持双 DGX Spark（RoCEv2 上 TP=2）或单张 Blackwell 显卡运行 Nano。
- [MKRWW/nemochonk-ampere](https://github.com/MKRWW/nemochonk-ampere)：让 Nano 跑在 Ampere 显卡（如两张 RTX 3090）上的 vLLM 补丁，附 REAP 专家剪枝工具。
- [ouroborosofficial/nemochonk-engine](https://github.com/ouroborosofficial/nemochonk-engine)：基于 Basalt 的推理引擎与非对称 imatrix 量化工具；作者称 16 GB 消费级显卡加 64 GB 内存可跑 262K 上下文。
- [Enntity/sparkchonk](https://github.com/Enntity/sparkchonk)：一条命令在单台 DGX Spark 上启动文本与视觉的 OpenAI 兼容服务，1M 窗口、4 路并发。
- [yannicklevederpvtl/mistral5-nano-sm120](https://github.com/yannicklevederpvtl/mistral5-nano-sm120)：面向消费级/工作站 Blackwell SM120（如 RTX PRO 6000）的轻量方案，专家走 Humming，稀疏 MQA 走 Triton。
- [ericlewis/spark-nemochonk](https://github.com/ericlewis/spark-nemochonk)：在 4 台或 8 台 DGX Spark 上通过 RoCEv2 运行 Flash 的可复现栈（TP4 或交换网络 TP8）。
- [flozi00/nemochonk-vllm](https://github.com/flozi00/nemochonk-vllm)：纯 Python 的 NemoChonk vLLM 插件，支持 LoRA 服务与 SM12x 回退。
- [ondigo-winder/mistral5-nano-rocm](https://github.com/ondigo-winder/mistral5-nano-rocm)：在 AMD RDNA3.5/RDNA4 ROCm 上为 Nano 编写的实验性融合 FP8 MQA 预填充内核。

## 量化权重与检查点

- [ggml-org/NemoChonk-Nano-95B-A7B-Preview-GGUF](https://huggingface.co/ggml-org/NemoChonk-Nano-95B-A7B-Preview-GGUF)：llama.cpp（ggml-org）团队发布的 GGUF 量化。
- [unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF)：Unsloth 的 Nano GGUF 量化。
- [lmstudio-community/NemoChonk-Nano-95B-A7B-Preview-GGUF](https://huggingface.co/lmstudio-community/NemoChonk-Nano-95B-A7B-Preview-GGUF)：面向 LM Studio 的 GGUF 版本。
- [mlx-community/NemoChonk-Nano-95B-A7B-Preview-oQ4e-mtp](https://huggingface.co/mlx-community/NemoChonk-Nano-95B-A7B-Preview-oQ4e-mtp)：Apple Silicon 用的 4-bit MLX 量化，保留 MTP 草稿头。
- [sojufx/NemoChonk-Nano-95B-A7B-Preview-NVFP4](https://huggingface.co/sojufx/NemoChonk-Nano-95B-A7B-Preview-NVFP4)：面向单台 DGX Spark 的 NVFP4 社区检查点，配有公开的部署方案。
- [WaveCut/NemoChonk-Nano-95B-A7B-Preview-MXFP4-NInfer-all](https://huggingface.co/WaveCut/NemoChonk-Nano-95B-A7B-Preview-MXFP4-NInfer-all)：适配 NInfer 引擎的 MXFP4 权重包。
- [rapidraid/NemoChonk-Nano-95B-A7B-MXFP4-Basalt](https://huggingface.co/rapidraid/NemoChonk-Nano-95B-A7B-MXFP4-Basalt)：供 Basalt 本地推理引擎使用的 MXFP4 权重包。

## 提示词与配置

- **从官方服务命令起步**：`vllm serve <检查点路径> --tokenizer-mode mistral --config-format mistral --load-format mistral --reasoning-parser mistral --tool-call-parser mistral --enable-auto-tool-choice --max-model-len 1048576`。量化方式会自动识别，无需传 `--quantization`。
- **按请求调节推理强度**：在请求体里传 `reasoning_effort` 为 `low`、`high` 或 `max`。延迟敏感场景用 low，多步推理用 max；模型卡默认 high。
- **采样参数**：`temperature=1.0`、`top_p=1.0`、`min_p=0.005`。`min_p` 是 vLLM 扩展参数，用 OpenAI SDK 时通过 `extra_body` 传入。
- **模型卡的提示词建议**：在系统消息中写清任务、输出格式和约束；对输出结构要求严格时加少样本示例；Agent 场景把任务拆成明确步骤并列出可调用工具。
- **上下文预算**：1× GB300 上 Nano 约可同时容纳 27 个满长度 1M 请求，4× GB300 上 Flash 约为 19 个。80 GB 显卡上应调低 `--max-model-len` 给 KV 缓存留空间。

## 基准与分析

- [ErwanLorteau/mistral-5-nano-benchmarks](https://github.com/ErwanLorteau/mistral-5-nano-benchmarks)：通过 OpenRouter 对 Nano 在 low、high、max 三档下的独立评测（AIME 2026 为 96.7 / 97.5 / 100.0；GPQA Diamond 为 83.8 / 90.9 / 91.9）。
- [RNA4219/nemochonk-nano-routing-map](https://github.com/RNA4219/nemochonk-nano-routing-map)：对官方 MXFP4 检查点全部 28 个 MoE 层 × 512 个专家、544,736 个 token（1.525 亿次路由）的专家路由分析。
- [Furious-Industries/Nemochonk-Nano-SM120-Blackwell-Bench](https://github.com/Furious-Industries/Nemochonk-Nano-SM120-Blackwell-Bench)：在 6 张 RTX 5060 Ti 上运行 Nano 的 35 条固定请求基准、运行补丁与结果。
- [synthetic0x/heretic-mistral5](https://github.com/synthetic0x/heretic-mistral5)：面向 Mistral 5 的子空间保护拒答消融与评测工具，附已发布的 Heretic 检查点。

## 文章与评测

- [机器之心：开放权重模型前五！Mistral 联手英伟达连发两款新模型](https://www.jiqizhixin.com/articles/2026-12-18-7)：中文解读两款模型、英伟达联合预训练、定价，以及与 DeepSeek V4.1 Flash、Amazon Ergo 的对比。
- [Hacker News：Mistral 5 Nano and Flash](https://news.ycombinator.com/item?id=50940325)：发布讨论帖，约 1,600 分。
- [CellCog：Mistral 5 Flash 与 Nano——规格、基准与许可证](https://cellcog.ai/blog/mistral-5-flash-nano/)：简明梳理模型规模、硬件、许可条款和 AA 智能指数图。
- [OfficeChai：Mistral 5 Nano 在 Artificial Analysis 智能指数得 35.7](https://officechai.com/ai/mistral-5-nano-benchmarks-95b-open-model-scores-35-7-on-artificial-analysis-intelligence-index-beats-much-larger-rivals-on-hallucinations/)：把 Nano 与 Flash、DeepSeek V4.1 Flash、Amazon Ergo、Claude Opus 5.5 横向对比。
- [AI Frontier Post：Flash 与 Nano 官方模型卡、基准与 10 亿美元许可条款](https://aifrontierpost.com/articles/mistral-5-flash-nano-official-cards-benchmarks-licence-nvidia-dec17/)：从磁力链泄露到官方模型卡的时间线，含 OpenRouter 定价。
- [Pasquale Pillitteri：Mistral 开放权重发布 NemoChonk，即 Mistral 5 Flash 与 Nano](https://pasqualepillitteri.it/news/43693/mistral-5-nemochonk-flash-nano-pesi-aperti)：意大利语报道，覆盖 MoE 结构、文件体积和修改版 MIT 许可。
- [College Simplified：Mistral 与英伟达发布 NemoChonks](https://www.collegesimplified.in/blogs/mistral-nvidia-nemochonks-mistral-5-nano-flash-open-weight-moe-1m-context-single-gpu)：梳理 Nemotron Coalition 合作、1M 上下文和单卡效率。
- [Apidog：Mistral 5 是什么？Nano 与 Flash](https://apidog.com/blog/what-is-mistral-5-nano-flash/)：API 模型名、上下文上限与首发预览价格表。

## 参与贡献

欢迎提交 PR。请确认链接可访问，并在说明中写清资源与 Mistral 5 Nano 或 Mistral 5 Flash 的关系，以及支持哪一款模型。失效链接会定期清理。

## 许可证

本清单采用 [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/)。引用文章、图片和商标的版权归原作者所有。“Mistral”“Mistral 5”“NemoChonk”及相关名称是 Mistral AI 的商标，本项目为社区维护，与 Mistral AI 及 NVIDIA 无隶属关系。