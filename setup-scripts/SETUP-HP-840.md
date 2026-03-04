# 🧠 HP EliteBook 840 Setup Guide — "The Brain"

Automation hub: n8n orchestration, local LLMs, web scraping, scheduling.

## Prerequisites
- Windows 10/11 or Ubuntu 22.04+
- 16GB+ RAM recommended
- Node.js 18+ (nodejs.org)
- Python 3.11+

## Step 1: Create Workspace
```bash
mkdir -p ~/ZedFactory/{workflows,output,logs,models}
```

## Step 2: Install n8n
```bash
# Option A: npm (recommended)
npm install n8n -g
n8n start --tunnel

# Option B: Docker
docker run -d --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n

# Access: http://localhost:5678
```

## Step 3: Install Ollama (Local LLMs)
```bash
# Linux
curl -fsSL https://ollama.com/install.sh | sh

# Windows: Download from ollama.com

# Pull models
ollama pull llama3.1:8b      # General text (4.7GB)
ollama pull mistral:7b        # Fast, good for content (4.1GB)
ollama pull codellama:7b      # Code generation (3.8GB)

# Verify
ollama list
```

## Step 4: Configure n8n → Dell G7700 Connection
```bash
# In n8n, set environment variables:
export COMFYUI_URL=http://<dell-ip>:8188
export OLLAMA_URL=http://localhost:11434

# Or add to ~/.n8n/.env
```

## Step 5: Import Workflows
1. Open n8n UI at http://localhost:5678
2. Go to Settings → Import from File
3. Import each JSON from `workflows/` folder
4. Update webhook URLs and API keys

## Step 6: Scheduling
```bash
# n8n handles scheduling via Cron nodes in workflows
# Default schedules:
# - AI Influencer: Daily 09:00
# - Coloring Book: Every 4 hours
# - Task Sheet: Daily 07:00
# - Puzzle Gen: Every 6 hours
```

## Networking
Both machines must be on the same local network.
- Dell G7700 ComfyUI: `http://192.168.x.x:8188`
- HP 840 n8n: `http://192.168.x.x:5678`
- HP 840 Ollama: `http://192.168.x.x:11434`

## Troubleshooting
- **n8n won't start**: Check Node.js version (`node -v` → 18+)
- **Ollama slow**: Reduce model size or close other apps
- **Can't reach Dell**: Check firewall, ensure ComfyUI started with `--listen 0.0.0.0`
