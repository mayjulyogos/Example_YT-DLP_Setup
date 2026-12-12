# Workflow to Setup YT-DLP

<br>

## Install AV1 codec
* These following command lines are specifically written for Fedora Atomic
* You may change the packages name and package manager depends on the distro which you use

### AMD GPU
```bash
rpm-ostree install mesa-va-drivers-freeworld mesa-vulkan-drivers-freeworld
```
### Intel GPU
```bash
rpm-ostree install intel-media-driver
```
### NVIDIA GPU
```bash
rpm-ostree install nvidia-vaapi-driver
rpm-ostree install libva-utils
```

### Verification on Linux
```bash
# After rebooting:
vainfo | grep -i AV1
```

<br>

---

<br>

## Install FFmpeg

<br>

> ### Fedora Atomic
### 1. Enable RPM Fusion repositories (Required for full FFmpeg codecs)
```bash
sudo rpm-ostree install \
  https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm \
  https://mirrors.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm
```

<br>

### 2. Swap ffmpeg-free libraries with full ffmpeg AND layer all required packages in a single transaction
```bash
sudo rpm-ostree override remove \
  ffmpeg-free \
  libavcodec-free \
  libavdevice-free \
  libavfilter-free \
  libavformat-free \
  libavutil-free \
  libswresample-free \
  libswscale-free \
  --install ffmpeg \
  --install yt-dlp \
  --install nodejs \
  --install gstreamer1-plugins-ugly
```

<br>

### 3. Reboot to apply system image changes
```bash
systemctl reboot
```

<br>

---

<br>

> ### Fedora Workstation or Fedora Plasma Desktop

### 1. Enable RPM Fusion repositories
```bash
sudo dnf install -y https://download1.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm
sudo dnf install -y https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm
sudo dnf upgrade --refresh
```

<br>

### 2. Swap ffmpeg-free libraries with full ffmpeg AND layer all required packages in a single transaction
```bash
sudo dnf swap ffmpeg-free ffmpeg --allowerasing
sudo dnf install -y ffmpeg-devel --allowerasing
```

<br>

### 3. Install DENO via official script into user space (~/.deno)
```bash
curl -fsSL https://deno.land/install.sh | sh
```

<br>

### 4. Install YT-DLP
```bash
sudo dnf install -y yt-dlp
```

<br>

### Install Deno via official script into user space (~/.deno)
> Note: After installing `deno` restart your current terminal section to apply changes
```bash
curl -fsSL https://deno.land/install.sh | sh

# Verify Deno installation
deno --version
```

<br>

---

<br>

## Run yt-dlp commands
* Run your yt-dlp commands (These remain identical as the flags are universal)
* Replace this URL with the YouTube Video's URL which you would like to download
* Replace it from "https://www.youtube.com/watch?v=UvV74ex-02M" to "Your_YouTube_Videos_URL"

### Video and Audio download
```bash
yt-dlp -f "bestvideo+bestaudio/best" --merge-output-format mkv --ppa "Merger:-c:v copy -c:a pcm_s16le -ar 48000" "https://www.youtube.com/watch?v=1Vyzla9mx4g&t=3421s"
```

### Audio-only download
```bash
yt-dlp -f "bestaudio/best" -x --audio-format wav --ppa "ExtractAudio:-c:a pcm_s16le -ar 48000" "https://www.youtube.com/watch?v=1Vyzla9mx4g&t=3421s"
```

<br>

---

<br>

### Download Videos with lower quality which could be played on tv
```bash
yt-dlp --no-playlist -f "bv*[height<=1080][fps<=30]+ba/b[height<=1080][fps<=30]" --recode-video mp4 --postprocessor-args "ffmpeg:-c:v libx264 -preset fast -crf 22 -c:a aac -b:a 192k" https://www.youtube.com/watch?v=1Vyzla9mx4g&t=3421s
```

<br>

---

<br>

### FFMPEG Transcode
- CPU Transcode from `H264` to `AV1`
```bash
ffmpeg -i input.mp4 -c:v libsvtav1 -crf 24 -preset 6 -c:a pcm_s16le output.mkv
```

<br>

- Nvidia GPU Transcode from `H264` to `AV1`
```bash
ffmpeg -hwaccel cuda -hwaccel_output_format cuda -i Clash Royal.mp4 -c:v av1_nvenc -cq 24 -preset p6 -tune hq -rc vbr -b:v 0 -c:a pcm_s16le output.mkv
```

<br>

| Parameter | Applies To | Description & Recommended Value |
| :--- | :--- | :--- |
| `-i "filename"` | General | Specifies the **input file** to be transcoded. Always enclose filenames in quotes if they contain spaces. |
| `-c:v` | General | Sets the **video codec** (e.g., `libsvtav1` for CPU encoding or `av1_nvenc` for NVIDIA GPU hardware encoding). |
| `-crf` | CPU (`libsvtav1`) | **Constant Rate Factor**. Controls visual quality for CPU encoding. Lower numbers mean higher quality and larger files. **Recommended: 24** (sweet spot for visual transparency). |
| `-preset` | Both | Balances **encoding speed vs. compression efficiency**. For CPU (`libsvtav1`), `5` or `6` is balanced. For NVENC (`av1_nvenc`), `p6` or `p7` provides high quality. |
| `-cq` | GPU (`av1_nvenc`) | **Constant Quality**. The hardware equivalent of CRF for NVIDIA GPUs. **Recommended: 24** for visually lossless output. |
| `-hwaccel cuda` | GPU (`av1_nvenc`) | Enables **hardware-accelerated decoding** using NVIDIA CUDA, processing the input file directly on the GPU. |
| `-hwaccel_output_format cuda` | GPU (`av1_nvenc`) | Keeps decoded video frames directly in GPU memory (VRAM), avoiding slow CPU-to-GPU memory transfers. |
| `-tune hq` | GPU (`av1_nvenc`) | **Tunes** the NVIDIA encoder specifically for **High Quality**, optimizing quantization matrices for visual fidelity. |
| `-rc vbr` | GPU (`av1_nvenc`) | Sets the **Rate Control** mode to Variable Bitrate (VBR), allowing the encoder to fluctuate bitrate based on scene complexity. |
| `-b:v 0` | GPU (`av1_nvenc`) | Sets target video bitrate to `0` when using VBR/CQ mode, letting the `-cq` value entirely dictate the quality target without hard bitrate ceilings. |
| `-c:a pcm_s16le` | General | **PCM audio encoder**. Decodes the audio into uncompressed 16-bit signed PCM (Little Endian format). Use `pcm_s24le` if your source is 24-bit studio audio. |

<br>

---

<br>

## Troubleshoot
* If you reset your rpm-ostree layers you may found out these specific errors while trying to run the yt-dlp command lines
* `yt-dlp command not found`
* `ffmpeg is already layered`
```bash
# Solution
# Simply reinstall yt-dlp without any other packages
rpm-ostree install yt-dlp

# Explanation for this specific error
# Since the INSTALLATION COMMAND Line we used for installing ffmpeg and required packages started with installing ffmpeg first, the ffmpeg which is installed will force stop the executed services of the command line and return output errors
# By removing ffmpeg packages from the installation command line prevent us from causing the ffmpeg installed error
```  
