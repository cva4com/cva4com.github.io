---
linkTitle: VieNeu
title: Cài đặt VieNeu-TTS bằng Conda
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

## Giới thiệu

**VieNeu-TTS** là thế hệ tiếp theo của mô hình chuyển văn bản thành giọng nói (TTS) tiếng Việt chạy trên thiết bị: **10.000+ giờ dữ liệu** huấn luyện song ngữ, **clone giọng tức thì**, chế độ **Podcast/Hội thoại** chuyên dụng, và **cực nhanh** — streaming thời gian thực với chunk đầu ~115 ms, **RTF ≈ 0,01–0,02** khi batch trên GPU phổ thông (RTX 3060), nhanh ~2× thời gian thực trên CPU thường.

GitHub: https://github.com/pnnbao97/VieNeu-TTS  
PyPI: https://pypi.org/project/vieneu  
Hugging Face: https://hf.co/pnnbao-ump  
Demo: https://hf.co/spaces/pnnbao-ump/VieNeu-TTS-v3-Turbo  
Try it online: https://www.vieneu.io  
Docs: https://docs.vieneu.io/vi/docs/getting-started/installation  

### Các mô hình

| Mô hình | Định dạng | Chất lượng | Tốc độ | Ổ Cứng | RAM Sử Dụng |
|---|---|---|---|---|---|
| VieNeu-TTS (0.5B) | PyTorch | Tốt nhất | Rất nhanh (GPU) | ~2 GB | ~3 GB |
| VieNeu-TTS-0.3B | PyTorch | Rất tốt | Cực nhanh (2x) | ~1.2 GB | ~2 GB |
| Các biến thể GGUF Q8 | GGUF | Rất tốt | Nhanh (CPU) | ~350 MB | ~500 MB |
| Các biến thể GGUF Q4 | GGUF | Tốt | Rất nhanh (CPU) | ~200 MB | ~300 MB |

