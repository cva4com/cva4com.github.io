---
linkTitle: VietVoice
title: Cài đặt VietVoice-TTS bằng Conda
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

## Giới thiệu

Một thư viện chuyển đổi văn bản thành giọng nói tiếng Việt, cung cấp khả năng tổng hợp giọng nói chất lượng cao cùng tính năng sao chép giọng nói.

GitHub: https://github.com/haocse/VietVoice-TTS  
Hugging Face: https://hf.co/nguyenvulebinh/VietVoice-TTS/  

### Các tính năng

- 🎯 **TTS tiếng Việt chất lượng cao** - Tổng hợp giọng nói tự nhiên
- 🔊 **Đa dạng tùy chọn giọng nói** - Thay đổi theo giới tính, ngữ điệu, cảm xúc và phong cách
- 🎭 **Sao chép giọng nói (Voice cloning)** - Tạo bản sao giọng nói từ âm thanh mẫu
- 📱 **Giao diện kép** - Hỗ trợ cả giao diện dòng lệnh (CLI) và API Python
- 🔄 **Xử lý theo đoạn** - Xử lý hiệu quả các văn bản dài


## Yêu cầu hệ thống

* **Hệ điều hành:** Windows 10/11 (64-bit), macOS hoặc Linux (Debian/Ubuntu).
* **Python:** Yêu cầu phiên bản >= 3.10
* **Dung lượng ổ cứng:** Khuyến nghị 5GB trở lên (cho các thư viện phụ thuộc và bộ nhớ cache mô hình). Ít nhất 400 MB cho Miniconda; 3 GB trở lên cho Anaconda đầy đủ.
* **GPU:** là tùy chọn nhưng RẤT KHUYÊN DÙNG để tăng hiệu suất.
* **Internet:** Để tải xuống các thư viện phụ thuộc và mô hình từ Hugging Face Hub.

ONNX Runtime không phát hành bản build riêng cho từng tag `cuXXX` như PyTorch. Chỉ có 3 nhóm build, nên danh sách của bạn gộp lại như sau:

| CUDA của bạn | Bản cần cài |
|---|---|
| cu118 | Build CUDA 11.8 (`onnxruntime-gpu` 1.20.x) |
| cu121, cu124, cu126, cu128, cu129 | Build CUDA 12.x (`onnxruntime-gpu<1.27`) |
| cu130, cu132, cu134 | Build CUDA 13.x (`onnxruntime-gpu>=1.27`) |

{{< tabs >}}

  {{< tab name="CPU only" >}}
| Mức yêu cầu | CPU | RAM |
| :--- | :--- | :--- |
| Tối thiểu | Intel Core i3 hoặc AMD Ryzen 3 | 8 GB |
| Khuyến nghị | Intel Core i5 hoặc AMD Ryzen 5 | 16 GB |
| Hiệu năng cao | Intel Core i7/i9 hoặc AMD Ryzen 7/9 | 32 GB |
  {{< /tab >}}

  {{< tab name="NVIDIA" >}}
