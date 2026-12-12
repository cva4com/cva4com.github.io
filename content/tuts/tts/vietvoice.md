---
linkTitle: VietVoice
title: Install VietVoice-TTS with Conda
weight: 18
cascade:
  type: docs
tags:
  - TTS
  - VietVoice
  - VietVoice-TTS
  - Open Weights
params:
  tabs:
    sync: true
---

## Introduction

A Vietnamese Text-to-Speech library that provides high-quality speech synthesis with voice cloning capabilities.

GitHub: https://github.com/haocse/VietVoice-TTS  
Hugging Face: https://hf.co/nguyenvulebinh/VietVoice-TTS/  

### Features

- 🎯 **High-quality Vietnamese TTS** - Natural-sounding speech synthesis
- 🔊 **Multiple voice options** - Gender, accent, emotion, and style variations
- 🎭 **Voice cloning** - Clone voices using reference audio
- 📱 **Dual interfaces** - Both CLI and Python API
- 🔄 **Chunk processing** - Handle long texts efficiently


## Prerequisites

System requirements:
*   **Operating System:** Windows 10/11 (64-bit), macOS, or Linux (Debian/Ubuntu).
*   **Python:** version >= 3.10 required
*   **Disk Space:** 5GB+ recommended (for dependencies and model cache). At least 400 MB for Miniconda; 3 GB+ for full Anaconda.
*   **The GPU** is optional but HIGHLY Recommended for Performance.
*   **Internet:** For downloading dependencies and models from Hugging Face Hub.

ONNX Runtime doesn't publish a separate build per `cuXXX` tag the way PyTorch does. There are only three CUDA builds, so your list collapses into three groups:

| Your CUDA | Build to install |
|---|---|
| cu118 | CUDA 11.8 build (`onnxruntime-gpu` 1.20.x) |
| cu121, cu124, cu126, cu128, cu129 | CUDA 12.x build (`onnxruntime-gpu<1.27`) |
| cu130, cu132, cu134 | CUDA 13.x build (`onnxruntime-gpu>=1.27`) |

{{< tabs >}}

  {{< tab name="CPU only" >}}
| Requirements | CPU | RAM |
| :--- | :--- | :--- |
| Minimum | Intel Core i3 or AMD Ryzen 3 | 8 GB |
| Recommended | Intel Core i5 or AMD Ryzen 5 | 16 GB |
| High-performance | Intel Core i7/i9 or AMD Ryzen 7/9 | 32 GB |
  {{< /tab >}}

  {{< tab name="NVIDIA" >}}
