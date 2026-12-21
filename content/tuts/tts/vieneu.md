---
linkTitle: VieNeu
title: Install VieNeu-TTS with Conda
weight: 18
cascade:
  type: docs
tags:
  - TTS
  - VieNeu
  - VieNeu-TTS
  - Open Weights
params:
  tabs:
    sync: true
---

## Introduction

**VieNeu-TTS** is the next generation of on-device Vietnamese TTS: **10,000+ hours** of bilingual training, **instant voice cloning**, a dedicated **Podcast/Conversation** mode, and **extremely fast** — real-time streaming with first audio in ~115 ms, **RTF ≈ 0.01–0.02** batched on a consumer GPU (RTX 3060), ~2× real-time on a plain CPU.

GitHub: https://github.com/pnnbao97/VieNeu-TTS  
PyPI: https://pypi.org/project/vieneu  
Hugging Face: https://hf.co/pnnbao-ump  
Demo: https://hf.co/spaces/pnnbao-ump/VieNeu-TTS-v3-Turbo  
Try it online: https://www.vieneu.io  
Docs: https://docs.vieneu.io/docs/getting-started/installation  

### Models

| Model | Format | Quality | Speed | Disk | RAM Usage |
|---|---|---|---|---|---|
| VieNeu-TTS (0.5B) | PyTorch | Best | Very Fast (GPU) | ~2 GB | ~3 GB |
| VieNeu-TTS-0.3B | PyTorch | Great | Ultra Fast (2x) | ~1.2 GB | ~2 GB |
| GGUF Q8 variants | GGUF | Great | Fast (CPU) | ~350 MB | ~500 MB |
| GGUF Q4 variants | GGUF | Good | Very Fast (CPU) | ~200 MB | ~300 MB |