[Install PyTorch for NVIDIA](https://pytorch.org/get-started/locally/)
![PyTorch](/images/2026/pytorch.png)

Lưu ý: Kiểm tra phiên bản CUDA bằng lệnh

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
PyTorch có thể được cài đặt và sử dụng trên macOS. Tùy thuộc vào hệ thống và khả năng của GPU, trải nghiệm của bạn khi sử dụng PyTorch trên macOS có thể khác biệt về thời gian xử lý.
  {{< /tab >}}

{{< /tabs >}}

| Môi trường | Chạy lệnh để cài đặt  | Kiến trúc |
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

Các phiên bản PyTorch khả dụng:

```
pip index versions torch
pip index versions torch --index-url https://download.pytorch.org/whl/cu118
```

| Môi trường | 2.15.0 | 2.14.1 | 2.14.0 | 2.13.0 | 2.12.1 | 2.12.0 | 2.11.0 | 2.10.0 | 2.9.1 | 2.9.0 | 2.8.0 | 2.7.1 | 2.7.0 | 2.6.0 | 2.5.1 | 2.5.0 | 2.4.1 | 2.4.0 | 2.3.1 | 2.3.0 | 2.2.2 | 2.2.1 | 2.2.0 | 2.1.2 | 2.1.1 | 2.1.0 | 2.0.1 | 2.0.0 | 1.13.1 | 1.13.0 | 1.12.1 | 1.12.0 | 1.11.0 |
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


## Video hướng dẫn

Sắp ra mắt!
<!-- {{< youtube RyjC3iA5lzs >}} -->


## Bước 1. Cài đặt Miniconda

{{< tabs >}}

  {{< tab name="Windows" >}}
Tải xuống Miniconda: https://www.anaconda.com/download/success?reg=skipped

Liên kết trực tiếp: https://anaconda.com/api/installers/Miniconda3-latest-Windows-x86_64.exe  
Liên kết trực tiếp: https://repo.anaconda.com/miniconda/Miniconda3-latest-Windows-arm64.exe

> Cài đặt [Miniconda trên Windows](https://cva4.com/vi/tuts/tts/miniconda/)
  {{< /tab >}}

  {{< tab name="Mac" >}}
Tải xuống Miniconda: https://www.anaconda.com/download/success?reg=skipped

Liên kết trực tiếp: https://anaconda.com/api/installers/Miniconda3-latest-MacOSX-arm64.pkg

> Cài đặt [Miniconda trên MacOS](https://cva4.com/vi/tuts/tts/miniconda/#c%c3%a0i-%c4%91%e1%ba%b7t-tr%c3%aan-macoslinux)
  {{< /tab >}}

  {{< tab name="Linux" >}}
Tải xuống Miniconda: https://www.anaconda.com/download/success?reg=skipped

Liên kết trực tiếp: https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh  
Liên kết trực tiếp: https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-aarch64.sh

> Cài đặt [Miniconda trên Linux](https://cva4.com/vi/tuts/tts/miniconda/#c%c3%a0i-%c4%91%e1%ba%b7t-tr%c3%aan-macoslinux)
  {{< /tab >}}

{{< /tabs >}}


## Bước 2. Tạo môi trường Conda

Tạo tệp environment.yml:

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
> Sắp ra mắt!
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


Kích hoạt môi trường conda:

```bash
conda env create -f environment.yml
conda activate vietvoicetts
```

Clone và cài VietVoice-TTS từ source (chạy sau khi kích hoạt môi trường)

```bash
git clone https://github.com/nguyenvulebinh/VietVoice-TTS.git
cd VietVoice-TTS
```

<!-- Tải xuống bản ghi âm tham khảo

```bash
curl -L -O "https://github.com/dangvansam/viet-tts/blob/main/samples/quynh.wav"
```

Mẫu âm thanh tham khảo: `quynh.wav`

<audio controls>
  <source src="/audio/quynh.wav" type="audio/mpeg">
  Your browser does not support the audio element.
</audio> -->


## Bước 3. Chạy suy luận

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

Bây giờ, hãy chạy lệnh cơ bản để tổng hợp giọng nói:

```bash
# Basic usage
python -m vietvoicetts "Xin chào các bạn! Đây là ví dụ cơ bản về tổng hợp giọng nói tiếng Việt." output.wav

# With voice options
python -m vietvoicetts "Xin chào các bạn! Đây là ví dụ cơ bản về tổng hợp giọng nói tiếng Việt." output.wav --gender female --area northern

# Voice cloning with reference audio
python -m vietvoicetts "Xin chào các bạn! Đây là ví dụ cơ bản về tổng hợp giọng nói tiếng Việt." output.wav --reference-audio examples/sample.m4a --reference-text "Xin chào các anh chị và các bạn. Chào mừng các anh chị đến với podcast Hiếu TV. Trước khi bắt đầu, dành cho anh chị nào mới lần đầu đến podcast này."
```

Kết quả sẽ là tệp âm thanh `output.wav`


### Chạy suy luận bằng tệp Python

Tạo một tệp có tên `vietvoice_test.py`:

**Chuyển đổi văn bản thành giọng nói cơ bản**

```python
from vietvoicetts import synthesize

# Simple synthesis
duration = synthesize("Xin chào các bạn! Đây là ví dụ cơ bản về tổng hợp giọng nói tiếng Việt.", "greeting.wav")
print(f"Generated audio: {duration:.2f} seconds")
```

**Tùy chỉnh giọng nói**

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

**Sao chép giọng nói**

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

**Cấu hình tùy chỉnh**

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

Chạy tập lệnh để chuyển đổi văn bản thành giọng nói:

```bash
python vietvoice_test.py
```

<!-- Kết quả sẽ là tệp âm thanh `welcome.wav` -->

Kết quả đầu ra của "Chuyển văn bản thành giọng nói cơ bản" sẽ là tệp âm thanh `greeting.wav`  
Kết quả đầu ra của "Tùy chỉnh giọng nói" sẽ là tệp âm thanh `welcome.wav`  
Kết quả đầu ra của "Sao chép giọng nói" sẽ là tệp âm thanh `cloned_voice.wav`  
Kết quả đầu ra của "Cấu hình tùy chỉnh" sẽ là tệp âm thanh `custom.wav`


<!-- ### Khởi chạy giao diện Web -->

----
Tham khảo:
- [Generate speech in almost any language with control over age, accent, pitch and style](https://neuralexpedition.com/models/issue-102-ice-012-audio)