[Install PyTorch for NVIDIA](https://pytorch.org/get-started/locally/)
![PyTorch](/images/2026/pytorch.png)

Note: CUDA version check by command

```bash
nvidia-smi
```

![PyTorch](/images/2026/nvidia-smi.png)
  {{< /tab >}}

  {{< tab name="AMD" >}}
[Install PyTorch for ROCm](https://rocm.docs.amd.com/projects/ai-ecosystem/en/latest/frameworks/pytorch/install.html)
![PyTorch](/images/2026/ROCm.png)
  {{< /tab >}}

  {{< tab name="Apple Silicon" >}}
PyTorch can be installed and used on macOS. Depending on your system and GPU capabilities, your experience with PyTorch on macOS may vary in terms of processing time.
  {{< /tab >}}

{{< /tabs >}}

| Environment | Run this Command | Architecture |
| :-- | :-- | :-- |
| CPU only  | `pip3 install torch` | IA-32 and Intel 64 |
| Apple Silicon | `pip3 install torch` | |
| AMD ROCm | [Install PyTorch for ROCm](https://rocm.docs.amd.com/projects/ai-ecosystem/en/latest/frameworks/pytorch/install.html) | |
| CUDA 11.8 | `pip3 install torch --index-url https://download.pytorch.org/whl/cu118` | Kepler/Maxwell → Ada Lovelace, Hopper |
| CUDA 12.1 | `pip3 install torch --index-url https://download.pytorch.org/whl/cu121` | Kepler/Maxwell → Ada Lovelace, Hopper |
| CUDA 12.4 | `pip3 install torch --index-url https://download.pytorch.org/whl/cu124` | Kepler/Maxwell → Ada Lovelace, Hopper |
| CUDA 12.6 | `pip3 install torch --index-url https://download.pytorch.org/whl/cu126` | Maxwell → Hopper |
| CUDA 12.8 | `pip3 install torch --index-url https://download.pytorch.org/whl/cu128` | Volta → Blackwell |
| CUDA 12.9 | `pip3 install torch --index-url https://download.pytorch.org/whl/cu129` | Volta → Blackwell |
| CUDA 13.0 | `pip3 install torch --index-url https://download.pytorch.org/whl/cu130` | Turing → Blackwell |
| CUDA 13.2 | `pip3 install torch --index-url https://download.pytorch.org/whl/cu132` | Turing → Blackwell |
| CUDA 13.4 | `pip3 install torch --index-url https://download.pytorch.org/whl/cu134` | Turing → Blackwell |

PyTorch Available versions:

```
pip index versions torch
pip index versions torch --index-url https://download.pytorch.org/whl/cu118
```

| Environment | 2.15.0 | 2.14.1 | 2.14.0 | 2.13.0 | 2.12.1 | 2.12.0 | 2.11.0 | 2.10.0 | 2.9.1 | 2.9.0 | 2.8.0 | 2.7.1 | 2.7.0 | 2.6.0 | 2.5.1 | 2.5.0 | 2.4.1 | 2.4.0 | 2.3.1 | 2.3.0 | 2.2.2 | 2.2.1 | 2.2.0 | 2.1.2 | 2.1.1 | 2.1.0 | 2.0.1 | 2.0.0 | 1.13.1 | 1.13.0 | 1.12.1 | 1.12.0 | 1.11.0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cpu | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| cu118 |  |  |  |  |  |  |  |  |  |  |  | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |  |  |  |  |  |
| cu121 |  |  |  |  |  |  |  |  |  |  |  |  |  |  | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |  |  |  |  |  |  |  |
| cu124 |  |  |  |  |  |  |  |  |  |  |  |  |  | ✅ | ✅ | ✅ | ✅ | ✅ |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| cu126 |  | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| cu128 |  |  |  |  |  |  | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| cu129 |  |  |  |  |  |  |  |  |  | ✅ | ✅ |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| cu130 |  | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| cu132 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| cu134 | ✅ |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |


## Video tutorial

Coming soon!
<!-- {{< youtube RyjC3iA5lzs >}} -->


## Step 1. Install Miniconda Package

{{< tabs >}}

  {{< tab name="Windows" >}}
Download Miniconda: https://www.anaconda.com/download/success?reg=skipped

Direct link: https://anaconda.com/api/installers/Miniconda3-latest-Windows-x86_64.exe  
Direct link: https://repo.anaconda.com/miniconda/Miniconda3-latest-Windows-arm64.exe

> How to [Install Miniconda on Windows](https://cva4.com/tuts/tts/miniconda/)
  {{< /tab >}}

  {{< tab name="Mac" >}}
Download Miniconda: https://www.anaconda.com/download/success?reg=skipped

Direct link: https://anaconda.com/api/installers/Miniconda3-latest-MacOSX-arm64.pkg

> How to [Install Miniconda on MacOS](https://cva4.com/tuts/tts/miniconda/#install-miniconda-on-macos)
  {{< /tab >}}

  {{< tab name="Linux" >}}
Download Miniconda: https://www.anaconda.com/download/success?reg=skipped

Direct link: https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh  
Direct link: https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-aarch64.sh

> How to [Install Miniconda on Linux](https://cva4.com/tuts/tts/miniconda/#install-miniconda-on-linux)
  {{< /tab >}}

{{< /tabs >}}


## Step 2. Create Conda Environment

Create an environment.yml file

{{< tabs >}}

  {{< tab name="CPU only" >}}
```yml
name: vietvoicetts
channels:
  - conda-forge
  - defaults

dependencies:
  # Python version (requires >= 3.10)
  - python=3.10

  # Install FFmpeg for torchaudio library
  - ffmpeg

  - pip
  - pip:
      # PyTorch CPU only
      - torch

      # Install the Official dependencies from VietVoice-TTS's pyproject.toml
      # - numpy
      - soundfile
      - pydub
      - tqdm

      # ONNX Support
      - onnxruntime
```
  {{< /tab >}}

  {{< tab name="NVIDIA" >}}
```yml
name: vietvoicetts
channels:
  - conda-forge
  - defaults

dependencies:
  # Python version (requires >= 3.10)
  - python=3.10

  - pip
  - pip:
      # This is the PyTorch CUDA 12.6 wheels.
      - --extra-index-url https://download.pytorch.org/whl/cu126
      - torch

      # Install the Official dependencies from VietVoice-TTS's pyproject.toml
      # - numpy
      - soundfile
      - pydub
      - tqdm

      # GPU version of ONNX runtime
      # This is for < CUDA 12.x
      # - onnxruntime-gpu==1.20.*

      # This is for CUDA 12.x
      - onnxruntime-gpu[cuda,cudnn]<1.27

      # This is for CUDA 13.x
      # - onnxruntime-gpu[cuda,cudnn]>=1.27
```
  {{< /tab >}}

  {{< tab name="AMD" >}}
> Coming soon!
  {{< /tab >}}

  {{< tab name="Apple Silicon" >}}
```yml
name: vietvoicetts
channels:
  - conda-forge
  - defaults

dependencies:
  # Python version (requires >= 3.10)
  - python=3.10

  # Install FFmpeg for torchaudio library
  - ffmpeg

  - pip
  - pip:
      # PyTorch CPU only
      - torch

      # Install the Official dependencies from VietVoice-TTS's pyproject.toml
      # - numpy
      - soundfile
      - pydub
      - tqdm

      # ONNX Support
      - onnxruntime
```
  {{< /tab >}}

{{< /tabs >}}


Activate conda environment:

```bash
conda env create -f environment.yml
conda activate vietvoicetts
```

Clone and install VietVoice-TTS from source (run after activating the environment)

```bash
git clone https://github.com/nguyenvulebinh/VietVoice-TTS.git
cd VietVoice-TTS
```

<!-- Download the reference audio

```bash
curl -L -O "https://github.com/dangvansam/viet-tts/blob/main/samples/quynh.wav"
```

Reference audio sample voice: `quynh.wav`

<audio controls>
  <source src="/audio/quynh.wav" type="audio/mpeg">
  Your browser does not support the audio element.
</audio> -->


## Step 3. Run the Inference

### Command Line Interface

```bash
# help information
python -m vietvoicetts -h
```

```bash
usage: __main__.py [-h] [--gender {male,female}] [--group {story,news,audiobook,interview,review}] [--area {northern,southern,central}] [--emotion {neutral,serious,monotone,sad,surprised,happy,angry}]
                   [--reference-audio REFERENCE_AUDIO] [--reference-text REFERENCE_TEXT] [--speed SPEED] [--random-seed RANDOM_SEED] [--model-url MODEL_URL] [--model-cache-dir MODEL_CACHE_DIR]
                   [--nfe-step NFE_STEP] [--fuse-nfe FUSE_NFE] [--cross-fade-duration CROSS_FADE_DURATION] [--max-chunk-duration MAX_CHUNK_DURATION] [--min-target-duration MIN_TARGET_DURATION]
                   [--inter-op-threads INTER_OP_THREADS] [--intra-op-threads INTRA_OP_THREADS] [--log-severity LOG_SEVERITY]
                   text output

VietVoice TTS - Vietnamese Text-to-Speech

positional arguments:
  text                  Text to synthesize
  output                Output audio file path

options:
  -h, --help            show this help message and exit
  --gender {male,female}
                        Voice gender
  --group {story,news,audiobook,interview,review}
                        Voice group/style
  --area {northern,southern,central}
                        Voice area/accent
  --emotion {neutral,serious,monotone,sad,surprised,happy,angry}
                        Voice emotion
  --reference-audio REFERENCE_AUDIO
                        Path to reference audio file
  --reference-text REFERENCE_TEXT
                        Text corresponding to reference audio
  --speed SPEED         Speech speed multiplier
  --random-seed RANDOM_SEED
                        Random seed. This is important for keeping the same voice when synthesizing.
  --model-url MODEL_URL
                        URL to download model from
  --model-cache-dir MODEL_CACHE_DIR
                        Directory to cache model files
  --nfe-step NFE_STEP   Number of NFE steps
  --fuse-nfe FUSE_NFE   Fuse NFE steps
  --cross-fade-duration CROSS_FADE_DURATION
                        Cross-fade duration in seconds
  --max-chunk-duration MAX_CHUNK_DURATION
                        Maximum chunk duration in seconds
  --min-target-duration MIN_TARGET_DURATION
                        Minimum target duration in seconds
  --inter-op-threads INTER_OP_THREADS
                        Number of inter-op threads
  --intra-op-threads INTRA_OP_THREADS
                        Number of intra-op threads
  --log-severity LOG_SEVERITY
                        Log severity level
```

Now, run the basic example command to synthesize speech:

```bash
# Basic usage
python -m vietvoicetts "Xin chào các bạn! Đây là ví dụ cơ bản về tổng hợp giọng nói tiếng Việt." output.wav

# With voice options
python -m vietvoicetts "Xin chào các bạn! Đây là ví dụ cơ bản về tổng hợp giọng nói tiếng Việt." output.wav --gender female --area northern

# Voice cloning with reference audio
python -m vietvoicetts "Xin chào các bạn! Đây là ví dụ cơ bản về tổng hợp giọng nói tiếng Việt." output.wav --reference-audio examples/sample.m4a --reference-text "Xin chào các anh chị và các bạn. Chào mừng các anh chị đến với podcast Hiếu TV. Trước khi bắt đầu, dành cho anh chị nào mới lần đầu đến podcast này."
```

The result will be the audio file `output.wav`


### Python Script

Create a file named `vietvoice_test.py`:

**Basic Text-to-Speech**

```python
from vietvoicetts import synthesize

# Simple synthesis
duration = synthesize("Xin chào các bạn! Đây là ví dụ cơ bản về tổng hợp giọng nói tiếng Việt.", "greeting.wav")
print(f"Generated audio: {duration:.2f} seconds")
```

**Voice Customization**

```python
from vietvoicetts import synthesize

# Female voice with northern accent and happy emotion
duration = synthesize(
    "Xin chào các bạn! Đây là ví dụ cơ bản về tổng hợp giọng nói tiếng Việt.",
    "welcome.wav",
    gender="female",
    area="northern",
)
```

**Voice Cloning**

```python
from vietvoicetts import synthesize

# Clone voice from reference audio
duration = synthesize(
    "Đây là giọng nói được nhân bản từ tệp âm thanh tham chiếu",
    "cloned_voice.wav",
    reference_audio="examples/sample.m4a",
    reference_text="Xin chào các anh chị và các bạn. Chào mừng các anh chị đến với podcast Hiếu TV. Trước khi bắt đầu, dành cho anh chị nào mới lần đầu đến podcast này."
)
```

**Custom Configuration**

```python
from vietvoicetts import TTSApi, ModelConfig

# Custom model configuration
config = ModelConfig(
    speed=1.2,
    random_seed=12345
)

api = TTSApi(config)
duration = api.synthesize_to_file("Xin chào các bạn! Đây là ví dụ cơ bản về tổng hợp giọng nói tiếng Việt.", "custom.wav")
```

Run the script to convert text to speech:

```bash
python vietvoice_test.py
```

<!-- The result will be the audio file `output.wav` -->

The output of "Basic Text-to-Speech" will be the audio file `greeting.wav`  
The output of "Voice Customization" will be the audio file `welcome.wav`  
The output of "Voice Cloning" will be the audio file `cloned_voice.wav`  
The output of "Custom Configuration" will be the audio file `custom.wav`


<!-- ### Web Demo (Gradio) -->

----
Reference:
- [Install ONNX Runtime](https://onnxruntime.ai/docs/install/)