All models are hosted on [HuggingFace](https://huggingface.co) and auto-downloaded on first use.  
Models are cached at `~/.cache/huggingface/hub/` after first download.


### Available Voices

The v3 Turbo engine includes **25 preset voices** covering **3 regions** (North, Central, South) with diverse genders and speaking characters. `list_preset_voices()` (and the Web UI / API voice lists) show them in this order:

- ⭐ **Editors' picks** — the 10 we recommend starting with, hand-selected for naturalness and stability: **Adam bựa, Trúc Ly, Thiện Minh, Mai Anh, Hải Đăng** *(default)*, **Thùy Dung, Thiền Tâm Đức, Ngọc Huyền, Quang Sơn, Ngọc Trân**
- **Northern (Bắc)**: Minh Đức, Phạm Tuyên, Xuân Vĩnh, Thanh Bình, Ngọc Linh, Đoan Trang, Quỳnh Anh, Quốc Tuấn (+ picks above)
- **Central (Trung)**: Quang Sơn, Ngọc Trân
- **Southern (Nam)**: Adam, Thái Sơn, Thục Đoan, Minh Triết, Mỹ Duyên, Đức Trí, Kim Thanh (+ Thùy Dung)


## Prerequisites

System requirements:
*   **Operating System:** Windows 10/11 (64-bit), macOS, or Linux (Debian/Ubuntu).
*   **Python:** version >= 3.10 required
*   **Disk Space:** 5GB+ recommended (for dependencies and model cache). At least 400 MB for Miniconda; 3 GB+ for full Anaconda.
*   **The GPU** is optional. It runs smoothly on a laptop CPU.
*   **Internet:** For downloading dependencies and models from Hugging Face Hub.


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

| Environment | Run this Command | Architecture |
| :-- | :-- | :-- |
| CPU only  | `pip3 install torch torchaudio` | IA-32 and Intel 64 |
| Apple Silicon | `pip3 install torch torchaudio` | |
| AMD ROCm | [Install PyTorch for ROCm](https://rocm.docs.amd.com/projects/ai-ecosystem/en/latest/frameworks/pytorch/install.html) | |
| CUDA 11.8 | `pip3 install torch torchaudio --index-url https://download.pytorch.org/whl/cu118` | Kepler/Maxwell → Ada Lovelace, Hopper |
| CUDA 12.1 | `pip3 install torch torchaudio --index-url https://download.pytorch.org/whl/cu121` | Kepler/Maxwell → Ada Lovelace, Hopper |
| CUDA 12.4 | `pip3 install torch torchaudio --index-url https://download.pytorch.org/whl/cu124` | Kepler/Maxwell → Ada Lovelace, Hopper |
| CUDA 12.6 | `pip3 install torch torchaudio --index-url https://download.pytorch.org/whl/cu126` | Maxwell → Hopper |
| CUDA 12.8 | `pip3 install torch torchaudio --index-url https://download.pytorch.org/whl/cu128` | Volta → Blackwell |
| CUDA 12.9 | `pip3 install torch torchaudio --index-url https://download.pytorch.org/whl/cu129` | Volta → Blackwell |
| CUDA 13.0 | `pip3 install torch torchaudio --index-url https://download.pytorch.org/whl/cu130` | Turing → Blackwell |
| CUDA 13.2 | `pip3 install torch torchaudio --index-url https://download.pytorch.org/whl/cu132` | Turing → Blackwell |
| CUDA 13.4 | `pip3 install torch torchaudio --index-url https://download.pytorch.org/whl/cu134` | Turing → Blackwell |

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
{{< /tab >}}

{{< tab name="AMD" >}}
[Install PyTorch for ROCm](https://rocm.docs.amd.com/projects/ai-ecosystem/en/latest/frameworks/pytorch/install.html)
![PyTorch](/images/2026/ROCm.png)
{{< /tab >}}

{{< tab name="Apple Silicon" >}}
PyTorch can be installed and used on macOS. Depending on your system and GPU capabilities, your experience with PyTorch on macOS may vary in terms of processing time.
{{< /tab >}}

{{< /tabs >}}


Note:
- **Versions v1/v2** perform this step using the Python library `phonemizer`, which in turn calls the **eSpeak NG** program installed on the system. Consequently, installing eSpeak NG was mandatory for those versions.
- **Versions v3 Turbo and v3 Nano** utilize **`sea-g2p`**, a G2P (grapheme-to-phoneme) toolkit written in Rust by the author of VieNeu. It is installed automatically via pip (`sea-g2p>=0.9.1` in `pyproject.toml`) and does not require eSpeak.


## Video tutorial

<!-- Coming soon! -->
{{< youtube XUmena6PI_c >}}


### Which installation method to use?

| # | Need | Recommended | Command |
|---|---|---|---|
| 1 | Run the Web UI, try voices, possibly edit the code or fine-tune | **Method 1 (uv)**. This is the author's recommended method and the least error-prone, because versions are locked in `uv.lock`. | `git clone https://github.com/pnnbao97/VieNeu-TTS.git`<br>`cd VieNeu-TTS`<br>`uv sync` (CPU) / `uv sync --extra cuda` (GPU)<br>`uv run vieneu-web` |
| 2 | Call TTS from your own Python program (e.g. a story-reading app) | **Method 2 (`pip install vieneu`)** in that project's environment. Remember to pin `gradio==5.49.1` if you use `vieneu-web`. | `pip install vieneu gradio==5.49.1` |
| 3 | Must use conda (e.g. to manage it alongside other projects) | **Conda** (conda + `pip install -e .`); just always pin `gradio==5.49.1`. | `git clone https://github.com/pnnbao97/VieNeu-TTS.git`<br>`cd VieNeu-TTS`<br>`conda activate vieneu`<br>`pip install -e . gradio==5.49.1` |
| 4 | Just want to try it on Windows, not interested in the code | The **Windows standalone installer** mentioned in the README. | Download at: https://www.vieneu.io/#/download |

<!--
> [!TIP]
> **On Windows?** The fastest way to get started is the standalone installer at **[vieneu.io/#/download](https://www.vieneu.io/#/download)** — no need to install `uv` or clone the repo manually.
-->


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
name: vieneutts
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
      # Pin Gradio 5.49.1; Gradio 6 breaks the web interface
      - gradio==5.49.1

      # Install the VieNeu-TTS from source (editable mode)
      # - vieneu
      - -e .
```
{{< /tab >}}

{{< tab name="NVIDIA" >}}
```yml
name: vieneutts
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
      - torchaudio

      # Install the Official dependencies from VietVoice-TTS's pyproject.toml
      - transformers
      - safetensors

      # Pin Gradio 5.49.1; Gradio 6 breaks the web interface
      - gradio==5.49.1

      # Install the VieNeu-TTS from source (editable mode)
      # - vieneu
      - -e .
```
{{< /tab >}}

{{< tab name="AMD" >}}
> Coming soon!
{{< /tab >}}

{{< tab name="Apple Silicon" >}}
```yml
name: vieneutts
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
      # Pin Gradio 5.49.1; Gradio 6 breaks the web interface
      - gradio==5.49.1

      # Install the VieNeu-TTS from source (editable mode)
      # - vieneu
      - -e .
```
{{< /tab >}}

{{< /tabs >}}


1. **Clone the Repo:**

Clone and install VieNeu-TTS from source

```bash
git clone https://github.com/pnnbao97/VieNeu-TTS.git
cd VieNeu-TTS
```

2. **Create and activate conda environment:**

Activate conda environment:

```bash
conda env create -f environment.yml
conda activate vieneutts
```

<!--
3. **Install Dependencies:**

```bash
git clone https://github.com/pnnbao97/VieNeu-TTS.git
cd VieNeu-TTS
uv sync
uv run vieneu-web
```
-->



## Step 3. Run the Inference

### Create a Python Script

Create a file named `vieneu_test.py`:

**Basic Usage**

```python
from vieneu import Vieneu

tts = Vieneu()

# Generate speech with default voice
audio = tts.infer(text="Xin chào, tôi là VieNeu.")
tts.save(audio, "output.wav")
```

**Voice Cloning**

```python
from vieneu import Vieneu

tts = Vieneu()

audio = tts.infer(
    text="Đây là giọng nói được clone.",
    ref_audio="path/to/reference.wav",
    ref_text="Transcript of the reference audio."
)
tts.save(audio, "cloned.wav")
```

**Using Preset Voices**

```python
from vieneu import Vieneu

tts = Vieneu()

# List available voices
voices = tts.list_preset_voices()
for description, voice_id in voices:
    print(f"{description}")
    # Use a specific voice
    voice = tts.get_preset_voice(voice_id)
    tts.save(tts.infer(f"Chào bạn tôi là giọng đọc {description}!", voice=voice), f"{voice_id}.wav")
```

**Streaming**

```python
from vieneu import Vieneu

tts = Vieneu()

for audio_chunk in tts.infer_stream(text="Một đoạn văn dài..."):
    # Process each audio chunk as it's generated
    play_audio(audio_chunk)
```

**Batch Processing**

```python
from vieneu import Vieneu

tts = Vieneu()

texts = ["Câu một.", "Câu hai.", "Câu ba."]
audios = tts.infer_batch(texts)

for i, audio in enumerate(audios):
    tts.save(audio, f"output_{i}.wav")
```

Run the script to convert text to speech:

```bash
python vieneu_test.py
```

<!-- The result will be the audio file `output.wav` -->

The output of "Basic Usage" will be the audio file `output.wav`  
The output of "Voice Cloning" will be the audio file `cloned.wav`  
The output of "Batch Processing" will be the audio file `output_{i}.wav`
<!-- The output of "Streaming" will be the audio file `custom.wav` -->

The result of "Using preset voices" will be an audio file corresponding to each voice.

```bash
⭐ Adam bựa — Nam · Bắc · Phong cách tự nhiên
⭐ Trúc Ly — Nữ · Bắc · Phong cách tự nhiên
⭐ Thiện Minh — Nam · Bắc · Phong cách kể chuyện
⭐ Mai Anh — Nữ · Bắc · Phong cách tin tức
⭐ Hải Đăng — Nam · Bắc · Phong cách tự nhiên
⭐ Thùy Dung — Nữ · Nam · Phong cách tin tức
⭐ Thiền Tâm Đức — Nam · Bắc · Phong cách kể chuyện
⭐ Ngọc Huyền — Nữ · Bắc · Giọng đọc tự nhiên
⭐ Quang Sơn — Nam · Trung · Phong cách tự nhiên
⭐ Ngọc Trân — Nữ · Trung · Phong cách tự nhiên
Minh Đức — Nam · Bắc · Phong cách tin tức
Phạm Tuyên — Nam · Bắc · Phong cách tự nhiên
Thái Sơn — Nam · Nam · Phong cách kể chuyện
Xuân Vĩnh — Nam · Bắc · Phong cách tự nhiên
Thanh Bình — Nam · Bắc · Phong cách kể chuyện
Ngọc Linh — Nữ · Bắc · Phong cách kể chuyện
Đoan Trang — Nữ · Bắc · Phong cách tự nhiên
Thục Đoan — Nữ · Nam · Phong cách kể chuyện
Minh Triết — Nam · Nam · Phong cách tin tức
Mỹ Duyên — Nữ · Nam · Phong cách đọc truyện
Quỳnh Anh — Nữ · Bắc · Phong cách đọc truyện
Đức Trí — Nam · Nam · Phong cách đọc truyện
Kim Thanh — Nữ · Nam · Phong cách đọc truyện
Adam — Nam · Nam · Giọng đọc tự nhiên
Quốc Tuấn — Nam · Bắc · Phong cách tự nhiên
```


### Web UI (Gradio)

The fastest way to try VieNeu-TTS:

```bash
vieneu-web
```

Open [http://127.0.0.1:7860](http://127.0.0.1:7860) - type text, pick a voice, click generate.