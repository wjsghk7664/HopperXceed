# HopperXceed

<!-- XCEED-HUB-BANNER-V1 -->
> 🚀 **통합 허브 `v1.1.0` 정식 출시:** **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)** (6대 NVIDIA 아키텍처 `sm_70..sm_121a` + `sm_61`, MoE + Dense + 이종 멀티-GPU, 네이티브 `FITQ 2.0` · `XQ v2.2`)에서 자동 생성된 전용 파생 저장소입니다. **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)** · [인터랙티브 설정 허브](https://wjsghk7664.github.io/CUDAXceed/) · [XceedSimulator](https://karwin7664-xceed-simulator.static.hf.space) · [토론](https://github.com/wjsghk7664/CUDAXceed/discussions)

<p align="center">
  <a href="README.md">English</a> &nbsp;|&nbsp; <strong>한국어</strong> &nbsp;|&nbsp; <a href="README.zh-CN.md">简体中文</a> &nbsp;|&nbsp; <a href="README.ja.md">日本語</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-v1.1.0-10B981.svg" alt="Version: v1.1.0" />
  <img src="https://img.shields.io/badge/Arch-Hopper%20(sm__90a)-76B900.svg" alt="Hopper sm_90a" />
  <img src="https://img.shields.io/badge/Scope-MoE%20%2B%20Dense-0D9488.svg" alt="Scope" />
  <img src="https://img.shields.io/badge/Upstream-CUDAXceed%20v1.1.0-2563EB.svg" alt="Upstream CUDAXceed v1.1.0" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-F59E0B.svg" alt="License: MIT" /></a>
</p>

업스트림 **[CUDAXceed v1.1.0](https://github.com/wjsghk7664/CUDAXceed)**에서 결정론적으로 내보낸 Hopper 전용 파생 저장소입니다 (`CX_ARCH_PACKS=hopper;ampere;portable`, `CX_MODEL_SCOPE=all`).

---

## 핵심 아키텍처 하이라이트

- **네이티브 Hopper `sm_90a` WGMMA + TMA 2D + 228 KiB FA3/MLA**: 3-워프그룹 핑퐁 `wgmma.mma_async` (`m64nNk16` FP16 및 `m64nNk32` FP8 E4M3), 하드웨어 2D TMA (`cp.async.bulk.tensor.2d`), 퓨즈드 `W4A8-FP8` (`NVFP4`/`MXFP4` → FP8 E4M3 WGMMA), `PDL`(Programmatic Dependent Launch), 50 MiB L2 지속성(`CUPTI dropped=0`, `STL=0`).
- **네이티브 `FITQ 2.0` 및 `XQ v2.2` 지원**: `FITQ 2.0`(`Container v2`, 15-code trellis + Plain8 + Block-128 A8 + 8-way AVX2 CPU 오프로드) 및 `XQ v2.2`(`VXQ v2.1`, `ATXQ v2`, `TXQ v1`, `hxq_wgmma_sm90.cuh`)를 기본 내장하며 `NVFP4`/`MXFP4`/`MXFP8`, `FITQ 1.0`/`FITQ-128`, `VTQ 1.0`, GGUF/SafeTensors를 지원합니다.
- **실물 H100 80GB SXM5 Cycle 5 Roofline 실측**: `Qwen4-35B-A3B` 4K 프리필 **`21,598.8 tok/s`** · 무손실 `DFlash2-B16` **`671.62 tok/s`**(`E[τ]=9.07`), `NemoChonk-Nano-95B` (`MXFP4`) 4K 프리필 **`9,933.2 tok/s`**(`5.03×`) · RAW **`200.64 tok/s`**, `Muse-30B` (`FITQ 2.0`) 4K 프리필 **`9,883.1 tok/s`**(`5.80×`) · RAW **`125.71 tok/s`** · `C=16` **`677.23 / 764.40 tok/s`**.

---

## 저장소 프로필

| 항목 | 값 |
| :--- | :--- |
| **릴리즈 버전** | **`v1.1.0`** (`CUDAXceed` main `XQ v2.2` + PR #18/#19 포함 동기화) |
| **대상 아키텍처** | **Hopper (`sm_90a`)** — H100 SXM5 80GB, H100 PCIe 80GB, H100 NVL 94GB, H200 SXM 141GB, GH200 Grace Hopper |
| **모델 범위** | **전체 MoE/Hybrid + 범용 Dense/VLM** (`Hy4.1-flash`, `Qwen4`, `Mistral 5`, `Gemma 4`, `DeepSeek-V4.1`, `NemoChonk`, `Muse-Glimmer`, `Llama 3.3`, `Qwen 3`) |
| **CMake 축** | `CX_ARCH_PACKS=hopper;ampere;portable` · `CX_MODEL_SCOPE=all` · `CX_CUDA_ARCH=90a-real` |
| **생성 바이너리** | `vx` 멀티콜 바이너리 + 심볼릭 링크 (`vx-serve`, `vx-prefill`, `vx-spec`, `vx-tier`) |
| **CUDA 툴킷** | CUDA 12.8 / 12.9+ (`sm_90a` WGMMA/TMA 및 `--compress-mode=size` 기준 12.9+ 권장) |
| **자매 포크** | **[HopperXceed-Dense](https://github.com/wjsghk7664/HopperXceed-Dense)** |
| **양자화 코덱** | **`FITQ 2.0`**, **`XQ v2.2`** (`VXQ v2.1`/`ATXQ v2`/`TXQ v1`), `W4A8-FP8` (`NVFP4`/`MXFP4`), `FP8 E4M3`, `FITQ 1.0`/`FITQ-128`, `VTQ 1.0`, GGUF |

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
- **라이선스**: [MIT](LICENSE) · [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
