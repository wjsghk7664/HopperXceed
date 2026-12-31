# HopperXceed

<!-- XCEED-HUB-BANNER-V1 -->
> 🚀 **統合ハブ `CUDAXceed v1.2.1` リリース：** 本アーキテクチャ特化フォークは 6 世代ネイティブ統合エンジン **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)**（`sm_70..sm_121a` + `sm_61`）からビルドされています。**[統合ハブを Star & Watch](https://github.com/wjsghk7664/CUDAXceed)** · [インタラクティブセットアップハブ](https://wjsghk7664.github.io/CUDAXceed/) · [XceedSimulator](https://karwin7664-xceed-simulator.static.hf.space) · [Discussions](https://github.com/wjsghk7664/CUDAXceed/discussions) · [スポンサー](https://github.com/sponsors/wjsghk7664)

<p align="center">
  <a href="README.md">English</a> &nbsp;|&nbsp; <a href="README.ko.md">한국어</a> &nbsp;|&nbsp; <a href="README.zh-CN.md">简体中文</a> &nbsp;|&nbsp; <strong>日本語</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-v1.1.1-10B981.svg" alt="Version: v1.1.1" />
  <img src="https://img.shields.io/badge/Arch-Hopper%20(sm__90a)-76B900.svg" alt="Hopper sm_90a" />
  <img src="https://img.shields.io/badge/Scope-MoE%20%2B%20Dense-0D9488.svg" alt="Scope" />
  <img src="https://img.shields.io/badge/Upstream-CUDAXceed%20v1.1.1-2563EB.svg" alt="Upstream CUDAXceed v1.1.1" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-F59E0B.svg" alt="License: MIT" /></a>
</p>

アップストリーム **[CUDAXceed v1.1.1](https://github.com/wjsghk7664/CUDAXceed)** から決定論的にエクスポートされた Hopper 専用派生リポジトリです（`CX_ARCH_PACKS=hopper;ampere;portable`、`CX_MODEL_SCOPE=all`）。

---

## 主なアーキテクチャ特長

- **ネイティブ Hopper `sm_90a` WGMMA + TMA 2D + 228 KiB FA3/MLA + ネイティブ `MXFP8`**：3-warpgroup ピンポン `wgmma.mma_async`（`m64nNk16` FP16 および `m64nNk32` FP8 E4M3）、ハードウェア 2D TMA（`cp.async.bulk.tensor.2d`）、ネイティブ **`MXFP8` WGMMA**（H100 **`667.0 TFLOPS`** / `2× H200` **`695.9–700.8 TFLOPS`**、`0 B` スピル）、融合 `W4A8-FP8`（`NVFP4`/`MXFP4` → FP8 E4M3 WGMMA）、`PDL`（Programmatic Dependent Launch）、50 MiB L2 常駐（`CUPTI dropped=0`、`STL=0`）。
- **ネイティブ `FITQ 2.0`、`XQ v4.0` / `XQ-KV v2` および `DeepSeek-V4.1` 真のマルチスロット連続バッチ処理**：`FITQ 2.0`（`Container v2`、15コード・トレリス、Plain8、Block-128 A8、8-way AVX2 CPU オフロード）、`XQ v4.0` および `XQ-KV v2`（`VXQ v2.1`、`ATXQ v2`、`TXQ v1`）、`DeepSeek-V4.1` 真 `M = B` 連続バッチ処理（スロット別常駐 CSA2 KV 最大 `16` スロット、Hopper `sm_90a` `0 B` スピルスパースアテンション、`lamport2=0ULP`）に加え、`NVFP4`/`MXFP4`/`MXFP8`、`FITQ 1.0`/`FITQ-128`、`VTQ 1.0`、GGUF/SafeTensors をサポートします。
- **実機 `1× H100` Cycle 11b および `2× H200` 100% フル VRAM Cycle 2 Roofline 実測**：
  - `1× H100 80GB SXM5`：`Muse-30B FITQ 2.0` 4K **`11,951.1 tok/s`**（`7.01×`）/ `C=16` **`908.65 / 1,036.84`**、`Muse-30B NVFP4-SP` 4K **`12,235.0`**（`6.58×`）/ `M=1` **`127.74`** / `C=16` **`1,106.24 / 1,248.65`**、`Qwen4-35B` 4K **`23,262.9`** / ロスレス `DFlash2-B16` **`826.59`**（`E[τ]=9.07`）、`NemoChonk-Nano-95B` 16K **`13,254.0`**（`6.75×`）/ `MTP` **`373.41`** / `C=16` **`1,252.93`**。
  - `2× H200 141GB HBM3e NV18`（100% フル VRAM）：`NemoChonk-422B MXFP4` 16K **`6,235.8`** / `M=1` **`115.33`** / `MTP` **`166.72`**（KO Code **`229.33`**）/ フラグ不要 `C=16` RAW **`578.54`** steady / **`642.69`** overlap-dec（C1 自動 DP 比 `3.81×`）；`DeepSeek-V4.1-Flash VTQ-T3` 4K/16K/32K **`6,241.0 / 7,920.9 / 8,227.0`**（厳密 `next=223/685/4693`）/ `lamport2=0ULP` RAW **`130.00`** / ロスレス `DSpark` EN **`320.41`** & KO **`322.38`**（`E[τ]=6.35`）。

---

## リポジトリプロファイル

| 項目 | 値 |
| :--- | :--- |
| **リリースバージョン** | **`v1.1.1`**（`CUDAXceed v1.1.1` main 同期：Cycle 11b、`2× H200` Cycle 2、`ds41` `M=B` バッチ、`XQ v4.0`/`XQ-KV v2`、PR `#21`/`#24`/`#25`/`#26` 含む） |
| **対象アーキテクチャ** | **Hopper (`sm_90a`)** — H100 SXM5 80GB、H100 PCIe 80GB、H100 NVL 94GB、H200 SXM 141GB、GH200 Grace Hopper |
| **モデル範囲** | **フル MoE/Hybrid + 汎用 Dense/VLM**（`Hy4.1-flash`、`Qwen4`、`Mistral 5`、`Gemma 4`、`DeepSeek-V4.1`、`NemoChonk`、`Muse-Glimmer`、`Llama 3.3`、`Qwen 3`） |
| **CMake 軸** | `CX_ARCH_PACKS=hopper;ampere;portable` · `CX_MODEL_SCOPE=all` · `CX_CUDA_ARCH=90a-real` |
| **出力バイナリ** | `vx` マルチコールバイナリ + シンボリックリンク（`vx-serve`、`vx-prefill`、`vx-spec`、`vx-tier`） |
| **CUDA ツールキット** | CUDA 12.8 / 12.9 / 13.x（`sm_90a` WGMMA/TMA および `--compress-mode=size` のため 12.9+ 推奨） |
| **姉妹フォーク** | **[HopperXceed-Dense](https://github.com/wjsghk7664/HopperXceed-Dense)** |
| **量子化コーデック** | **`FITQ 2.0`**、**`XQ v4.0` / `XQ-KV v2`**（`VXQ v2.1`/`ATXQ v2`/`TXQ v1`）、**`MXFP8`** WGMMA、`W4A8-FP8`（`NVFP4`/`MXFP4`）、`FP8 E4M3`、`FITQ 1.0`/`FITQ-128`、`VTQ 1.0`、GGUF |

---

## クイックスタート

### 1. ビルドとテスト

```bash
# CUDA ビルド（fork/profile.cmake により sm_90a プロファイルを自動有効化、-Werror）
cmake -S . -B build-cuda -G Ninja -DCMAKE_BUILD_TYPE=Release -DVX_WERROR=ON
cmake --build build-cuda -j

# ホスト単体テスト（GPU 不要）
cmake -S . -B build-host -G Ninja -DCMAKE_BUILD_TYPE=Release -DVX_CUDA=OFF -DVX_WERROR=ON
cmake --build build-host -j && ctest --test-dir build-host --output-on-failure
```

### 2. 実行とサービング

```bash
# アーキテクチャ × モデル行列および GPU カーネル自己検証（0 failures 期待）
./build-cuda/vx arch-matrix --live
./build-cuda/vx gpu-kcheck --synthetic
./build-cuda/vx dense kcheck

# GPU 検出および VRAM/オフロード計画の確認
./build-cuda/vx probe
./build-cuda/vx plan /path/to/model-00001.gguf --notice

# OpenAI / Anthropic / Responses / Ollama HTTP サーバー（ロスレス既定 + DFlash2）
VX_DFLASH2_MODEL=./models/drafter_dflash2 \
  ./build-cuda/vx serve /path/to/model-00001.gguf --stages auto --lang-guard auto --host 127.0.0.1 --port 8080

# TTFT 分離純粋プリフィルベンチマーク
./build-cuda/vx-prefill prefill /path/to/model-00001.gguf \
  --prompts benchmarks/prompts/qwen4_35b/sparkdash/structured_c1.json \
  --kv f16 --context 32768 --bench 4
```

---

## 実機ハードウェア検証ベンチマーク（`v1.1.0` Cycle 5 最終）

以下の数値は実機 **1× NVIDIA H100 80GB HBM3 SXM5**（`sm_90a`、132 SMs、実測 HBM3 `2,905–2,972 GB/s`、`CUPTI dropped=0`、`STL=0`）上で TensorFold `sparkDash`（EN）+ `sparkDash-KO`（KO）、TTFT 分離 `vx-prefill`、厳格ロスレス検証（`--no-relax`）にて直接実測した結果です。

| モデル | 量子化・配置 | 純粋プリフィル (`tok/s`) | ロスレス RAW デコード (`T=0.0`, `tok/s`) | ロスレス投機デコード (`T=0.0` / `T=0.7`, `tok/s` & `E[τ]`) | マルチユーザーサービング (`T=0.0`, `tok/s`) | C0 → Cycle 5 最終 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`Muse-Glimmer-1.5-30B-FITQ2-16G-32k`** | **FITQ 2.0** (`3.61 bpw`, `11.69 GiB`, 100% HBM3, INT8 KV) | 4K: **`9,883.1`** / 16K: **`8,960.1`** / 32K: **`8,095.9`** | `M=1` Struct: **`125.71`** | — | `C=16`: **`677.23`** agg / **`764.40`** pure | 4K/16K/32K PF **`5.80× / 5.35× / 4.94×`**, `C=16` **`4.91×`**, `STL=0` |
| **`AX-Muse-Glimmer-1.5-30B-NVFP4`** | **NVFP4-SP** (`W4A8-FP8` WGMMA, `4.50 bpw`, `14.60 GiB`, 100% HBM3, INT8 KV) | 4K: **`10,067.4`** / 16K: **`8,938.4`** / 32K: **`8,074.0`** | `M=1` Struct: **`84.76`** | — | `C=16`: **`789.15`** agg / **`870.93`** pure | 4K/16K/32K PF **`5.41× / 4.91× / 4.55×`**, RAW **`3.85×`**, `C=16` **`3.20× / 2.93×`** |
| **`VX-Qwen4-35B-A3B-KO-FITQ-3.4bpw`** | **FITQ-128** `3.4 bpw` (100% HBM3 `10,240` experts `13.27 GB`, `f16` KV) + `DFlash2-B16` | 4K: **`21,598.8`** / 16K: **`19,169.8`** / 32K: **`18,093.4`** | EN Struct **`229.50`** / Code **`228.34`** / Prose **`229.53`** | `DFlash2-B16` EN `T=0.0`: Struct **`671.62`** (`E[τ]=9.07`), Code **`569.80`** (`7.94`); EN `T=0.7`: Code **`640.66`** (`9.77`); KO `T=0.0`: Struct **`630.33`** (`8.47`), Code **`601.29`** (`7.94`) | — | 4K/16K/32K PF **`+20.0% / +16.9% / +17.3%`**, `CUPTI dropped=0` |
| **`BX-NemoChonk-Nano-95B-Uncensored-MXFP4`** | **MXFP4** (`W4A8-FP8` WGMMA, 100% HBM3 `47.92 GiB` experts, `f16` KV) | 4K: **`9,933.2`** / 16K: **`9,812.0`** *(4/4 deterministic `next=23683`)* | `T=0.0` Struct: **`200.64`** *(min TTFT `61 ms`)* | — | — | 4K/16K PF **`5.03× / 5.00×`**, `CUPTI dropped=0` |

---

## 検証ゲートとドキュメント

- **H100 `sm_90a` ゲート（`GCC 13.3 + CUDA 12.9`、`-DVX_WERROR=ON`）**：`37/37` CTest（`47.02 s`）、`vx dense kcheck` `0 failure(s)`、`vx gpu-kcheck --synthetic` Hopper `0 failure(s)`、`CUPTI dropped=0`、WGMMA `STL=0`。
- **詳細ドキュメント**：[docs/BENCHMARKS.ja.md](docs/BENCHMARKS.ja.md) · [docs/MODELS.ja.md](docs/MODELS.ja.md) · [docs/CLI_AND_ENV.md](docs/CLI_AND_ENV.md) · [docs/RELEASE_NOTES_v1.1.0.ja.md](docs/RELEASE_NOTES_v1.1.0.ja.md) · [docs/ARCH_FORK_GUIDE.ja.md](docs/ARCH_FORK_GUIDE.ja.md)。

---

<!-- XCEED_HF_MODELS_START -->
## 事前量子化 Hugging Face モデル（`karwin7664`）

**HopperXceed** は Hugging Face [**`karwin7664`**](https://huggingface.co/karwin7664) の対応チェックポイント **160** 件（公開済み **160** 件 + アップロード中 **0** 件、本アーキテクチャ主要ターゲット **63** 件、`src/arch/execution_tier.h` 準拠）をサポートしています。アップロード中のリポジトリは公開完了までバッククォート表記とし 404 リンクを防いでいます。

| モデルファミリー | チェックポイント数 | 実行ティア | 主要 / 推奨・対応チェックポイント（`karwin7664`） |
| :--- | :--- | :--- | :--- |
| [**NemoChonk-Flash-422B**](docs/MODELS.ja.md#1-nemochonk-flash-422b) | **6** (`6` 公開済み) | ⭐ ネイティブ特化 | **標準**: ⭐ **[AX-FITQ](https://huggingface.co/karwin7664/AX-NemoChonk-Flash-422B-Pruned-FITQ)** · [BX-MXFP4](https://huggingface.co/karwin7664/BX-NemoChonk-Flash-422B-Pruned-MXFP4) · [VX-VTQ mixed-160g](https://huggingface.co/karwin7664/VX-NemoChonk-Flash-422B-VTQ-mixed-160g)<br>**Uncensored**: ⭐ **[AX-FITQ](https://huggingface.co/karwin7664/AX-NemoChonk-Flash-422B-Uncensored-Pruned-FITQ)** · [BX-MXFP4](https://huggingface.co/karwin7664/BX-NemoChonk-Flash-422B-Uncensored-Pruned-MXFP4) · [VX-VTQ mixed-160g](https://huggingface.co/karwin7664/VX-NemoChonk-Flash-422B-Uncensored-VTQ-mixed-160g) |
| [**Hy4.1-flash (220B)**](docs/MODELS.ja.md#2-hy41-flash-220b) | **8** (`8` 公開済み) | ⭐ ネイティブ特化 | **共有 / Engram**: [Shared](https://huggingface.co/karwin7664/VX-Hy4.1-flash-Abliterated-Shared) · [Shared](https://huggingface.co/karwin7664/VX-Hy4.1-flash-Shared)<br>**標準**: [VTQ 3.1bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-VTQ-3.1bpw) · [VTQ 4.2bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-VTQ-4.2bpw) · [VTQ 5.1bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-VTQ-5.1bpw)<br>**Uncensored**: [VTQ 3.1bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-Abliterated-VTQ-3.1bpw) · [VTQ 4.2bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-Abliterated-VTQ-4.2bpw) · [VTQ 5.1bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-Abliterated-VTQ-5.1bpw) |
| [**DeepSeek-V4.1-Flash-1214**](docs/MODELS.ja.md#3-deepseek-v41-flash-1214) | **8** (`8` 公開済み) | ⭐ ネイティブ特化 | **共有 / Engram**: ⭐ **[Engram-FITQ 4.0bpw](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-Engram-FITQ-4.0bpw)** · [VX-Shared](https://huggingface.co/karwin7664/VX-DeepSeek-V4.1-Flash-1214-Shared)<br>**標準**: ⭐ **[FITQ 2.0bpw-tp4](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-FITQ-2.0bpw-tp4)** · ⭐ **[FITQ 2.5bpw-tp4](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-FITQ-2.5bpw-tp4)** · ⭐ **[FITQ 3.0bpw-tp4](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-FITQ-3.0bpw-tp4)** · ⭐ **[FITQ 3.25bpw-tp4](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-FITQ-3.25bpw-tp4)** · ⭐ **[FITQ 3.5bpw-tp4](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-FITQ-3.5bpw-tp4)**<br>**Uncensored**: [VX-VTQ-T3](https://huggingface.co/karwin7664/VX-DeepSeek-V4.1-Flash-1214-Uncensored-VTQ-T3) |
| [**NemoChonk-Nano-95B**](docs/MODELS.ja.md#4-nemochonk-nano-95b) | **18** (`18` 公開済み) | ⭐ ネイティブ特化 | **標準**: ⭐ **[FITQ 2.0bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Preview-FITQ-2.0bpw)** · ⭐ **[FITQ 3.25bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Preview-FITQ-3.25bpw)** · ⭐ **[FITQ 4.0bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Preview-FITQ-4.0bpw)** · [VTQ 2.2bpw](https://huggingface.co/karwin7664/VX-NemoChonk-Nano-95B-VTQ-2.2bpw) · [VTQ 4.2bpw](https://huggingface.co/karwin7664/VX-NemoChonk-Nano-95B-VTQ-4.2bpw) · *(ほか 5 件（完全カタログ参照）)*<br>**Uncensored**: ⭐ **[FITQ 2.0bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Uncensored-FITQ-2.0bpw)** · ⭐ **[FITQ 3.0bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Uncensored-FITQ-3.0bpw)** · ⭐ **[FITQ 4.0bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Uncensored-FITQ-4.0bpw)** · [BX-MXFP4](https://huggingface.co/karwin7664/BX-NemoChonk-Nano-95B-Uncensored-MXFP4) · [VTQ 2.2bpw](https://huggingface.co/karwin7664/VX-NemoChonk-Nano-95B-Uncensored-VTQ-2.2bpw) · *(ほか 3 件（完全カタログ参照）)* |
| [**Qwen3.8-Flash-Next (125.7B / VX-P6)**](docs/MODELS.ja.md#5-qwen38-flash-next-1257b--vx-p6) | **29** (`29` 公開済み) | ⭐ ネイティブ特化 | **標準**: ⭐ **[FITQ 3.25bpw-tp2](https://huggingface.co/karwin7664/Qwen3.8-Flash-Next-FITQ-3.25bpw-tp2)** · ⭐ **[NL3-CNY256](https://huggingface.co/karwin7664/VX-P6-NL3-CNY256)** · ⭐ **[NL3-XXS](https://huggingface.co/karwin7664/VX-P6-NL3-XXS)**<br>**Uncensored**: ⭐ **[FITQ 3.25bpw](https://huggingface.co/karwin7664/Qwen3.8-Flash-Next-Abliterated-BF16-FITQ-3.25bpw)** · ⭐ **[FITQ 80G-256k](https://huggingface.co/karwin7664/Qwen3.8-Flash-Next-Abliterated-BF16-FITQ-80G-256k-bf16kv)** · ⭐ **[FITQ 2.2bpw](https://huggingface.co/karwin7664/VX-P6-Uncensored-FITQ-2.2bpw)** · ⭐ **[FITQ 3.7bpw](https://huggingface.co/karwin7664/VX-P6-Uncensored-FITQ-3.7bpw)** · ⭐ **[FITQ 5.1bpw](https://huggingface.co/karwin7664/VX-P6-Uncensored-FITQ-5.1bpw)** · *(ほか 18 件（完全カタログ参照）)*<br>**ドラフター**: ⭐ **[DFlash2-gen3](https://huggingface.co/karwin7664/vx-p6-ko-dflash2-gen3)** · ⭐ **[DMTP-B8](https://huggingface.co/karwin7664/vx-p6-ko-dmtp)** · ⭐ **[DMTP-B16](https://huggingface.co/karwin7664/vx-p6-ko-dmtp-b16)** |
| [**Qwen4-35B-A3B**](docs/MODELS.ja.md#6-qwen4-35b-a3b) | **30** (`30` 公開済み) | ⭐ ネイティブ特化 | **標準**: ⭐ **[FITQ2 4.5bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-FITQ2-4.5bpw)** · ⭐ **[FITQ2 5.0bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-FITQ2-5.0bpw)** · ⭐ **[FITQ-128 2.2bpw](https://huggingface.co/karwin7664/VX-Qwen4-35B-A3B-KO-FITQ-2.2bpw)** · ⭐ **[FITQ-128 3.7bpw](https://huggingface.co/karwin7664/VX-Qwen4-35B-A3B-KO-FITQ-3.7bpw)** · ⭐ **[FITQ-128 5.1bpw](https://huggingface.co/karwin7664/VX-Qwen4-35B-A3B-KO-FITQ-5.1bpw)** · *(ほか 12 件（完全カタログ参照）)*<br>**Uncensored**: ⭐ **[FITQ 3.0bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ-3.0bpw)** · ⭐ **[FITQ 4.5bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ-4.5bpw)** · ⭐ **[FITQ2 2.75bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ2-2.75bpw)** · ⭐ **[FITQ2 3.75bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ2-3.75bpw)** · ⭐ **[FITQ2 4.5bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ2-4.5bpw)** · *(ほか 4 件（完全カタログ参照）)*<br>**ドラフター**: ⭐ **[DFlash2-B16](https://huggingface.co/karwin7664/Qwen4-35B-A3B-KO-DFlash2-B16)** · ⭐ **[DMTP-B16](https://huggingface.co/karwin7664/Qwen4-35B-A3B-KO-DMTP-B16)** · ⭐ **[DMTP-v3](https://huggingface.co/karwin7664/Qwen4-35B-A3B-KO-DMTP-v3)** · ⭐ **[DMTP-v4](https://huggingface.co/karwin7664/Qwen4-35B-A3B-KO-DMTP-v4)** |
| [**Gemma-4-26B-A4B (MoE)**](docs/MODELS.ja.md#7-gemma-4-26b-a4b-moe) | **5** (`5` 公開済み) | ⭐ ネイティブ特化 | **標準**: ⭐ **[FITQ 3.25bpw](https://huggingface.co/karwin7664/gemma-4-26B-A4B-FITQ-3.25bpw)** · ⭐ **[FITQ 4.5bpw](https://huggingface.co/karwin7664/gemma-4-26B-A4B-it-FITQ-4.5bpw)**<br>**Uncensored**: ⭐ **[FITQ 3.25bpw](https://huggingface.co/karwin7664/gemma-4-26B-A4B-it-uncensored-FITQ-3.25bpw)** · ⭐ **[Heretic FITQ 4.5bpw](https://huggingface.co/karwin7664/gemma-4-26b-a4b-it-heretic-FITQ-4.5bpw)** · ⭐ **[FITQ 4.5bpw](https://huggingface.co/karwin7664/gemma-4-26B-A4B-it-uncensored-FITQ-4.5bpw)** |
| [**汎用 Dense & VLM**](docs/MODELS.ja.md#8-universal-dense--vlm) | **56** (`56` 公開済み) | ⭐ ネイティブ特化 | **標準**: [Muse-30B (FITQ2 16G-32k)](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-FITQ2-16G-32k) · [Gemma-4-31B (BX-NVFP4+VTQ)](https://huggingface.co/karwin7664/BX-Gemma-4-31B-it-NVFP4-VTQ) · [MeroMero-31B (v2 FITQ 4.5bpw-tp2)](https://huggingface.co/karwin7664/G4-MeroMero-v2-31B-FITQ-4.5bpw-tp2) · [Gemma-4-12B (BX-NVFP4)](https://huggingface.co/karwin7664/BX-Gemma-4-12B-it-NVFP4) · [Llama-3.3-70B (BX-NVFP4+VTQ)](https://huggingface.co/karwin7664/BX-Llama-3.3-70B-Instruct-NVFP4-VTQ) · [Qwen3-32B (BX-NVFP4+VTQ)](https://huggingface.co/karwin7664/BX-Qwen3-32B-NVFP4-VTQ)<br>**Uncensored**: [Muse-30B (FITQ2 16G-32k)](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ2-16G-32k) · [Gemma-4-31B (BX-NVFP4+VTQ)](https://huggingface.co/karwin7664/BX-Gemma-4-31B-it-Uncensored-NVFP4-VTQ) · [Gemma-4-12B (BX-NVFP4)](https://huggingface.co/karwin7664/BX-Gemma-4-12B-it-Uncensored-NVFP4) · [Llama-3.3-70B (BX-NVFP4+VTQ)](https://huggingface.co/karwin7664/BX-Llama-3.3-70B-Instruct-Uncensored-NVFP4-VTQ) · [Qwen3-32B (BX-NVFP4+VTQ)](https://huggingface.co/karwin7664/BX-Qwen3-32B-Uncensored-NVFP4-VTQ) |

- **全 160 チェックポイント 4 言語カタログ（ローカル）**：**[docs/MODELS.ja.md](docs/MODELS.ja.md)** · **[English](docs/MODELS.md)** · **[한국어](docs/MODELS.ko.md)** · **[简体中文](docs/MODELS.zh-CN.md)**
- **アップストリームカタログ・量子化ツール**：[**CUDAXceed `docs/MODELS.ja.md`**](https://github.com/wjsghk7664/CUDAXceed/blob/main/docs/MODELS.ja.md) · [**fitq (FITQ 2.0)**](https://github.com/Morrowmake/fitq) · [**VTQ**](https://github.com/wjsghk7664/VTQ) · [**fitq-Volta**](https://github.com/wjsghk7664/fitq-Volta) · [**fitq-engram-assembler**](https://github.com/wjsghk7664/fitq-engram-assembler) · `vx pull --list`
<!-- XCEED_HF_MODELS_END -->

---

## ライセンス

[MIT ライセンス](LICENSE) の下で公開されています。サードパーティ表記については [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) を参照してください。
