# ninfer-linux

Prebuilt **Linux x64** [NInfer-all](https://github.com/iamwavecut/ninfer-all) CLI (`sm_86` focus) for people who do not want to compile CUDA kernels.

This build is upstream `ninfer-all` [`23286686`](https://github.com/iamwavecut/ninfer-all/commit/2328668663467eb472004ee222cdf4e29866863e) (`master`, release `2026-12-19.4`) plus three patches, applied in order with `git am`. Upstream now reads **v4 artifacts** (v3 loading preserved), so current v4 packages (e.g. `WaveCut/Qwen4-35B-A3B-Uncensored-DealignAI-Q4_K_M-NInfer-all`) load alongside v3:

| Patch | What it adds |
|---|---|
| [`0001-t5-prism-compat.patch`](patches/0001-t5-prism-compat.patch) | `t5_g128_fp16` / `ternary_row_k128_v1` + `prism_hadamard` parsing; lossless load-time transcode of `t5_g128_fp16` to `t2_g128_fp16` (`jgamboa` Ternary Bonsai 2 / 2.5 27B artifacts) |
| [`0002-qwen35-9b-geometry.patch`](patches/0002-qwen35-9b-geometry.patch) | Qwen3.5 9B: `Bf16Gdn9Geometry` (`[32, 4096]` GDN gating) and `CausalD256H16Kv4` attention; non-BF16 `gdn_control_source` conversion in `tools/convert/gguf_blocks.py` |
| [`0003-video-fps.patch`](patches/0003-video-fps.patch) | `--video-fps N` (`0 < N <= 8`) on `ninfer` and `ninfer-serve`: video sampling rate for Qwen3.x **and Qwen4** media instead of the fixed 2 fps |

`ninfer --version` prints `ninfer 2026-12-19.4+2026-12-19.4-5-ga04895f9 (nvcc 13.5.79, 86)`.

## Highlights in this release

- **Qwen4-35B-A3B** (upstream): vision (images **and** video), MTP block, DFlash2 drafter, external n-gram table (`--ngram-table`), host / disk expert residency. Abliterated and uncensored community artifacts load as-is, e.g. `SPK1337/Qwen4-35B-A3B-Uncensored-Unsloth-NInfer-v3`.
- **Upstream since the last release (818 commits):** v4 artifact packages with v3 loading preserved (binary section framing, integrity checks, expert/table profiles), Mistral5/Flint/Edge0 families, KV host tier and persistent prefix cache (`--prefix-cache-file`), up to 64 concurrent requests, request parking, model suspend / resume for Qwen3.5-family models, `--adaptive-mtp`, context lookup drafting, faster decode.
- **`--video-fps` is applied again** (patch 0003), now also for Qwen4.
- **Verified on an RTX 3090 host:** `sm_86` multicall built and installed; `tools/artifact/inspect.py` parses the v4 DealignAI artifact (`version: 4`, `qwen4-35b-a3b-uncensored-dealignai`, 1,278 objects); `ninfer --help` and `--video-fps` bounds parsing check out (`99` rejected, `2.5` accepted). No generation was run for this release build (GPU busy with a running serve), and `ninfer_artifact_materialization_test` OOMs while that serve holds 22 GiB.
- **Build note:** upstream `mistral5` `*_real_test` targets do not compile at `23286686` (`tests/models/mistral5/real_load.h` calls `load()` with the wrong arity), so build the app target (`ninfer-multicall`) rather than `all`.
- **Single `sm_86` engine for all `ninfer-all` models:** Qwen3.5 / 3.6 / 3.8 (dense, MoE, Flash-Next), Qwen4, Gemma 4, Inkling 2, DeepSeek-V4.1-Flash, Flint, Edge0, Ternary Bonsai 2 / 2.5.
- **True video & image vision (self-contained):** FFmpeg `9.0.2` (LGPL-2.1+) and `dav1d 1.5.4` (BSD-2-Clause) are compiled and statically linked into `ninfer-multicall`; no external FFmpeg shared libraries are required.

## Hardware

The installer reads `nvidia-smi` and downloads the archive that matches the GPU.

| GPU | Compute | Archive | Status |
|---|---|---|---|
| RTX 30 series (3090, 3080, …) | 8.6 | `ninfer-linux-x64-sm86.tar.gz` | published |
| RTX 40 series (4090, 4080, …) | 8.9 | same sm_86 cubins | published (upstream runs sm_86 on Ada) |
| RTX 50 series, RTX PRO 6000 | 12.0 | sm_120a | **not this repo** — use [ninfer-all](https://github.com/iamwavecut/ninfer-all) / `ghcr.io/iamwavecut/ninfer-all` |

One NVIDIA GPU, Linux x64. Driver of the CUDA **13** branch (580 or newer).

## Install

```bash
curl -fsSL https://github.com/cicalooo/ninfer-linux/releases/latest/download/install.sh | bash
```

Default prefix is `/opt/ninfer`. Override it:

```bash
curl -fsSL https://github.com/cicalooo/ninfer-linux/releases/latest/download/install.sh | bash -s -- --prefix "$HOME/.local/ninfer"
```

The script checks the tarball SHA-256, unpacks `ninfer`, `ninfer-serve`, `ninfer-calibrate`, `ninfer-perplexity`, and `ninfer-ngram-profile` (one multicall binary), and runs `ninfer --help`.

### Runtime libraries

The binary is dynamically linked against system/CUDA libraries only (FFmpeg and dav1d are statically linked):

- `libcudart.so.13` and `libcublas.so.13` (CUDA 13 toolkit or matching runtime packages)
- `libcurl.so.4`, `libz.so.1`
- **glibc 2.44+** (compiled on Arch Linux; for older Debian/Ubuntu glibc releases, use upstream [iamwavecut/ninfer-all](https://github.com/iamwavecut/ninfer-all/releases) Debian 13 builds or rebuild on your distro)

On Arch: `cuda` (or the CUDA 13 runtime libs). The NVIDIA driver is not enough by itself for `libcudart`.

## Run

Download a `.ninfer` artifact (this repo does **not** ship weights). Then:

```bash
/opt/ninfer/ninfer /path/to/model.ninfer \
  --prompt "Say hello in one short sentence." \
  --max-context 4096 --kv-capacity 4096 --max-new 32 \
  --kv-dtype int8 --no-thinking --no-cuda-graph --gdn-state-fp16
```

Serve (example with vision and MTP):

```bash
/opt/ninfer/ninfer-serve /path/to/model.ninfer \
  --host 127.0.0.1 --port 8080 \
  --max-context 65536 --kv-dtype int8 \
  --spec mtp --draft-tokens 3 --adaptive-mtp --vision --video-fps 2
```

Qwen4-35B-A3B needs its n-gram table and picks its own drafting (MTP, two tokens a round, plus context lookup) when `--spec` is not given:

```bash
/opt/ninfer/ninfer-serve /path/to/Qwen4-...-Vision-MTP-DFlash2.ninfer \
  --ngram-table /path/to/Qwen4-Engram-IQ4_NL.ninfer \
  --vision --max-context 32768 --kv-dtype int8
```

Invoke the CLI as `ninfer`, not `ninfer-multicall`. The multicall binary dispatches on `argv[0]`.

> **Note for `t5_g128_fp16` artifacts:** `patches/0002-t5-prism-compat.patch` losslessly unpacks `t5_g128_fp16` weights to `t2_g128_fp16` on device at load time (+~1.1 GiB VRAM on a 27B ternary model). `--embedding-residency host` is not supported for `t5_g128_fp16` artifacts; use default device residency.

## Rebuild (this tree)

The published `sm_86` binary was compiled on an RTX 3090 host (Arch Linux, CUDA `13.5.79`, glibc 2.44) with `meson`, `nasm`, and `NINFER_MULTICALL=ON`.

```bash
# Prerequisites on Arch: cuda, meson, nasm, ninja, cmake, pkgconf, curl, zlib, gcc
git clone https://github.com/iamwavecut/ninfer-all.git && cd ninfer-all
git checkout -b sm86-20261219 2328668663467eb472004ee222cdf4e29866863e
git am /path/to/ninfer-linux/patches/0001-t5-prism-compat.patch \
       /path/to/ninfer-linux/patches/0002-qwen35-9b-geometry.patch \
       /path/to/ninfer-linux/patches/0003-video-fps.patch
./scripts/fetch-media-sources.sh

export CC=/usr/bin/gcc CXX=/usr/bin/g++ CUDACXX=/opt/cuda/bin/nvcc CUDAHOSTCXX=/usr/bin/g++
cmake -S . -B build-sm86 -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_C_COMPILER="$CC" -DCMAKE_CXX_COMPILER="$CXX" -DCMAKE_CUDA_COMPILER=$CUDACXX \
  -DCMAKE_CUDA_HOST_COMPILER="$CUDAHOSTCXX" -DCMAKE_CUDA_ARCHITECTURES=86 \
  -DNINFER_BUILD_APPS=ON -DBUILD_TESTING=ON -DNINFER_BUILD_BENCHMARKS=OFF -DNINFER_MULTICALL=ON
cmake --build build-sm86 --parallel 8 --target ninfer-multicall
# upstream mistral5 real tests do not compile at this commit; build/run specific tests:
cmake --build build-sm86 --parallel 8 --target ninfer_artifact_materialization_test ninfer_artifact_reader_test ninfer_qwen3_5_loading_test
ctest --test-dir build-sm86 -R 'materialization|reader|qwen3_5_loading' --timeout 300
```

## License

Apache-2.0, same as upstream. See [LICENSE](LICENSE), [NOTICE](NOTICE), [LICENSE-ffmpeg.txt](LICENSE-ffmpeg.txt), and [LICENSE-dav1d.txt](LICENSE-dav1d.txt).
