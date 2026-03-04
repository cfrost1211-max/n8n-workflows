# 🖥️ Dell G7700 Setup Guide — "The Factory"

This machine handles all GPU-heavy tasks: image generation, video, TTS.

## Prerequisites
- Windows 10/11
- NVIDIA GPU drivers (latest from nvidia.com)
- Python 3.11+ (python.org → Add to PATH during install)
- Git (git-scm.com)
- 7-Zip for extracting models

## Step 1: Create Workspace
```powershell
mkdir C:\ZedFactory
mkdir C:\ZedFactory\models
mkdir C:\ZedFactory\output
mkdir C:\ZedFactory\output\coloring-pages\pending
mkdir C:\ZedFactory\output\coloring-pages\approved
mkdir C:\ZedFactory\output\social-posts\pending
mkdir C:\ZedFactory\output\social-posts\approved
mkdir C:\ZedFactory\output\puzzles\pending
mkdir C:\ZedFactory\output\learning\pending
mkdir C:\ZedFactory\output\blog-posts\pending
mkdir C:\ZedFactory\templates
mkdir C:\ZedFactory\daily
```

## Step 2: Install ComfyUI
```powershell
cd C:\ZedFactory
git clone https://github.com/comfyanonymous/ComfyUI.git
cd ComfyUI

# Create virtual environment
python -m venv venv
.\venv\Scripts\activate

# Install PyTorch with CUDA
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121

# Install ComfyUI requirements
pip install -r requirements.txt

# Install ComfyUI Manager
cd custom_nodes
git clone https://github.com/ltdrdata/ComfyUI-Manager.git
cd ..
```

## Step 3: Download Models

### For Coloring Books (Line Art)
Download to `C:\ZedFactory\ComfyUI\models\checkpoints\`:
- **DreamShaper XL** — https://civitai.com/models/112902/dreamshaper-xl
  - Best for artistic, illustrative coloring book pages

### For AI Influencers (Photorealistic)
- **Juggernaut XL v9** — https://civitai.com/models/133005/juggernaut-xl
  - Best photorealistic faces and scenes

### For General Use
- **SDXL Base 1.0** — https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0
  - Good all-rounder

### Optional (if VRAM ≥ 12GB)
- **Flux.1 Dev** — https://huggingface.co/black-forest-labs/FLUX.1-dev
  - Latest gen, incredible quality

## Step 4: Install Whisper (Speech-to-Text)
```powershell
cd C:\ZedFactory
python -m venv whisper-env
.\whisper-env\Scripts\activate
pip install openai-whisper
```

## Step 5: Install Bark (Text-to-Speech)
```powershell
cd C:\ZedFactory
python -m venv bark-env
.\bark-env\Scripts\activate
pip install git+https://github.com/suno-ai/bark.git
```

## Step 6: Install Piper TTS (Lighter Alternative)
```powershell
pip install piper-tts
# Download voice models from: https://github.com/rhasspy/piper/releases
```

## Step 7: Enable Network Access
ComfyUI needs to be accessible from the HP EliteBook (where n8n runs).

```powershell
# Start ComfyUI with network access
cd C:\ZedFactory\ComfyUI
.\venv\Scripts\activate
python main.py --listen 0.0.0.0 --port 8188
```

Then in Windows Firewall:
1. Control Panel → Windows Defender Firewall → Advanced Settings
2. Inbound Rules → New Rule → Port → TCP 8188 → Allow

Note your Dell's IP: `ipconfig` → look for IPv4 address (e.g., 192.168.1.50)

## Step 8: Create Startup Script
Save as `C:\ZedFactory\start-factory.bat`:
```batch
@echo off
echo Starting ZedFactory on Dell G7700...
echo.

echo [1/1] Starting ComfyUI...
cd C:\ZedFactory\ComfyUI
start "ComfyUI" cmd /k ".\venv\Scripts\activate && python main.py --listen 0.0.0.0 --port 8188"

echo.
echo ✅ Factory is running!
echo ComfyUI: http://localhost:8188
echo.
pause
```

## Step 9: Auto-Start on Boot (Optional)
1. Press Win+R → `shell:startup`
2. Create shortcut to `C:\ZedFactory\start-factory.bat`

---

## GPU Memory Guide
| GPU VRAM | What You Can Run |
|----------|-----------------|
| 6GB | SDXL (slow), SD 1.5 models |
| 8GB | SDXL comfortably, some Flux |
| 12GB+ | Everything including Flux.1 |
| 16GB+ | Multiple models simultaneously |

Check your VRAM: Open Task Manager → Performance → GPU → Dedicated GPU Memory
