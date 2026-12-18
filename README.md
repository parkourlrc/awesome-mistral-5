# Awesome Mistral 5

**English** | [简体中文](README.zh-CN.md)

A curated list of resources for Mistral 5 Nano and Mistral 5 Flash (codenamed NemoChonk), the open-weight multimodal Mixture-of-Experts models that Mistral AI released in preview on December 17, 2026: official documentation, deployment recipes, quantized checkpoints, benchmarks, and reviews.

Mistral 5 Nano (`mistral-5-nano`, Hugging Face `NemoChonk-Nano-95B-A7B-Preview`) has 95.2B total parameters with 6.7B active and runs on one H100 or H200. Mistral 5 Flash (`mistral-5-flash`, `NemoChonk-Flash-422B-A24B-Preview`) has 422.1B total parameters with 24.1B active and needs 8× H100, 4× H200, or 2× B200/B300. Both take text and images, hold a 1,048,576-token context window, offer low/high/max reasoning effort, and were jointly pretrained with NVIDIA through the Nemotron Coalition. Both are previews under the Mistral 5 Ecosystem Open-Weight License, a modified MIT license with a commercial carve-out for model-as-a-service or companies above $1B in annual revenue.

Inclusion criteria: the link works and the resource is reproducible. Everything listed targets Mistral 5 Nano or Mistral 5 Flash natively; where a community recipe covers only one of the two models, the description says so. Snapshot: December 19, 2026. Preview pricing and limits change often; check the official pages before you commit to a deployment.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0--1.0-lightgrey.svg)](#license)

## Contents

- [Promotion](#promotion)
- [Model details](#model-details)
- [Capabilities and key facts](#capabilities-and-key-facts)
- [Official resources](#official-resources)
- [Guides and tutorials](#guides-and-tutorials)
- [Tools and SDKs](#tools-and-sdks)
- [Quantized checkpoints and weights](#quantized-checkpoints-and-weights)
- [Prompts and configuration](#prompts-and-configuration)
- [Benchmarks and analysis](#benchmarks-and-analysis)
- [Articles and reviews](#articles-and-reviews)
- [Contributing](#contributing)
- [License](#license)

## Promotion

> Promotional content. It does not affect the list's inclusion criteria.

[bestapi.fugue.pro](https://bestapi.fugue.pro) is an AI API relay. The operator advertises it as stable, secure, and low-cost, with a unified endpoint for common models and usage-based billing.

Third-party service. Check availability, key handling, and billing terms before use.

## Model details

| Item | Mistral 5 Nano | Mistral 5 Flash |
| --- | --- | --- |
| API model ID | `mistral-5-nano` | `mistral-5-flash` |
| Hugging Face | `mistralai/NemoChonk-Nano-95B-A7B-Preview` | `mistralai/NemoChonk-Flash-422B-A24B-Preview` |
| Announced | December 17, 2026, Mistral AI (weights posted December 16) | Same |
| Status | Preview, open weights | Preview, open weights |
| Architecture | Hybrid Gated DeltaProduct (GDP) linear attention + sparse MQA (DSA); sparse MoE with 512 routed experts (top-10) plus one shared expert | Same family |
| Total / active parameters | 95.2B / 6.7B | 422.1B / 24.1B |
| Context window / max output | 1,048,576 / 256K tokens | Same |
| Modalities | Text and image input (Pixtral encoder, up to 1540 px), text output | Same |
| Reasoning effort | `low`, `high` (default), `max` | Same |
| Checkpoint | Native MXFP4 experts with a built-in 3-token MTP drafter, about 58 GiB (63.3 GB) | Native MXFP4 experts with a built-in 3-token MTP drafter, about 241 GiB (258.3 GB) |
| Minimum hardware | 1× H100 or H200, or 1× Blackwell GPU (TP=1) | 2× B200/B300 (4 recommended), 4× H200, or 8× H100 |
| License | Mistral 5 Ecosystem Open-Weight License (modified MIT) | Same |
| API price per 1M tokens | $0.105 input / $0.0125 cached / $0.30 output | $0.21 input / $0.025 cached / $0.60 output |
| Artificial Analysis Intelligence Index v5.0.2 | 35.7 (Max) | 40.4 (Max) |

Figures come from the Mistral launch post, the two Hugging Face model cards, and the official vLLM fork README. Prices are launch preview prices checked on December 18, 2026. The license requires a separate commercial agreement if you operate a model-as-a-service business or exceed $1B in annual revenue.

## Capabilities and key facts

- **Hybrid attention for 1M tokens**: 40 decoder blocks combine 32 Gated DeltaProduct linear-attention layers with 8 NoPE sparse MQA layers, plus 28 latent-shortcut MoE layers and 4 dense FFNs.
- **Native MXFP4 MoE**: 512 routed experts with top-10 routing plus one shared expert, running on FlashInfer CuTe-DSL W4A8 kernels on Blackwell and Humming kernels on Hopper.
- **Built-in multi-token prediction**: both checkpoints ship a 3-token MTP drafter; the reference server enables it with `--speculative-config '{"method": "mtp", "num_speculative_tokens": 3}'`.
- **Reasoning effort**: `reasoning_effort` accepts `low`, `high`, or `max`. The model cards default to `high`; the vLLM fork defaults to `low` when the field is omitted. `--reasoning-parser mistral` moves `[THINK]...[/THINK]` traces into `message.reasoning`.
- **Vision**: a 30-layer Pixtral vision encoder accepts native-resolution images up to 1540 px.
- **Tools**: native function calling through `--tool-call-parser mistral --enable-auto-tool-choice` on the OpenAI-compatible server.
- **Tokenizer**: `n4-v6` with roughly 262K vocabulary (`tekken.json` v15, `mistral-common` ≥ 2.0.0rc1).
- **Recommended sampling**: `temperature=1.0`, `top_p=1.0`, `min_p=0.005`. Lower `top_p` values such as 0.95 increase the chance of endless generations.
- **Reference engine**: a Mistral-maintained vLLM fork for Hopper (SM90) and datacenter Blackwell (SM100/SM103) only; tensor parallelism is the only validated parallel mode; Mistral calls it a reference implementation, not a maximum-throughput build.
- **Serving stack**: Python 3.11–3.14, CUDA 13.x toolchain, PyTorch 2.14.0, FlashInfer 0.7.6.post1.
- **Vendor-reported scores** (Artificial Analysis, Max effort): Intelligence Index 35.7 for Nano and 40.4 for Flash (DeepSeek V4.1 Flash 1214 scores 40.6); Coding Agent Index 31.1 and 43.1; Cyber Index 64.4 and 65.0.
- **Mistral's reference vLLM results** (GB300, `reasoning_effort="high"`): GSM8K avg@4 97.0 (Nano) / 97.6 (Flash); AIME25 avg@8 94.2 / 93.8; AIME24 avg@8 96.7 / 99.2.
- **Pretraining**: the first model Mistral jointly pretrained with NVIDIA through the Nemotron Coalition; third-party summaries cite 21T pretraining tokens for Nano and 30T for Flash.

## Official resources

- [Mistral 5: Nano and Flash (launch post)](https://mistral.ai/news/mistral-5/): official announcement with benchmark charts, pricing, hardware requirements, and download links (December 17, 2026).
- [Mistral 5 Nano model card](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview): specifications, reasoning-effort guide, Artificial Analysis benchmark tables, and vLLM usage examples.
- [Mistral 5 Flash model card](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview): specifications, comparison against DeepSeek V4.1 Flash 1214, GLM-5.3, and Amazon Ergo, and usage notes.
- [Mistral5-NemoChonk-Preview (vLLM fork)](https://github.com/mistral/Mistral5-NemoChonk-Preview): Mistral-maintained vLLM fork with model implementations, MXFP4 kernels, sparse-attention kernels, and install and serve commands.
- [Mistral 5 Ecosystem Open-Weight License](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/blob/main/LICENSE.md): full text of the modified MIT license, including the model-as-a-service and $1B revenue clauses.
- [Mistral docs: models overview](https://docs.mistral.ai/getting-started/models/): official model catalog and API model identifiers.
- [Mistral La Plateforme console](https://console.mistral.ai/): API keys and usage for `mistral-5-nano` and `mistral-5-flash`.
- [Mistral Vibe](https://github.com/mistralai/mistral-vibe): Mistral's official terminal coding agent; Artificial Analysis ran the Mistral 5 coding-agent evaluations in the Mistral Vibe harness.

## Guides and tutorials

- [Mervin Praison: Mistral 5 Flash and Nano quick reference](https://mer.vin/news/mistral-5-flash-nano-open-weights-1m-context-pricing-benchmarks/): one-page table of parameters, pricing, benchmark scores, refusal rates, and hardware requirements.
- [Apidog: Run Mistral 5 Nano locally](https://apidog.com/blog/run-mistral-5-nano-locally/): vLLM setup walkthrough, GPU sizing arithmetic for an 80 GB H100, and when to prefer the hosted API.
- [aimagick: Mistral 5 Nano and Flash tests, pricing, benchmarks](https://aimagick.cc/en/mistral-5-nemochonk-nano-flash/): walks through Mistral's in-house monorepo and 301-task agent benchmarks.
- [dev.to: Mistral 5 Flash and Nano on a single H100](https://dev.to/mmontuori/mistral-5-flash-and-nano-95b-model-fits-on-a-single-h100-and-beats-mistral-large-4-e00): explains how the 95B model fits on one 80 GB GPU and compares it with Mistral Large 4.
- [LiteLLM: Mistral 5 Nano pricing page](https://models.litellm.ai/models/mistral-5-nano): machine-readable pricing reference with context, max output, and cache-read price checked on December 18, 2026.

## Tools and SDKs

Inference engines and deployment recipes for Mistral 5 Nano and Mistral 5 Flash. All are community projects unless stated otherwise; most were written within 24 hours of the release, so treat reported speeds as author measurements.

- [tonyd2wild/Mistral5-NemoChonk-Nano-DGX-Spark](https://github.com/tonyd2wild/Mistral5-NemoChonk-Nano-DGX-Spark): vLLM recipe serving Nano on one DGX Spark at the full 1,048,576-token context with MTP, vision, and tool calling (author reports 71.5 tok/s single-user decode).
- [tonyd2wild/Mistral5-NemoChonk-Flash-4x-DGX-Spark](https://github.com/tonyd2wild/Mistral5-NemoChonk-Flash-4x-DGX-Spark): serves Flash across four DGX Sparks with tensor parallel 4 over 200 GbE RoCE, 1M context, and MTP.
- [tonyd2wild/Mistral5-NemoChonk-Nano-4x-RTX3090](https://github.com/tonyd2wild/Mistral5-NemoChonk-Nano-4x-RTX3090): vLLM TP4 recipe for four RTX 3090s with Marlin MXFP4 experts, 262K default context, and MTP 3.
- [boomskats/gufochonk](https://github.com/boomskats/gufochonk): Gufo text-generation extension for Nano on AMD Strix Halo (`gfx1151`) with MTP depth-3; author reports 597 tok/s prefill and 41.4 tok/s decode at 30.6K context.
- [constantix/radiance-nemochonk](https://github.com/constantix/radiance-nemochonk): fork of the Radiance C++20/HIP inference server adding Nano 95B-A7B with TP1/TP2/TP4 AMD benchmarks.
- [GaetanLepage/nemochonk.nix](https://github.com/GaetanLepage/nemochonk.nix): Nix flake that builds Mistral's vLLM fork for Nano and Flash, targeting CUDA capabilities 12.0/12.1.
- [benjaminpetit/nemochonk-gb10](https://github.com/benjaminpetit/nemochonk-gb10): Docker image that runs Nano on NVIDIA GB10 machines (DGX Spark, ASUS Ascent GX10) through the fork's Hopper kernel paths.
- [davidkinnes/NemoChonk-Nano-95B-DGX-Spark](https://github.com/davidkinnes/NemoChonk-Nano-95B-DGX-Spark): single-DGX-Spark setup offering a TensorFold engine with NVFP4 experts or a vLLM Docker backend.
- [lucasmcoleman/nemochonk-gufo-extension](https://github.com/lucasmcoleman/nemochonk-gufo-extension): experimental Gufo extension serving Nano on Strix Halo directly from the released safetensors (author reports 53–61 tok/s with 2 drafts).
- [V3sr/chonk.cpp](https://github.com/V3sr/chonk.cpp): patched llama.cpp build that runs Nano on a single 24 GB RTX 3090 with MXFP4 experts in system RAM (author reports 107.9 tok/s decode).
- [PaulWCZ/nemochonk_mlx](https://github.com/PaulWCZ/nemochonk_mlx): Apple Silicon MLX port with an OpenAI- and Anthropic-compatible server (author reports 56–58 tok/s with MTP and a 30-layer vision path).
- [arnavprabhu/Machonk](https://github.com/arnavprabhu/Machonk): Metal 4 / Apple M5 NAX inference engine and ≤45 GB MXFP3/MXFP4 quantizer that fits Nano on a 64 GB Mac.
- [totally-tim/chonkengine-dual-sparks](https://github.com/totally-tim/chonkengine-dual-sparks): C++20/CUDA engine for Nano on two DGX Sparks (TP=2 over RoCEv2) or a single Blackwell GPU.
- [MKRWW/nemochonk-ampere](https://github.com/MKRWW/nemochonk-ampere): vLLM patches that run Nano on Ampere cards such as two RTX 3090s, plus REAP expert-pruning tooling.
- [ouroborosofficial/nemochonk-engine](https://github.com/ouroborosofficial/nemochonk-engine): inference engine and asymmetric imatrix quantization toolkit built on Basalt; author reports 262K context on a 16 GB consumer GPU plus 64 GB RAM.
- [Enntity/sparkchonk](https://github.com/Enntity/sparkchonk): one-command OpenAI-compatible server with text and vision on one DGX Spark, a 1M-token window, and four decode lanes.
- [yannicklevederpvtl/mistral5-nano-sm120](https://github.com/yannicklevederpvtl/mistral5-nano-sm120): thin recipe for consumer/workstation Blackwell SM120 (for example RTX PRO 6000) using Humming experts and Triton sparse-MQA.
- [ericlewis/spark-nemochonk](https://github.com/ericlewis/spark-nemochonk): reproducible Flash stack across 4× or 8× DGX Spark nodes over RoCEv2 (TP4 or switched-fabric TP8).
- [flozi00/nemochonk-vllm](https://github.com/flozi00/nemochonk-vllm): Python-only vLLM plugin for NemoChonk with LoRA-enabled serving and SM12x fallbacks.
- [ondigo-winder/mistral5-nano-rocm](https://github.com/ondigo-winder/mistral5-nano-rocm): experimental fused FP8 MQA prefill kernels for Nano on AMD RDNA3.5/RDNA4 ROCm.

## Quantized checkpoints and weights

- [ggml-org/NemoChonk-Nano-95B-A7B-Preview-GGUF](https://huggingface.co/ggml-org/NemoChonk-Nano-95B-A7B-Preview-GGUF): GGUF quantizations published by the llama.cpp (ggml-org) team.
- [unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF): Unsloth's GGUF quantizations of Nano.
- [lmstudio-community/NemoChonk-Nano-95B-A7B-Preview-GGUF](https://huggingface.co/lmstudio-community/NemoChonk-Nano-95B-A7B-Preview-GGUF): GGUF build packaged for LM Studio.
- [mlx-community/NemoChonk-Nano-95B-A7B-Preview-oQ4e-mtp](https://huggingface.co/mlx-community/NemoChonk-Nano-95B-A7B-Preview-oQ4e-mtp): 4-bit MLX quantization for Apple Silicon that keeps the MTP drafter.
- [sojufx/NemoChonk-Nano-95B-A7B-Preview-NVFP4](https://huggingface.co/sojufx/NemoChonk-Nano-95B-A7B-Preview-NVFP4): NVFP4 community checkpoint for a single DGX Spark, paired with a public serving recipe.
- [WaveCut/NemoChonk-Nano-95B-A7B-Preview-MXFP4-NInfer-all](https://huggingface.co/WaveCut/NemoChonk-Nano-95B-A7B-Preview-MXFP4-NInfer-all): MXFP4 weight pack formatted for the NInfer engine.
- [rapidraid/NemoChonk-Nano-95B-A7B-MXFP4-Basalt](https://huggingface.co/rapidraid/NemoChonk-Nano-95B-A7B-MXFP4-Basalt): MXFP4 pack for the Basalt local inference engine.

## Prompts and configuration

- **Start from the official server**: `vllm serve <checkpoint> --tokenizer-mode mistral --config-format mistral --load-format mistral --reasoning-parser mistral --tool-call-parser mistral --enable-auto-tool-choice --max-model-len 1048576`. Quantization is auto-detected, so no `--quantization` flag is needed.
- **Reasoning effort per request**: pass `reasoning_effort` as `low`, `high`, or `max` in the chat request body. Low for latency-sensitive calls, max for multi-step reasoning; the model cards default to high.
- **Sampling**: use `temperature=1.0`, `top_p=1.0`, `min_p=0.005`. `min_p` is a vLLM extension and goes through `extra_body` in the OpenAI SDK.
- **Prompting tips from the model cards**: give a clear system message with task, format, and constraints; add few-shot examples for strict output structure; decompose agentic workflows into explicit steps and list the tools the model may call.
- **Context budgeting**: each Nano checkpoint holds roughly 27 concurrent full-length 1M-token requests on 1× GB300, and 4× GB300 holds about 19 for Flash. Lower `--max-model-len` on 80 GB cards to leave room for KV cache.

## Benchmarks and analysis

- [ErwanLorteau/mistral-5-nano-benchmarks](https://github.com/ErwanLorteau/mistral-5-nano-benchmarks): independent evaluation of Nano via OpenRouter at low, high, and max reasoning effort (AIME 2026 96.7 / 97.5 / 100.0; GPQA Diamond 83.8 / 90.9 / 91.9).
- [RNA4219/nemochonk-nano-routing-map](https://github.com/RNA4219/nemochonk-nano-routing-map): expert-routing trace over 544,736 tokens (152.5M routing decisions) covering all 28 MoE layers × 512 experts of the official MXFP4 checkpoint.
- [Furious-Industries/Nemochonk-Nano-SM120-Blackwell-Bench](https://github.com/Furious-Industries/Nemochonk-Nano-SM120-Blackwell-Bench): frozen 35-request benchmark, runtime patches, and results from running Nano on six RTX 5060 Ti GPUs.
- [synthetic0x/heretic-mistral5](https://github.com/synthetic0x/heretic-mistral5): subspace-protected refusal-ablation and evaluation harness for Mistral 5, with a released Heretic checkpoint.

## Articles and reviews

- [机器之心: 开放权重模型前五！Mistral 联手英伟达连发两款新模型](https://www.jiqizhixin.com/articles/2026-12-18-7): Chinese analysis of both models, NVIDIA co-pretraining, pricing, and head-to-head scores against DeepSeek V4.1 Flash and Amazon Ergo.
- [Hacker News: Mistral 5 Nano and Flash](https://news.ycombinator.com/item?id=50940325): launch discussion thread with about 1,600 points.
- [CellCog: Mistral 5 Flash and Nano — Specs, Benchmarks, License](https://cellcog.ai/blog/mistral-5-flash-nano/): concise breakdown of model size, hardware, license terms, and the AA Intelligence Index chart.
- [OfficeChai: Mistral 5 Nano scores 35.7 on Artificial Analysis Intelligence Index](https://officechai.com/ai/mistral-5-nano-benchmarks-95b-open-model-scores-35-7-on-artificial-analysis-intelligence-index-beats-much-larger-rivals-on-hallucinations/): compares Nano with Flash, DeepSeek V4.1 Flash, Amazon Ergo, and Claude Opus 5.5.
- [AI Frontier Post: official Flash and Nano cards, benchmarks, and the $1B licence carve-out](https://aifrontierpost.com/articles/mistral-5-flash-nano-official-cards-benchmarks-licence-nvidia-dec17/): timeline of the drop from magnet links to official model cards, including OpenRouter pricing.
- [Pasquale Pillitteri: Mistral releases NemoChonk, Mistral 5 Flash and Nano with open weights](https://pasqualepillitteri.it/news/43693/mistral-5-nemochonk-flash-nano-pesi-aperti): Italian report covering MoE structure, file sizes, and the modified MIT license.
- [College Simplified: Mistral and NVIDIA release NemoChonks](https://www.collegesimplified.in/blogs/mistral-nvidia-nemochonks-mistral-5-nano-flash-open-weight-moe-1m-context-single-gpu): overview of the Nemotron Coalition partnership, 1M context, and single-GPU efficiency.
- [Apidog: What Is Mistral 5? Nano and Flash](https://apidog.com/blog/what-is-mistral-5-nano-flash/): API model IDs, context limits, and the launch preview price table.

## Contributing

Pull requests are welcome. Make sure the link works and state how the resource relates to Mistral 5 Nano or Mistral 5 Flash, and which of the two models it supports. Dead links are removed periodically.

## License

This list is released under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Copyrights for quoted articles, images, and trademarks remain with their owners. "Mistral", "Mistral 5", "NemoChonk", and related names are trademarks of Mistral AI. This list is community-maintained and not affiliated with Mistral AI or NVIDIA.