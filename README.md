# ⚡ n8n Workflow Collection

Automated content creation and business pipelines using n8n, ComfyUI, and free-tier APIs.

## 🏗️ Architecture

```
┌─────────────────────┐     ┌──────────────────────┐
│   DELL G7700        │     │   HP ELITEBOOK 840   │
│   "The Factory"     │     │   "The Brain"        │
│                     │     │                      │
│ • ComfyUI (images)  │     │ • n8n (orchestrator) │
│ • Stable Diffusion  │     │ • Ollama (text LLMs) │
│ • GPU-heavy tasks   │◄───►│ • Web scrapers        │
│                     │     │ • Scheduling/cron     │
└─────────────────────┘     └──────────────────────┘
```

## 📂 Workflows

| Workflow | Description | Free Tier? |
|----------|------------|-----------|
| `ai-influencer-daily.json` | Daily AI influencer content generation pipeline | ✅ |
| `coloring-book-pipeline.json` | Automated coloring book page creation via ComfyUI | ✅ |
| `daily-task-sheet.json` | Daily task automation and scheduling | ✅ |
| `puzzle-book-generator.json` | Automated puzzle book content generation | ✅ |

## 🆓 Free Tier API Strategy

All workflows are designed to run on **free tiers only**:

| Service | Free Tier | Used For |
|---------|-----------|----------|
| **n8n** | Self-hosted (unlimited) | Workflow orchestration |
| **ComfyUI** | Local (unlimited) | Image generation |
| **Ollama** | Local (unlimited) | Text generation |
| **Gemini API** | 60 req/min free | Prompts, content ideas |
| **Cloudflare Workers** | 100K req/day | API routing, webhooks |
| **GitHub Pages** | Unlimited | Hosting landing pages |
| **Telegram Bot API** | Unlimited | Notifications |

### API Rate Limits Reference

| API | Rate Limit | Daily Limit | Strategy |
|-----|-----------|-------------|----------|
| Gemini 1.5 Flash | 60/min | 1,500/day | Batch requests, cache results |
| Gemini 1.5 Pro | 2/min | 50/day | Reserve for complex tasks |
| ComfyUI (local) | ~2-5 img/min | Unlimited | Queue management |
| Ollama (local) | Depends on RAM | Unlimited | Model swapping |

## 🖥️ Setup

### Dell G7700 ("The Factory")
See [`setup-scripts/SETUP-DELL-G7700.md`](setup-scripts/SETUP-DELL-G7700.md) for full GPU workstation setup.

### HP EliteBook 840 ("The Brain")

```bash
# Install n8n
npm install n8n -g

# Install Ollama
curl -fsSL https://ollama.com/install.sh | sh
ollama pull llama3.1:8b
ollama pull mistral:7b

# Start n8n
n8n start --tunnel

# Import workflows
# In n8n UI: Settings → Import → select JSON files from /workflows/
```

### Quick Start
1. Set up both machines on same network
2. Install ComfyUI on Dell G7700 (see setup script)
3. Install n8n + Ollama on HP 840
4. Import workflow JSONs into n8n
5. Configure webhook URLs between machines
6. Run test workflow

## 📖 Documentation

- [`docs/MASTER-PLAN.md`](docs/MASTER-PLAN.md) — Full business architecture and content strategy
- [`docs/original-readme.md`](docs/original-readme.md) — Original workflow notes

## 📊 Content Output Targets

| Stream | Daily Output | Monthly |
|--------|-------------|---------|
| Coloring book pages | 10-20 pages | 300-600 |
| AI influencer posts | 2-3 posts | 60-90 |
| Puzzle content | 5-10 puzzles | 150-300 |
| Blog/SEO articles | 1-2 articles | 30-60 |

---

*Part of the ZedFactory automation suite — Built by Zed & Charmaine*
