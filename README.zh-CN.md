# HopperXceed

<!-- XCEED-HUB-BANNER-V1 -->
> 🚀 **统一主线 `v1.1.0` 已发布：** 由 **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)** （覆盖全部 6 代 NVIDIA 架构 `sm_70..sm_121a` + `sm_61`，MoE + Dense + 异构多卡，原生 `FITQ 2.0` 与 `XQ v2.2`）自动导出的专属分支仓库。**[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)** · [交互式配置中心](https://wjsghk7664.github.io/CUDAXceed/) · [XceedSimulator](https://karwin7664-xceed-simulator.static.hf.space) · [社区讨论](https://github.com/wjsghk7664/CUDAXceed/discussions)

<p align="center">
  <a href="README.md">English</a> &nbsp;|&nbsp; <a href="README.ko.md">한국어</a> &nbsp;|&nbsp; <strong>简体中文</strong> &nbsp;|&nbsp; <a href="README.ja.md">日本語</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-v1.1.0-10B981.svg" alt="Version: v1.1.0" />
  <img src="https://img.shields.io/badge/Arch-Hopper%20(sm__90a)-76B900.svg" alt="Hopper sm_90a" />
  <img src="https://img.shields.io/badge/Scope-MoE%20%2B%20Dense-0D9488.svg" alt="Scope" />
  <img src="https://img.shields.io/badge/Upstream-CUDAXceed%20v1.1.0-2563EB.svg" alt="Upstream CUDAXceed v1.1.0" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-F59E0B.svg" alt="License: MIT" /></a>
</p>

由上游 **[CUDAXceed v1.1.0](https://github.com/wjsghk7664/CUDAXceed)** 确定性导出的 Hopper 专属衍生仓库（`CX_ARCH_PACKS=hopper;ampere;portable`，`CX_MODEL_SCOPE=all`）。

---

## 核心架构亮点

- **原生 Hopper `sm_90a` WGMMA + TMA 2D + 228 KiB FA3/MLA**：3-warpgroup 乒乓 `wgmma.mma_async`（`m64nNk16` FP16 与 `m64nNk32` FP8 E4M3）、硬件 2D TMA（`cp.async.bulk.tensor.2d`）、融合 `W4A8-FP8`（`NVFP4`/`MXFP4` → FP8 E4M3 WGMMA）、`PDL`（Programmatic Dependent Launch）以及 50 MiB L2 驻留策略（`CUPTI dropped=0`、`STL=0`）。
- **原生 `FITQ 2.0` 与 `XQ v2.2` 支持**：完整支持 `FITQ 2.0`（`Container v2`、15 码网格、Plain8、Block-128 A8、8 路 AVX2 CPU 卸载）与 `XQ v2.2`（`VXQ v2.1`、`ATXQ v2`、`TXQ v1`、`hxq_wgmma_sm90.cuh`），同时兼容 `NVFP4`/`MXFP4`/`MXFP8`、`FITQ 1.0`/`FITQ-128`、`VTQ 1.0` 及 GGUF/SafeTensors。
- **H100 80GB SXM5 Cycle 5 Roofline 实测**：`Qwen4-35B-A3B` 4K 预填充 **`21,598.8 tok/s`**、无损 `DFlash2-B16` **`671.62 tok/s`**（`E[τ]=9.07`）；`NemoChonk-Nano-95B`（`MXFP4`）4K 预填充 **`9,933.2 tok/s`**（`5.03×`）、RAW **`200.64 tok/s`**；`Muse-30B`（`FITQ 2.0`）4K 预填充 **`9,883.1 tok/s`**（`5.80×`）、RAW **`125.71 tok/s`**、`C=16` **`677.23 / 764.40 tok/s`**。

---

## 仓库配置

| 属性 | 说明 |
| :--- | :--- |
| **发布版本** | **`v1.1.0`**（同步自 `CUDAXceed` main，含 `XQ v2.2` + PR #18/#19） |
| **目标架构** | **Hopper (`sm_90a`)** — H100 SXM5 80GB、H100 PCIe 80GB、H100 NVL 94GB、H200 SXM 141GB、GH200 Grace Hopper |
| **模型范围** | **全量 MoE/Hybrid + 通用 Dense/VLM**（`Hy4.1-flash`、`Qwen4`、`Mistral 5`、`Gemma 4`、`DeepSeek-V4.1`、`NemoChonk`、`Muse-Glimmer`、`Llama 3.3`、`Qwen 3`） |
| **CMake 参数轴** | `CX_ARCH_PACKS=hopper;ampere;portable` · `CX_MODEL_SCOPE=all` · `CX_CUDA_ARCH=90a-real` |
| **输出二进制** | `vx` 多合一二进制 + 符号链接（`vx-serve`、`vx-prefill`、`vx-spec`、`vx-tier`） |
| **CUDA 工具链** | CUDA 12.8 / 12.9+（推荐 12.9+ 以启用 `sm_90a` WGMMA/TMA 与 `--compress-mode=size`） |
| **姊妹仓库** | **[HopperXceed-Dense](https://github.com/wjsghk7664/HopperXceed-Dense)** |
| **量化编解码器** | **`FITQ 2.0`**、**`XQ v2.2`**（`VXQ v2.1`/`ATXQ v2`/`TXQ v1`）、`W4A8-FP8`（`NVFP4`/`MXFP4`）、`FP8 E4M3`、`FITQ 1.0`/`FITQ-128`、`VTQ 1.0`、GGUF |

---

## 快速开始

### 1. 构建与测试

```bash
# CUDA 构建（通过 fork/profile.cmake 自动启用 sm_90a 配置，-Werror）
cmake -S . -B build-cuda -G Ninja -DCMAKE_BUILD_TYPE=Release -DVX_WERROR=ON
cmake --build build-cuda -j

# 仅主机单元测试（无需 GPU）
cmake -S . -B build-host -G Ninja -DCMAKE_BUILD_TYPE=Release -DVX_CUDA=OFF -DVX_WERROR=ON
cmake --build build-host -j && ctest --test-dir build-host --output-on-failure
```

### 2. 运行与服务

```bash
# 验证编译架构 × 模型矩阵与 GPU 内核自检（预期 0 failures）
./build-cuda/vx arch-matrix --live
./build-cuda/vx gpu-kcheck --synthetic
./build-cuda/vx dense kcheck

# 探测 GPU 并查看显存/卸载规划
./build-cuda/vx probe
./build-cuda/vx plan /path/to/model-00001.gguf --notice

# OpenAI / Anthropic / Responses / Ollama HTTP 服务（默认无损 + DFlash2）
VX_DFLASH2_MODEL=./models/drafter_dflash2 \
  ./build-cuda/vx serve /path/to/model-00001.gguf --stages auto --lang-guard auto --host 127.0.0.1 --port 8080

# TTFT 分离纯预填充基准测试
./build-cuda/vx-prefill prefill /path/to/model-00001.gguf \
  --prompts benchmarks/prompts/qwen4_35b/sparkdash/structured_c1.json \
  --kv f16 --context 32768 --bench 4
```

---

## 物理硬件实测基准（`v1.1.0` Cycle 5 终版）

以下所有数据均在实机 **1× NVIDIA H100 80GB HBM3 SXM5**（`sm_90a`，132 SMs，实测 HBM3 `2,905–2,972 GB/s`，`CUPTI dropped=0`，`STL=0`）上使用 TensorFold `sparkDash`（EN）+ `sparkDash-KO`（KO）、TTFT 分离 `vx-prefill` 与严格无损校验（`--no-relax`）直接测得。

| 模型 | 量化与放置 | 纯预填充 (`tok/s`) | 无损 RAW 解码 (`T=0.0`, `tok/s`) | 无损投机解码 (`T=0.0` / `T=0.7`, `tok/s` & `E[τ]`) | 多并发服务 (`T=0.0`, `tok/s`) | C0 → Cycle 5 终版 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`Muse-Glimmer-1.5-30B-FITQ2-16G-32k`** | **FITQ 2.0** (`3.61 bpw`, `11.69 GiB`, 100% HBM3, INT8 KV) | 4K: **`9,883.1`** / 16K: **`8,960.1`** / 32K: **`8,095.9`** | `M=1` Struct: **`125.71`** | — | `C=16`: **`677.23`** agg / **`764.40`** pure | 4K/16K/32K PF **`5.80× / 5.35× / 4.94×`**, `C=16` **`4.91×`**, `STL=0` |
| **`AX-Muse-Glimmer-1.5-30B-NVFP4`** | **NVFP4-SP** (`W4A8-FP8` WGMMA, `4.50 bpw`, `14.60 GiB`, 100% HBM3, INT8 KV) | 4K: **`10,067.4`** / 16K: **`8,938.4`** / 32K: **`8,074.0`** | `M=1` Struct: **`84.76`** | — | `C=16`: **`789.15`** agg / **`870.93`** pure | 4K/16K/32K PF **`5.41× / 4.91× / 4.55×`**, RAW **`3.85×`**, `C=16` **`3.20× / 2.93×`** |
| **`VX-Qwen4-35B-A3B-KO-FITQ-3.4bpw`** | **FITQ-128** `3.4 bpw` (100% HBM3 `10,240` experts `13.27 GB`, `f16` KV) + `DFlash2-B16` | 4K: **`21,598.8`** / 16K: **`19,169.8`** / 32K: **`18,093.4`** | EN Struct **`229.50`** / Code **`228.34`** / Prose **`229.53`** | `DFlash2-B16` EN `T=0.0`: Struct **`671.62`** (`E[τ]=9.07`), Code **`569.80`** (`7.94`); EN `T=0.7`: Code **`640.66`** (`9.77`); KO `T=0.0`: Struct **`630.33`** (`8.47`), Code **`601.29`** (`7.94`) | — | 4K/16K/32K PF **`+20.0% / +16.9% / +17.3%`**, `CUPTI dropped=0` |
| **`BX-NemoChonk-Nano-95B-Uncensored-MXFP4`** | **MXFP4** (`W4A8-FP8` WGMMA, 100% HBM3 `47.92 GiB` experts, `f16` KV) | 4K: **`9,933.2`** / 16K: **`9,812.0`** *(4/4 deterministic `next=23683`)* | `T=0.0` Struct: **`200.64`** *(min TTFT `61 ms`)* | — | — | 4K/16K PF **`5.03× / 5.00×`**, `CUPTI dropped=0` |

---

## 验证门禁与文档

- **H100 `sm_90a` 验证门禁（`GCC 13.3 + CUDA 12.9`，`-DVX_WERROR=ON`）**：`37/37` CTest（`47.02 s`）、`vx dense kcheck` `0 failure(s)`、`vx gpu-kcheck --synthetic` Hopper `0 failure(s)`、`CUPTI dropped=0`、WGMMA `STL=0`。
- **完整文档**：[docs/BENCHMARKS.zh-CN.md](docs/BENCHMARKS.zh-CN.md) · [docs/MODELS.zh-CN.md](docs/MODELS.zh-CN.md) · [docs/CLI_AND_ENV.md](docs/CLI_AND_ENV.md) · [docs/RELEASE_NOTES_v1.1.0.zh-CN.md](docs/RELEASE_NOTES_v1.1.0.zh-CN.md) · [docs/ARCH_FORK_GUIDE.zh-CN.md](docs/ARCH_FORK_GUIDE.zh-CN.md)。
- **许可证**：[MIT](LICENSE) · [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
