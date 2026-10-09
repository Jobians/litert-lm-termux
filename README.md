# litert-lm-termux

Prebuilt [LiteRT-LM](https://github.com/google-ai-edge/LiteRT-LM) `litert_lm_main` for **Termux** on Android (aarch64, bionic libc), built with GitHub Actions and the Android NDK.

> Unofficial build. Not affiliated with or endorsed by Google. LiteRT-LM is licensed under Apache 2.0 by its authors; the prebuilt `.so` files are copied unmodified from the upstream repo.

## Requirements

- Android phone with an **arm64** CPU. Check with `uname -m` in Termux; it should print `aarch64`.
- [Termux](https://github.com/termux/termux-app)
- A `.litertlm` model file (see the upstream README for supported models)

## Releases

Each release has three archives:

| Archive | Contents | Needed for |
|---|---|---|
| `litert_lm_main-<version>-android-arm64.tar.gz` | `litert_lm_main` binary | always |
| `litert_lm_core-<version>-android-arm64.tar.gz` | `libGemmaModelConstraintProvider.so` | always (the binary will not start without it) |
| `litert_lm_gpu-<version>-android-arm64.tar.gz` | OpenCL / WebGPU accelerator libraries | `--backend=gpu` only |

`SHA256SUMS.txt` has checksums for the archives.

## Install

```bash
mkdir -p ~/litert-lm && cd ~/litert-lm
V=v0.18.0
B=https://github.com/jobians/litert-lm-termux/releases/download/$V
for p in main core gpu; do
  curl -L $B/litert_lm_$p-$V-android-arm64.tar.gz | tar -xz
done
```

For CPU only, skip `gpu` (loop over `main core`).

## Run

```bash
cd ~/litert-lm
LD_LIBRARY_PATH="$PWD" ./litert_lm_main \
  --backend=cpu \
  --model_path=/path/to/model.litertlm \
  --input_prompt="Hello!"
```

Use `--backend=gpu` to run on the GPU. `LD_LIBRARY_PATH` must point at the folder that holds the `.so` files, because Android does not search the binary's own folder.

Do not set `LD_LIBRARY_PATH=$PREFIX/lib`: Termux ships its own OpenCL/Vulkan stubs there, which can hide your phone's real GPU drivers.

Optional alias:

```bash
echo 'alias litert="LD_LIBRARY_PATH=$HOME/litert-lm $HOME/litert-lm/litert_lm_main"' >> ~/.bashrc
```

## Notes

- `litert_lm_main` runs a single prompt and exits; it is not an interactive chat.
- GPU is not always faster. On the author's test phone (MediaTek Mali), a small 270M-class model was faster on CPU, while a ~2B Gemma model was about 2x faster on GPU. Benchmark your own model:

  ```bash
  for b in cpu gpu; do
    LD_LIBRARY_PATH="$PWD" ./litert_lm_main --backend=$b --model_path=MODEL \
      --benchmark --benchmark_prefill_tokens=256 --benchmark_decode_tokens=128 --async=false \
      2>&1 | grep -E "Prefill Speed|Decode Speed"
  done
  ```

- Keep model files in Termux's home folder, not `/sdcard` (shared storage is slower and mounted noexec).
- The harmless `EGLDisplay was not properly terminated` warning at exit can be ignored.
- `libwebgpu_dawn.so` is not included. GPU worked through OpenCL without it on the author's phone; phones without a working OpenCL driver may need the upstream WebGPU libraries.

## Build it yourself

1. Fork or create a repo and add the workflow as `.github/workflows/build-termux.yml`.
2. Go to **Actions → Run workflow** and enter an upstream release tag such as `v0.18.0`.
3. Under **Settings → Actions → General → Workflow permissions**, select "Read and write" so the release step can publish.

The workflow checks out `google-ai-edge/LiteRT-LM` at that tag and runs:

```bash
bazel build --config=android_arm64 --define=litert_runtime_link_mode=dynamic //runtime/engine:litert_lm_main
```

It uses NDK r28b and takes a long time on a free runner.

## Credits

All code is from [google-ai-edge/LiteRT-LM](https://github.com/google-ai-edge/LiteRT-LM).
