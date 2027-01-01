# HopperXceed

<!-- XCEED-HUB-BANNER-V1 -->
> 🚀 **통합 본진 `CUDAXceed v1.2.4` 출시:** 이 세대 특화 포크는 6개 네이티브 아키텍처(`sm_70..sm_121a` + `sm_61`) 통합 엔진 **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)**에서 빌드됩니다. **[본진 Star & Watch](https://github.com/wjsghk7664/CUDAXceed)** · [인터랙티브 셋업 허브](https://wjsghk7664.github.io/CUDAXceed/) · [XceedSimulator](https://karwin7664-xceed-simulator.static.hf.space) · [Discussions](https://github.com/wjsghk7664/CUDAXceed/discussions) · [후원하기](https://github.com/sponsors/wjsghk7664)

<p align="center">
  <a href="README.md">English</a> &nbsp;|&nbsp; <strong>한국어</strong> &nbsp;|&nbsp; <a href="README.zh-CN.md">简体中文</a> &nbsp;|&nbsp; <a href="README.ja.md">日本語</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-v1.2.4-10B981.svg" alt="Version: v1.2.4" />
  <img src="https://img.shields.io/badge/Arch-Hopper%20(sm__90a)-76B900.svg" alt="Hopper sm_90a" />
  <img src="https://img.shields.io/badge/Scope-MoE%20%2B%20Dense-0D9488.svg" alt="Scope" />
  <img src="https://img.shields.io/badge/Upstream-CUDAXceed%20v1.2.4-2563EB.svg" alt="Upstream CUDAXceed v1.2.4" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-F59E0B.svg" alt="License: MIT" /></a>
</p>

업스트림 **[CUDAXceed v1.2.4](https://github.com/wjsghk7664/CUDAXceed)**에서 결정론적으로 내보낸 Hopper 전용 파생 저장소입니다 (`CX_ARCH_PACKS=hopper;ampere;portable`, `CX_MODEL_SCOPE=all`).

---

## 핵심 아키텍처 하이라이트

- **네이티브 Hopper `sm_90a` WGMMA + TMA 2D + 228 KiB FA3/MLA + 네이티브 `MXFP8`**: 3-워프그룹 핑퐁 `wgmma.mma_async` (`m64nNk16` FP16 및 `m64nNk32` FP8 E4M3), 하드웨어 2D TMA (`cp.async.bulk.tensor.2d`), 네이티브 **`MXFP8` WGMMA** (**`667.0 TFLOPS`** H100 / **`695.9–700.8 TFLOPS`** `2× H200`, `0 B` 스필), 퓨즈드 `W4A8-FP8` (`NVFP4`/`MXFP4` → FP8 E4M3 WGMMA), `PDL`(Programmatic Dependent Launch), 50 MiB L2 지속성(`CUPTI dropped=0`, `STL=0`).
- **네이티브 `FITQ 2.0`, `XQ v4.0` / `XQ-KV v2` 및 `DeepSeek-V4.1` 진짜 멀티슬롯 연속 배칭**: `FITQ 2.0`(`Container v2`, 15-code trellis + Plain8 + Block-128 A8 + 8-way AVX2 CPU 오프로드), `XQ v4.0` 및 `XQ-KV v2`(`VXQ v2.1`, `ATXQ v2`, `TXQ v1`), `DeepSeek-V4.1` 진짜 `M = B` 연속 배칭(슬롯별 상주 CSA2 KV 최대 `16`슬롯, Hopper `sm_90a` `0 B` 스필 sparse attention, `lamport2=0ULP`)과 함께 `NVFP4`/`MXFP4`/`MXFP8`, `FITQ 1.0`/`FITQ-128`, `VTQ 1.0`, GGUF/SafeTensors를 지원합니다.
- **실물 `1× H100` Cycle 11b 및 `2× H200` 100% 풀-VRAM Cycle 2 Roofline 실측**:
  - `1× H100 80GB SXM5`: `Muse-30B FITQ 2.0` 4K **`11,951.1 tok/s`**(`7.01×`) · `C=16` **`908.65 / 1,036.84`**, `Muse-30B NVFP4-SP` 4K **`12,235.0`**(`6.58×`) · `M=1` **`127.74`** · `C=16` **`1,106.24 / 1,248.65`**, `Qwen4-35B` 4K **`23,262.9`** · 무손실 `DFlash2-B16` **`826.59`**(`E[τ]=9.07`), `NemoChonk-Nano-95B` 16K **`13,254.0`**(`6.75×`) · `MTP` **`373.41`** · `C=16` **`1,252.93`**.
  - `2× H200 141GB HBM3e NV18` (100% 풀-VRAM): `NemoChonk-422B MXFP4` 16K **`6,235.8`** · `M=1` **`115.33`** · `MTP` **`166.72`**(KO Code **`229.33`**) · 무플래그 `C=16` RAW **`578.54`** steady / **`642.69`** overlap-dec(C1 자동-DP 대비 `3.81×`); `DeepSeek-V4.1-Flash VTQ-T3` 4K/16K/32K **`6,241.0 / 7,920.9 / 8,227.0`**(정확 `next=223/685/4693`) · `lamport2=0ULP` RAW **`130.00`** · 무손실 `DSpark` EN **`320.41`** & KO **`322.38`**(`E[τ]=6.35`).

---

## 저장소 프로필

| 항목 | 값 |
| :--- | :--- |
| **릴리즈 버전** | **`v1.2.4`** (`CUDAXceed v1.2.4` main 동기화: Cycle 11b, `2× H200` Cycle 2, `ds41` `M=B` 배칭, `XQ v4.0`/`XQ-KV v2`, PR `#21`/`#24`/`#25`/`#26` 포함) |
| **대상 아키텍처** | **Hopper (`sm_90a`)** — H100 SXM5 80GB, H100 PCIe 80GB, H100 NVL 94GB, H200 SXM 141GB, GH200 Grace Hopper |
| **모델 범위** | **전체 MoE/Hybrid + 범용 Dense/VLM** (`Hy4.1-flash`, `Qwen4`, `Mistral 5`, `Gemma 4`, `DeepSeek-V4.1`, `NemoChonk`, `Muse-Glimmer`, `Llama 3.3`, `Qwen 3`) |
| **CMake 축** | `CX_ARCH_PACKS=hopper;ampere;portable` · `CX_MODEL_SCOPE=all` · `CX_CUDA_ARCH=90a-real` |
| **생성 바이너리** | `vx` 멀티콜 바이너리 + 심볼릭 링크 (`vx-serve`, `vx-prefill`, `vx-spec`, `vx-tier`) |
| **CUDA 툴킷** | CUDA 12.8 / 12.9 / 13.x (`sm_90a` WGMMA/TMA 및 `--compress-mode=size` 기준 12.9+ 권장) |
| **자매 포크** | **[HopperXceed-Dense](https://github.com/wjsghk7664/HopperXceed-Dense)** |
| **양자화 코덱** | **`FITQ 2.0`**, **`XQ v4.0` / `XQ-KV v2`** (`VXQ v2.1`/`ATXQ v2`/`TXQ v1`), **`MXFP8`** WGMMA, `W4A8-FP8` (`NVFP4`/`MXFP4`), `FP8 E4M3`, `FITQ 1.0`/`FITQ-128`, `VTQ 1.0`, GGUF |

---

## 빠른 시작

### 1. 빌드 및 테스트

```bash
# CUDA 빌드 (fork/profile.cmake에서 sm_90a 프로필 자동 활성화, -Werror)
cmake -S . -B build-cuda -G Ninja -DCMAKE_BUILD_TYPE=Release -DVX_WERROR=ON
cmake --build build-cuda -j

# 호스트 단위 테스트 (GPU 불필요)
cmake -S . -B build-host -G Ninja -DCMAKE_BUILD_TYPE=Release -DVX_CUDA=OFF -DVX_WERROR=ON
cmake --build build-host -j && ctest --test-dir build-host --output-on-failure
```

### 2. 실행 및 서빙

```bash
# 아키텍처 × 모델 매트릭스 및 GPU 커널 자가 검증 (0 failures 확인)
./build-cuda/vx arch-matrix --live
./build-cuda/vx gpu-kcheck --synthetic
./build-cuda/vx dense kcheck

# GPU 탐색 및 VRAM/오프로드 플랜 확인
./build-cuda/vx probe
./build-cuda/vx plan /path/to/model-00001.gguf --notice

# OpenAI / Anthropic / Responses / Ollama HTTP 서버 (무손실 기본값 + DFlash2)
VX_DFLASH2_MODEL=./models/drafter_dflash2 \
  ./build-cuda/vx serve /path/to/model-00001.gguf --stages auto --lang-guard auto --host 127.0.0.1 --port 8080

# TTFT 분리 순수 프리필 벤치마크
./build-cuda/vx-prefill prefill /path/to/model-00001.gguf \
  --prompts benchmarks/prompts/qwen4_35b/sparkdash/structured_c1.json \
  --kv f16 --context 32768 --bench 4
```

---

## 실물 하드웨어 검증 벤치마크 (`v1.1.0` Cycle 5 최종)

아래 수치는 실물 **1× NVIDIA H100 80GB HBM3 SXM5** (`sm_90a`, 132 SMs, 실측 HBM3 `2,905–2,972 GB/s`, `CUPTI dropped=0`, `STL=0`)에서 TensorFold `sparkDash` (EN) + `sparkDash-KO` (KO), TTFT 분리 `vx-prefill`, 엄격 무손실(`--no-relax`) 조건으로 직접 실측한 결과입니다.

| 모델 | 양자화 및 배치 | 순수 프리필 (`tok/s`) | 무손실 RAW 디코드 (`T=0.0`, `tok/s`) | 무손실 투기 디코딩 (`T=0.0` / `T=0.7`, `tok/s` & `E[τ]`) | 멀티 유저 서빙 (`T=0.0`, `tok/s`) | C0 → Cycle 5 최종 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`Muse-Glimmer-1.5-30B-FITQ2-16G-32k`** | **FITQ 2.0** (`3.61 bpw`, `11.69 GiB`, 100% HBM3, INT8 KV) | 4K: **`9,883.1`** / 16K: **`8,960.1`** / 32K: **`8,095.9`** | `M=1` Struct: **`125.71`** | — | `C=16`: **`677.23`** agg / **`764.40`** pure | 4K/16K/32K PF **`5.80× / 5.35× / 4.94×`**, `C=16` **`4.91×`**, `STL=0` |
| **`AX-Muse-Glimmer-1.5-30B-NVFP4`** | **NVFP4-SP** (`W4A8-FP8` WGMMA, `4.50 bpw`, `14.60 GiB`, 100% HBM3, INT8 KV) | 4K: **`10,067.4`** / 16K: **`8,938.4`** / 32K: **`8,074.0`** | `M=1` Struct: **`84.76`** | — | `C=16`: **`789.15`** agg / **`870.93`** pure | 4K/16K/32K PF **`5.41× / 4.91× / 4.55×`**, RAW **`3.85×`**, `C=16` **`3.20× / 2.93×`** |
| **`VX-Qwen4-35B-A3B-KO-FITQ-3.4bpw`** | **FITQ-128** `3.4 bpw` (100% HBM3 `10,240` experts `13.27 GB`, `f16` KV) + `DFlash2-B16` | 4K: **`21,598.8`** / 16K: **`19,169.8`** / 32K: **`18,093.4`** | EN Struct **`229.50`** / Code **`228.34`** / Prose **`229.53`** | `DFlash2-B16` EN `T=0.0`: Struct **`671.62`** (`E[τ]=9.07`), Code **`569.80`** (`7.94`); EN `T=0.7`: Code **`640.66`** (`9.77`); KO `T=0.0`: Struct **`630.33`** (`8.47`), Code **`601.29`** (`7.94`) | — | 4K/16K/32K PF **`+20.0% / +16.9% / +17.3%`**, `CUPTI dropped=0` |
| **`BX-NemoChonk-Nano-95B-Uncensored-MXFP4`** | **MXFP4** (`W4A8-FP8` WGMMA, 100% HBM3 `47.92 GiB` experts, `f16` KV) | 4K: **`9,933.2`** / 16K: **`9,812.0`** *(4/4 deterministic `next=23683`)* | `T=0.0` Struct: **`200.64`** *(min TTFT `61 ms`)* | — | — | 4K/16K PF **`5.03× / 5.00×`**, `CUPTI dropped=0` |

---

## 검증 게이트 및 문서

- **H100 `sm_90a` 게이트 (`GCC 13.3 + CUDA 12.9`, `-DVX_WERROR=ON`)**: `37/37` CTest (`47.02 s`), `vx dense kcheck` `0 failure(s)`, `vx gpu-kcheck --synthetic` Hopper `0 failure(s)`, `CUPTI dropped=0`, WGMMA `STL=0`.
- **전체 문서**: [docs/BENCHMARKS.ko.md](docs/BENCHMARKS.ko.md) · [docs/MODELS.ko.md](docs/MODELS.ko.md) · [docs/CLI_AND_ENV.md](docs/CLI_AND_ENV.md) · [docs/RELEASE_NOTES_v1.1.0.ko.md](docs/RELEASE_NOTES_v1.1.0.ko.md) · [docs/ARCH_FORK_GUIDE.ko.md](docs/ARCH_FORK_GUIDE.ko.md).

---

<!-- XCEED_HF_MODELS_START -->
## 사전 양자화 Hugging Face 모델 (`karwin7664`)

**HopperXceed**는 Hugging Face [**`karwin7664`**](https://huggingface.co/karwin7664)의 호환 체크포인트 **160**종(**160**종 라이브 + **0**종 업로드 중, 이 아키텍처 주력 타깃 **63**종, `src/arch/execution_tier.h` 기준)을 지원합니다. 업로드 중인 저장소는 게시 완료 전까지 404 방지를 위해 백틱으로 표기합니다.

| 모델 패밀리 | 체크포인트 | 실행 계층 | 주력 / 권장 및 호환 체크포인트 (`karwin7664`) |
| :--- | :--- | :--- | :--- |
| [**NemoChonk-Flash-422B**](docs/MODELS.ko.md#1-nemochonk-flash-422b) | **6** (`6` 라이브) | ⭐ 네이티브 특화 | **표준**: ⭐ **[AX-FITQ](https://huggingface.co/karwin7664/AX-NemoChonk-Flash-422B-Pruned-FITQ)** · [BX-MXFP4](https://huggingface.co/karwin7664/BX-NemoChonk-Flash-422B-Pruned-MXFP4) · [VX-VTQ mixed-160g](https://huggingface.co/karwin7664/VX-NemoChonk-Flash-422B-VTQ-mixed-160g)<br>**Uncensored**: ⭐ **[AX-FITQ](https://huggingface.co/karwin7664/AX-NemoChonk-Flash-422B-Uncensored-Pruned-FITQ)** · [BX-MXFP4](https://huggingface.co/karwin7664/BX-NemoChonk-Flash-422B-Uncensored-Pruned-MXFP4) · [VX-VTQ mixed-160g](https://huggingface.co/karwin7664/VX-NemoChonk-Flash-422B-Uncensored-VTQ-mixed-160g) |
| [**Hy4.1-flash (220B)**](docs/MODELS.ko.md#2-hy41-flash-220b) | **8** (`8` 라이브) | ⭐ 네이티브 특화 | **공유 / Engram**: [Shared](https://huggingface.co/karwin7664/VX-Hy4.1-flash-Abliterated-Shared) · [Shared](https://huggingface.co/karwin7664/VX-Hy4.1-flash-Shared)<br>**표준**: [VTQ 3.1bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-VTQ-3.1bpw) · [VTQ 4.2bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-VTQ-4.2bpw) · [VTQ 5.1bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-VTQ-5.1bpw)<br>**Uncensored**: [VTQ 3.1bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-Abliterated-VTQ-3.1bpw) · [VTQ 4.2bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-Abliterated-VTQ-4.2bpw) · [VTQ 5.1bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-Abliterated-VTQ-5.1bpw) |
| [**DeepSeek-V4.1-Flash-1214**](docs/MODELS.ko.md#3-deepseek-v41-flash-1214) | **8** (`8` 라이브) | ⭐ 네이티브 특화 | **공유 / Engram**: ⭐ **[Engram-FITQ 4.0bpw](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-Engram-FITQ-4.0bpw)** · [VX-Shared](https://huggingface.co/karwin7664/VX-DeepSeek-V4.1-Flash-1214-Shared)<br>**표준**: ⭐ **[FITQ 2.0bpw-tp4](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-FITQ-2.0bpw-tp4)** · ⭐ **[FITQ 2.5bpw-tp4](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-FITQ-2.5bpw-tp4)** · ⭐ **[FITQ 3.0bpw-tp4](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-FITQ-3.0bpw-tp4)** · ⭐ **[FITQ 3.25bpw-tp4](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-FITQ-3.25bpw-tp4)** · ⭐ **[FITQ 3.5bpw-tp4](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-FITQ-3.5bpw-tp4)**<br>**Uncensored**: [VX-VTQ-T3](https://huggingface.co/karwin7664/VX-DeepSeek-V4.1-Flash-1214-Uncensored-VTQ-T3) |
| [**NemoChonk-Nano-95B**](docs/MODELS.ko.md#4-nemochonk-nano-95b) | **18** (`18` 라이브) | ⭐ 네이티브 특화 | **표준**: ⭐ **[FITQ 2.0bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Preview-FITQ-2.0bpw)** · ⭐ **[FITQ 3.25bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Preview-FITQ-3.25bpw)** · ⭐ **[FITQ 4.0bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Preview-FITQ-4.0bpw)** · [VTQ 2.2bpw](https://huggingface.co/karwin7664/VX-NemoChonk-Nano-95B-VTQ-2.2bpw) · [VTQ 4.2bpw](https://huggingface.co/karwin7664/VX-NemoChonk-Nano-95B-VTQ-4.2bpw) · *(외 5종 (전체 카탈로그))*<br>**Uncensored**: ⭐ **[FITQ 2.0bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Uncensored-FITQ-2.0bpw)** · ⭐ **[FITQ 3.0bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Uncensored-FITQ-3.0bpw)** · ⭐ **[FITQ 4.0bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Uncensored-FITQ-4.0bpw)** · [BX-MXFP4](https://huggingface.co/karwin7664/BX-NemoChonk-Nano-95B-Uncensored-MXFP4) · [VTQ 2.2bpw](https://huggingface.co/karwin7664/VX-NemoChonk-Nano-95B-Uncensored-VTQ-2.2bpw) · *(외 3종 (전체 카탈로그))* |
| [**Qwen3.8-Flash-Next (125.7B / VX-P6)**](docs/MODELS.ko.md#5-qwen38-flash-next-1257b--vx-p6) | **29** (`29` 라이브) | ⭐ 네이티브 특화 | **표준**: ⭐ **[FITQ 3.25bpw-tp2](https://huggingface.co/karwin7664/Qwen3.8-Flash-Next-FITQ-3.25bpw-tp2)** · ⭐ **[NL3-CNY256](https://huggingface.co/karwin7664/VX-P6-NL3-CNY256)** · ⭐ **[NL3-XXS](https://huggingface.co/karwin7664/VX-P6-NL3-XXS)**<br>**Uncensored**: ⭐ **[FITQ 3.25bpw](https://huggingface.co/karwin7664/Qwen3.8-Flash-Next-Abliterated-BF16-FITQ-3.25bpw)** · ⭐ **[FITQ 80G-256k](https://huggingface.co/karwin7664/Qwen3.8-Flash-Next-Abliterated-BF16-FITQ-80G-256k-bf16kv)** · ⭐ **[FITQ 2.2bpw](https://huggingface.co/karwin7664/VX-P6-Uncensored-FITQ-2.2bpw)** · ⭐ **[FITQ 3.7bpw](https://huggingface.co/karwin7664/VX-P6-Uncensored-FITQ-3.7bpw)** · ⭐ **[FITQ 5.1bpw](https://huggingface.co/karwin7664/VX-P6-Uncensored-FITQ-5.1bpw)** · *(외 18종 (전체 카탈로그))*<br>**드래프터**: ⭐ **[DFlash2-gen3](https://huggingface.co/karwin7664/vx-p6-ko-dflash2-gen3)** · ⭐ **[DMTP-B8](https://huggingface.co/karwin7664/vx-p6-ko-dmtp)** · ⭐ **[DMTP-B16](https://huggingface.co/karwin7664/vx-p6-ko-dmtp-b16)** |
| [**Qwen4-35B-A3B**](docs/MODELS.ko.md#6-qwen4-35b-a3b) | **30** (`30` 라이브) | ⭐ 네이티브 특화 | **표준**: ⭐ **[FITQ2 4.5bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-FITQ2-4.5bpw)** · ⭐ **[FITQ2 5.0bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-FITQ2-5.0bpw)** · ⭐ **[FITQ-128 2.2bpw](https://huggingface.co/karwin7664/VX-Qwen4-35B-A3B-KO-FITQ-2.2bpw)** · ⭐ **[FITQ-128 3.7bpw](https://huggingface.co/karwin7664/VX-Qwen4-35B-A3B-KO-FITQ-3.7bpw)** · ⭐ **[FITQ-128 5.1bpw](https://huggingface.co/karwin7664/VX-Qwen4-35B-A3B-KO-FITQ-5.1bpw)** · *(외 12종 (전체 카탈로그))*<br>**Uncensored**: ⭐ **[FITQ 3.0bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ-3.0bpw)** · ⭐ **[FITQ 4.5bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ-4.5bpw)** · ⭐ **[FITQ2 2.75bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ2-2.75bpw)** · ⭐ **[FITQ2 3.75bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ2-3.75bpw)** · ⭐ **[FITQ2 4.5bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ2-4.5bpw)** · *(외 4종 (전체 카탈로그))*<br>**드래프터**: ⭐ **[DFlash2-B16](https://huggingface.co/karwin7664/Qwen4-35B-A3B-KO-DFlash2-B16)** · ⭐ **[DMTP-B16](https://huggingface.co/karwin7664/Qwen4-35B-A3B-KO-DMTP-B16)** · ⭐ **[DMTP-v3](https://huggingface.co/karwin7664/Qwen4-35B-A3B-KO-DMTP-v3)** · ⭐ **[DMTP-v4](https://huggingface.co/karwin7664/Qwen4-35B-A3B-KO-DMTP-v4)** |
| [**Gemma-4-26B-A4B (MoE)**](docs/MODELS.ko.md#7-gemma-4-26b-a4b-moe) | **5** (`5` 라이브) | ⭐ 네이티브 특화 | **표준**: ⭐ **[FITQ 3.25bpw](https://huggingface.co/karwin7664/gemma-4-26B-A4B-FITQ-3.25bpw)** · ⭐ **[FITQ 4.5bpw](https://huggingface.co/karwin7664/gemma-4-26B-A4B-it-FITQ-4.5bpw)**<br>**Uncensored**: ⭐ **[FITQ 3.25bpw](https://huggingface.co/karwin7664/gemma-4-26B-A4B-it-uncensored-FITQ-3.25bpw)** · ⭐ **[Heretic FITQ 4.5bpw](https://huggingface.co/karwin7664/gemma-4-26b-a4b-it-heretic-FITQ-4.5bpw)** · ⭐ **[FITQ 4.5bpw](https://huggingface.co/karwin7664/gemma-4-26B-A4B-it-uncensored-FITQ-4.5bpw)** |
| [**범용 Dense & VLM**](docs/MODELS.ko.md#8-universal-dense--vlm) | **56** (`56` 라이브) | ⭐ 네이티브 특화 | **표준**: [Muse-30B (FITQ2 16G-32k)](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-FITQ2-16G-32k) · [Gemma-4-31B (BX-NVFP4+VTQ)](https://huggingface.co/karwin7664/BX-Gemma-4-31B-it-NVFP4-VTQ) · [MeroMero-31B (v2 FITQ 4.5bpw-tp2)](https://huggingface.co/karwin7664/G4-MeroMero-v2-31B-FITQ-4.5bpw-tp2) · [Gemma-4-12B (BX-NVFP4)](https://huggingface.co/karwin7664/BX-Gemma-4-12B-it-NVFP4) · [Llama-3.3-70B (BX-NVFP4+VTQ)](https://huggingface.co/karwin7664/BX-Llama-3.3-70B-Instruct-NVFP4-VTQ) · [Qwen3-32B (BX-NVFP4+VTQ)](https://huggingface.co/karwin7664/BX-Qwen3-32B-NVFP4-VTQ)<br>**Uncensored**: [Muse-30B (FITQ2 16G-32k)](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ2-16G-32k) · [Gemma-4-31B (BX-NVFP4+VTQ)](https://huggingface.co/karwin7664/BX-Gemma-4-31B-it-Uncensored-NVFP4-VTQ) · [Gemma-4-12B (BX-NVFP4)](https://huggingface.co/karwin7664/BX-Gemma-4-12B-it-Uncensored-NVFP4) · [Llama-3.3-70B (BX-NVFP4+VTQ)](https://huggingface.co/karwin7664/BX-Llama-3.3-70B-Instruct-Uncensored-NVFP4-VTQ) · [Qwen3-32B (BX-NVFP4+VTQ)](https://huggingface.co/karwin7664/BX-Qwen3-32B-Uncensored-NVFP4-VTQ) |

- **전체 160종 4개국어 카탈로그 (로컬)**: **[docs/MODELS.ko.md](docs/MODELS.ko.md)** · **[English](docs/MODELS.md)** · **[简体中文](docs/MODELS.zh-CN.md)** · **[日本語](docs/MODELS.ja.md)**
- **업스트림 카탈로그 및 양자화 도구**: [**CUDAXceed `docs/MODELS.ko.md`**](https://github.com/wjsghk7664/CUDAXceed/blob/main/docs/MODELS.ko.md) · [**fitq (FITQ 2.0)**](https://github.com/Morrowmake/fitq) · [**VTQ**](https://github.com/wjsghk7664/VTQ) · [**fitq-Volta**](https://github.com/wjsghk7664/fitq-Volta) · [**fitq-engram-assembler**](https://github.com/wjsghk7664/fitq-engram-assembler) · `vx pull --list`
<!-- XCEED_HF_MODELS_END -->

---

## 라이선스

[MIT 라이선스](LICENSE)로 배포됩니다. 제3자 고지 사항은 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)를 참고하세요.
