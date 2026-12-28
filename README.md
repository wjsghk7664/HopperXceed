# HopperXceed

<!-- XCEED-HUB-BANNER-V1 -->
> 🚀 **Unified Hub `v1.1.0` is Live:** Built from **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)** (all 6 NVIDIA architectures `sm_70..sm_121a` + `sm_61`, MoE + Dense + Mixed-GPU, native `FITQ 2.0` & `XQ v2.2`). Star & Watch **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)** · [Interactive Setup Hub](https://wjsghk7664.github.io/CUDAXceed/) · [XceedSimulator](https://karwin7664-xceed-simulator.static.hf.space) · [Discussions](https://github.com/wjsghk7664/CUDAXceed/discussions)

<p align="center">
  <strong>English</strong> &nbsp;|&nbsp; <a href="README.ko.md">한국어</a> &nbsp;|&nbsp; <a href="README.zh-CN.md">简体中文</a> &nbsp;|&nbsp; <a href="README.ja.md">日本語</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-v1.1.0-10B981.svg" alt="Version: v1.1.0" />
  <img src="https://img.shields.io/badge/Arch-Hopper%20(sm__90a)-76B900.svg" alt="Hopper sm_90a" />
  <img src="https://img.shields.io/badge/Scope-MoE%20%2B%20Dense-0D9488.svg" alt="Scope" />
  <img src="https://img.shields.io/badge/Upstream-CUDAXceed%20v1.1.0-2563EB.svg" alt="Upstream CUDAXceed v1.1.0" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-F59E0B.svg" alt="License: MIT" /></a>
</p>

Specialized derivative repository deterministically exported from upstream **[CUDAXceed v1.1.0](https://github.com/wjsghk7664/CUDAXceed)** (`CX_ARCH_PACKS=hopper;ampere;portable`, `CX_MODEL_SCOPE=all`).

---

## Key Architecture Highlights

- **Native Hopper `sm_90a` WGMMA + TMA 2D + 228 KiB FA3/MLA**: 3-warpgroup ping-pong `wgmma.mma_async` (`m64nNk16` FP16 & `m64nNk32` FP8 E4M3), hardware 2D TMA (`cp.async.bulk.tensor.2d`), fused `W4A8-FP8` (`NVFP4`/`MXFP4` → FP8 E4M3 WGMMA), Programmatic Dependent Launch (`PDL`), and 50 MiB L2 persistence (`CUPTI dropped=0`, `STL=0`).
- **Native `FITQ 2.0` & `XQ v2.2` Support**: Full native `FITQ 2.0` (`Container v2`, 15 trellis codes + Plain8 + Block-128 A8 + 8-way AVX2 CPU offload) and `XQ v2.2` (`VXQ v2.1`, `ATXQ v2`, `TXQ v1`, `hxq_wgmma_sm90.cuh`), alongside `NVFP4`/`MXFP4`/`MXFP8`, `FITQ 1.0`/`FITQ-128`, `VTQ 1.0`, and GGUF/SafeTensors.
- **Verified H100 80GB SXM5 Cycle 5 Roofline**: `Qwen4-35B-A3B` reaches **`21,598.8 tok/s`** 4K prefill and **`671.62 tok/s`** lossless `DFlash2-B16` (`E[τ]=9.07`); `NemoChonk-Nano-95B` (`MXFP4`) reaches **`9,933.2 tok/s`** 4K prefill (`5.03×`) and **`200.64 tok/s`** RAW decode; `Muse-30B` (`FITQ 2.0`) reaches **`9,883.1 tok/s`** 4K prefill (`5.80×`), **`125.71 tok/s`** RAW, and **`677.23 / 764.40 tok/s`** at `C=16`.

---

## Repository Profile

| Property | Value |
| :--- | :--- |
| **Release Version** | **`v1.1.0`** (synced from `CUDAXceed` main incl. `XQ v2.2` + PR #18/#19) |
| **Target Architecture** | **Hopper (`sm_90a`)** — H100 SXM5 80GB, H100 PCIe 80GB, H100 NVL 94GB, H200 SXM 141GB, GH200 Grace Hopper |
| **Model Scope** | **Full MoE/Hybrid + Universal Dense/VLM** (`Hy4.1-flash`, `Qwen4`, `Mistral 5`, `Gemma 4`, `DeepSeek-V4.1`, `NemoChonk`, `Muse-Glimmer`, `Llama 3.3`, `Qwen 3`) |
| **CMake Axes** | `CX_ARCH_PACKS=hopper;ampere;portable` · `CX_MODEL_SCOPE=all` · `CX_CUDA_ARCH=90a-real` |
| **Emitted Binaries** | `vx` multicall binary + symlinks (`vx-serve`, `vx-prefill`, `vx-spec`, `vx-tier`) |
| **CUDA Toolkit** | CUDA 12.8 / 12.9+ (12.9+ recommended for `sm_90a` WGMMA/TMA & `--compress-mode=size`) |
| **Companion Sibling Fork** | **[HopperXceed-Dense](https://github.com/wjsghk7664/HopperXceed-Dense)** |
| **Quantization Codecs** | **`FITQ 2.0`**, **`XQ v2.2`** (`VXQ v2.1`/`ATXQ v2`/`TXQ v1`), `W4A8-FP8` (`NVFP4`/`MXFP4`), `FP8 E4M3`, `FITQ 1.0`/`FITQ-128`, `VTQ 1.0`, GGUF |

---

## Quick Start

### 1. Build & Test

```bash
# CUDA build (sm_90a profile pre-activated via fork/profile.cmake, -Werror)
cmake -S . -B build-cuda -G Ninja -DCMAKE_BUILD_TYPE=Release -DVX_WERROR=ON
cmake --build build-cuda -j

# Host-only unit tests (no GPU required)
cmake -S . -B build-host -G Ninja -DCMAKE_BUILD_TYPE=Release -DVX_CUDA=OFF -DVX_WERROR=ON
cmake --build build-host -j && ctest --test-dir build-host --output-on-failure
```

### 2. Run & Serve

```bash
# Verify compiled Architecture x Model matrix & GPU kernel self-checks (0 failures expected)
./build-cuda/vx arch-matrix --live
./build-cuda/vx gpu-kcheck --synthetic
./build-cuda/vx dense kcheck

# Probe GPUs & inspect VRAM/offload plan
./build-cuda/vx probe
./build-cuda/vx plan /path/to/model-00001.gguf --notice

# OpenAI / Anthropic / Responses / Ollama HTTP server (lossless default + DFlash2)
VX_DFLASH2_MODEL=./models/drafter_dflash2 \
  ./build-cuda/vx serve /path/to/model-00001.gguf --stages auto --lang-guard auto --host 127.0.0.1 --port 8080

# TTFT-separated pure prefill benchmark
./build-cuda/vx-prefill prefill /path/to/model-00001.gguf \
  --prompts benchmarks/prompts/qwen4_35b/sparkdash/structured_c1.json \
  --kv f16 --context 32768 --bench 4
```

---

## Verified Physical Benchmarks (`v1.1.0` Cycle 5 Final)

All figures below are verified verbatim on a physical **1× NVIDIA H100 80GB HBM3 SXM5** (`sm_90a`, 132 SMs, measured HBM3 `2,905–2,972 GB/s`, `CUPTI dropped=0`, `STL=0`) using TensorFold `sparkDash` (EN) + `sparkDash-KO` (KO), TTFT-separated `vx-prefill`, and strict lossless verification (`--no-relax`).

| Model | Quantization & Placement | Pure Prefill (`tok/s`) | Lossless RAW Decode (`T=0.0`, `tok/s`) | Lossless Spec Decode (`T=0.0` / `T=0.7`, `tok/s` & `E[τ]`) | Multi-User Serve (`T=0.0`, `tok/s`) | C0 → Cycle 5 Final |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`Muse-Glimmer-1.5-30B-FITQ2-16G-32k`** | **FITQ 2.0** (`3.61 bpw`, `11.69 GiB`, 100% HBM3, INT8 KV) | 4K: **`9,883.1`** / 16K: **`8,960.1`** / 32K: **`8,095.9`** | `M=1` Struct: **`125.71`** | — | `C=16`: **`677.23`** agg / **`764.40`** pure | 4K/16K/32K PF **`5.80× / 5.35× / 4.94×`**, `C=16` **`4.91×`**, `STL=0` |
| **`AX-Muse-Glimmer-1.5-30B-NVFP4`** | **NVFP4-SP** (`W4A8-FP8` WGMMA, `4.50 bpw`, `14.60 GiB`, 100% HBM3, INT8 KV) | 4K: **`10,067.4`** / 16K: **`8,938.4`** / 32K: **`8,074.0`** | `M=1` Struct: **`84.76`** | — | `C=16`: **`789.15`** agg / **`870.93`** pure | 4K/16K/32K PF **`5.41× / 4.91× / 4.55×`**, RAW **`3.85×`**, `C=16` **`3.20× / 2.93×`** |
| **`VX-Qwen4-35B-A3B-KO-FITQ-3.4bpw`** | **FITQ-128** `3.4 bpw` (100% HBM3 `10,240` experts `13.27 GB`, `f16` KV) + `DFlash2-B16` | 4K: **`21,598.8`** / 16K: **`19,169.8`** / 32K: **`18,093.4`** | EN Struct **`229.50`** / Code **`228.34`** / Prose **`229.53`** | `DFlash2-B16` EN `T=0.0`: Struct **`671.62`** (`E[τ]=9.07`), Code **`569.80`** (`7.94`); EN `T=0.7`: Code **`640.66`** (`9.77`); KO `T=0.0`: Struct **`630.33`** (`8.47`), Code **`601.29`** (`7.94`) | — | 4K/16K/32K PF **`+20.0% / +16.9% / +17.3%`**, `CUPTI dropped=0` |
| **`BX-NemoChonk-Nano-95B-Uncensored-MXFP4`** | **MXFP4** (`W4A8-FP8` WGMMA, 100% HBM3 `47.92 GiB` experts, `f16` KV) | 4K: **`9,933.2`** / 16K: **`9,812.0`** *(4/4 deterministic `next=23683`)* | `T=0.0` Struct: **`200.64`** *(min TTFT `61 ms`)* | — | — | 4K/16K PF **`5.03× / 5.00×`**, `CUPTI dropped=0` |

---

## Verification & Documentation

- **H100 `sm_90a` Gate (`GCC 13.3 + CUDA 12.9`, `-DVX_WERROR=ON`)**: `37/37` CTest (`47.02 s`), `vx dense kcheck` `0 failure(s)`, `vx gpu-kcheck --synthetic` Hopper `0 failure(s)`, `CUPTI dropped=0`, WGMMA `STL=0`.
- **Full Documentation**: [docs/BENCHMARKS.md](docs/BENCHMARKS.md) · [docs/MODELS.md](docs/MODELS.md) · [docs/CLI_AND_ENV.md](docs/CLI_AND_ENV.md) · [docs/RELEASE_NOTES_v1.1.0.md](docs/RELEASE_NOTES_v1.1.0.md) · [docs/ARCH_FORK_GUIDE.md](docs/ARCH_FORK_GUIDE.md).
- **License**: [MIT](LICENSE) · [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