Tất cả các mô hình đều được lưu trữ trên [HuggingFace](https://huggingface.co) và sẽ tự động tải xuống trong lần sử dụng đầu tiên.  
Mô hình được lưu cache tại `~/.cache/huggingface/hub/` sau lần tải đầu tiên.

### Các giọng dựng sẵn

v3 Turbo có **25 giọng dựng sẵn** phủ **3 miền** (Bắc, Trung, Nam), đủ giới tính và phong cách đọc. `list_preset_voices()` (cũng như danh sách giọng trên Web UI / API) hiển thị theo đúng thứ tự này:

- ⭐ **Giọng tuyển chọn** — 10 giọng chúng tôi khuyên dùng trước, chọn tay theo độ tự nhiên và ổn định: **Adam bựa, Trúc Ly, Thiện Minh, Mai Anh, Hải Đăng** *(mặc định)*, **Thùy Dung, Thiền Tâm Đức, Ngọc Huyền, Quang Sơn, Ngọc Trân**
- **Miền Bắc**: Minh Đức, Phạm Tuyên, Xuân Vĩnh, Thanh Bình, Ngọc Linh, Đoan Trang, Quỳnh Anh, Quốc Tuấn (+ các giọng tuyển ở trên)
- **Miền Trung**: Quang Sơn, Ngọc Trân
- **Miền Nam**: Adam, Thái Sơn, Thục Đoan, Minh Triết, Mỹ Duyên, Đức Trí, Kim Thanh (+ Thùy Dung)


## Yêu cầu hệ thống

* **Hệ điều hành:** Windows 10/11 (64-bit), macOS hoặc Linux (Debian/Ubuntu).
* **Python:** Yêu cầu phiên bản >= 3.10
* **Dung lượng ổ cứng:** Khuyến nghị 5GB trở lên (cho các thư viện phụ thuộc và bộ nhớ cache mô hình). Ít nhất 400 MB cho Miniconda; 3 GB trở lên cho Anaconda đầy đủ.
* **GPU:** là tùy chọn. Nó chạy mượt mà trên CPU của máy tính xách tay.
* **Internet:** Để tải xuống các thư viện phụ thuộc và mô hình từ Hugging Face Hub.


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

| Môi trường | Chạy lệnh để cài đặt  | Kiến trúc |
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
{{< /tab >}}

{{< tab name="AMD" >}}
[Install PyTorch for ROCm](https://rocm.docs.amd.com/projects/ai-ecosystem/en/latest/frameworks/pytorch/install.html)
![PyTorch](/images/2026/ROCm.png)
{{< /tab >}}

{{< tab name="Apple Silicon" >}}
PyTorch có thể được cài đặt và sử dụng trên macOS. Tùy thuộc vào hệ thống và khả năng của GPU, trải nghiệm của bạn khi sử dụng PyTorch trên macOS có thể khác biệt về thời gian xử lý.
{{< /tab >}}

{{< /tabs >}}

Lưu ý:
- **Bản cũ v1/v2** làm bước này bằng thư viện Python `phonemizer`, và thư viện đó gọi chương trình **eSpeak NG** cài trên máy. Vì vậy hồi đó bắt buộc phải cài eSpeak NG.
- **Bản v3 Turbo, v3 Nano** dùng **`sea-g2p`**, một bộ G2P viết bằng Rust do chính tác giả VieNeu làm. Nó được cài tự động qua pip (`sea-g2p>=0.9.1` trong `pyproject.toml`) và không cần eSpeak.


## Video hướng dẫn

<!-- Sắp ra mắt! -->
{{< youtube XUmena6PI_c >}}


### Nên dùng cách cài đặt nào?

| # | Nhu cầu | Nên dùng | Lệnh |
|---|---|---|---|
| 1 | Muốn chạy Web UI, thử giọng, có thể sửa code hoặc fine-tune | **Cách 1 (uv)**. Đây là cách tác giả khuyên dùng và ít lỗi nhất, vì phiên bản đã được khóa trong `uv.lock`. | `git clone https://github.com/pnnbao97/VieNeu-TTS.git`<br>`cd VieNeu-TTS`<br>`uv sync` (CPU) / `uv sync --extra cuda` (GPU)<br>`uv run vieneu-web` |
| 2 | Muốn gọi TTS từ chương trình Python của riêng bạn (ví dụ: app đọc truyện) | **Cách 2 (`pip install vieneu`)** trong môi trường của dự án đó. Nhớ ghim `gradio==5.49.1` nếu có dùng `vieneu-web`. | `pip install vieneu gradio==5.49.1` |
| 3 | Bắt buộc dùng conda (ví dụ: để quản lý chung với các dự án khác) | **Conda** (conda + `pip install -e .`), chỉ cần luôn ghim `gradio==5.49.1`. | `git clone https://github.com/pnnbao97/VieNeu-TTS.git`<br>`cd VieNeu-TTS`<br>`conda activate vieneu`<br>`pip install -e . gradio==5.49.1` |
| 4 | Chỉ muốn dùng thử trên Windows, không quan tâm code | **Bộ Windows cài sẵn** mà README nhắc tới. | Tải tại: https://www.vieneu.io/#/download |

<!--
> [!TIP]
> **Dùng Windows?** Cách nhanh nhất là bộ cài độc lập tại **[vieneu.io/#/download](https://www.vieneu.io/#/download)** — không cần cài `uv` hay clone repo.
-->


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
      # Ghim Gradio 5.49.1; Gradio 6 làm lỗi giao diện web
      - gradio==5.49.1

      # Cài VieNeu-TTS từ mã nguồn Github (chế độ editable)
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

      # Ghim Gradio 5.49.1; Gradio 6 làm lỗi giao diện web
      - gradio==5.49.1

      # Cài VieNeu-TTS từ mã nguồn Github (chế độ editable)
      # - vieneu
      - -e .
```
{{< /tab >}}

{{< tab name="AMD" >}}
> Sắp ra mắt!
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
      # Ghim Gradio 5.49.1; Gradio 6 làm lỗi giao diện web
      - gradio==5.49.1

      # Cài VieNeu-TTS từ mã nguồn Github (chế độ editable)
      # - vieneu
      - -e .
```
{{< /tab >}}

{{< /tabs >}}


1. **Sao chép kho lưu trữ:**

Clone và cài VieNeu-TTS từ source

```bash
git clone https://github.com/pnnbao97/VieNeu-TTS.git
cd VieNeu-TTS
```

2. **Tạo và kích hoạt môi trường conda:**

Kích hoạt môi trường conda:

```bash
conda env create -f environment.yml
conda activate vieneutts
```

<!--
3. **Install Dependencies:**

```bash
pip install torch==2.8.0 torchaudio==2.8.0 --index-url https://download.pytorch.org/whl/cu128
pip install "transformers==4.57.6"   # pinned — most stable transformers for the GPU SDK
pip install vieneu
```
-->



## Bước 3. Chạy suy luận

### Chạy suy luận bằng tệp Python

Tạo một tệp có tên `vieneu_test.py`:

**Sử Dụng Cơ Bản**

```python
from vieneu import Vieneu

tts = Vieneu()

# Generate speech with default voice
audio = tts.infer(text="Xin chào, tôi là VieNeu.")
tts.save(audio, "output.wav")
```

**Nhân Bản Giọng Nói**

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

**Sử Dụng Giọng Đặt Sẵn**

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

**Phát Trực Tuyến**

```python
from vieneu import Vieneu

tts = Vieneu()

for audio_chunk in tts.infer_stream(text="Một đoạn văn dài..."):
    # Process each audio chunk as it's generated
    play_audio(audio_chunk)
```

**Xử Lý Hàng Loạt**

```python
from vieneu import Vieneu

tts = Vieneu()

texts = ["Câu một.", "Câu hai.", "Câu ba."]
audios = tts.infer_batch(texts)

for i, audio in enumerate(audios):
    tts.save(audio, f"output_{i}.wav")
```

Chạy tập lệnh để chuyển đổi văn bản thành giọng nói:

```bash
python vieneu_test.py
```

<!-- Kết quả sẽ là tệp âm thanh `welcome.wav` -->

Kết quả đầu ra của "Sử Dụng Cơ Bản" sẽ là tệp âm thanh `output.wav`  
Kết quả đầu ra của "Nhân Bản Giọng Nói" sẽ là tệp âm thanh `cloned.wav`  
Kết quả đầu ra của "Xử Lý Hàng Loạt" sẽ là các tệp âm thanh `output_{i}.wav`  

Kết quả của việc "Sử Dụng Giọng Đặt Sẵn" sẽ là tệp âm thanh tương ứng với từng giọng đọc. 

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


### Giao Diện Web

Cách nhanh nhất để thử VieNeu-TTS:

```bash
vieneu-web
```

Mở [http://127.0.0.1:7860](http://127.0.0.1:7860) -> nhập văn bản, chọn giọng nói, nhấn tạo.