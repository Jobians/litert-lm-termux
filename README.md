# LiteRT-LM for Termux

A prebuilt [LiteRT-LM](https://github.com/google-ai-edge/LiteRT-LM) binary for running large language models on Android in [Termux](https://github.com/termux/termux-app), with CPU and GPU support.

> This is an unofficial build and is not affiliated with or endorsed by Google.

## Requirements

- [Termux](https://github.com/termux/termux-app) on an arm64 Android device (`uname -m` prints `aarch64`)
- A model in `.litertlm` format (see the [supported models](https://developers.google.com/edge/litert-lm/overview#supported-models))

## Installation

```bash
mkdir -p ~/litert-lm && cd ~/litert-lm
curl -fL https://github.com/jobians/litert-lm-termux/releases/download/v0.21.0/litert_lm_main-v0.21.0-android-arm64.tar.gz | tar -xz
```

For the latest version, see [Releases](https://github.com/jobians/litert-lm-termux/releases). Each release includes `SHA256SUMS.txt` for verifying downloads.

## Usage

Each run answers one prompt and exits. Replace `model.litertlm` with the path to your model.

```bash
cd ~/litert-lm

# CPU
./litert_lm_main --backend=cpu --model_path=model.litertlm --input_prompt="Hello"

# GPU (OpenCL)
./litert_lm_main --backend=gpu --model_path=model.litertlm --input_prompt="Hello"
```

<details>
<summary><b>Older versions (before v0.21.0)</b></summary>

<br>

Older releases need separate libraries for GPU support. Install into a separate folder so they don't mix with newer versions:

```bash
mkdir -p ~/litert-lm-0.18 && cd ~/litert-lm-0.18
curl -fL https://github.com/jobians/litert-lm-termux/releases/download/v0.18.0/litert_lm_main-v0.18.0-android-arm64.tar.gz | tar -xz
```

For GPU support, also run:

```bash
curl -fL https://github.com/jobians/litert-lm-termux/releases/download/v0.18.0/litert_lm_gpu-v0.18.0-android-arm64.tar.gz | tar -xz
```

Run from that folder. GPU needs `LD_LIBRARY_PATH`:

```bash
# CPU
./litert_lm_main --backend=cpu --model_path=model.litertlm --input_prompt="Hello"

# GPU
LD_LIBRARY_PATH="$PWD" ./litert_lm_main --backend=gpu --model_path=model.litertlm --input_prompt="Hello"
```

</details>

## Performance

GPU usually takes longer to start, so CPU can be quicker for short replies. Add `--benchmark` to compare both backends on your device. For faster loading, keep models in Termux's home directory rather than `/sdcard`.

Tested on an OPPO Reno 12 5G (MediaTek Dimensity 7300-Energy) with `v0.21.0` and Qwen3 0.6B:

| Backend | Prefill (tokens/s) | Decode (tokens/s) |
|---|---|---|
| CPU | 5.71 | 2.72 |
| GPU | 12.39 | 4.65 |

These are single runs; results vary with the model, temperature and battery settings.

## Troubleshooting

| Problem | Solution |
|---|---|
| `EGLDisplay was not properly terminated` | This warning is harmless. |
| GPU backend fails to start | Your device may lack a compatible OpenCL driver. Use the CPU backend. |
| `Offset ... is greater than file size` | The model file is incomplete. Download it again. |

## Building from Source

Fork this repository, open **Actions → Run workflow**, and enter a LiteRT-LM release tag. New upstream releases are also built automatically every week; these builds are not tested on a device.

## License

LiteRT-LM is developed by Google and licensed under [Apache 2.0](https://github.com/google-ai-edge/LiteRT-LM/blob/main/LICENSE).
