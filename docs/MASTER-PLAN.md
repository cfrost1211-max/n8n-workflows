# ⚡ ZED x CHARMAINE — Automated Content Empire
## Master Business Plan

**Hardware:**
- **Dell G7700** — Gaming laptop, likely RTX 4060/4070, 16-32GB RAM → **AI POWERHOUSE** (image gen, ComfyUI, local LLMs)
- **HP EliteBook 840** — Business laptop, integrated graphics → **AUTOMATION HUB** (n8n, web scraping, text gen, scheduling)

---

## 🏗️ ARCHITECTURE OVERVIEW

```
┌─────────────────────┐     ┌──────────────────────┐
│   DELL G7700        │     │   HP ELITEBOOK 840   │
│   "The Factory"     │     │   "The Brain"        │
│                     │     │                      │
│ • ComfyUI (images)  │     │ • n8n (orchestrator) │
│ • Stable Diffusion  │     │ • Ollama (text LLMs) │
│ • Whisper (STT)     │     │ • Bark/Piper (TTS)   │
│ • Video gen         │     │ • Web scrapers        │
│ • GPU-heavy tasks   │◄───►│ • Scheduling/cron     │
│                     │     │ • File management     │
│                     │     │ • API orchestration   │
└─────────────────────┘     └──────────────────────┘
         │                           │
         └─────────┬─────────────────┘
                   ▼
         ┌─────────────────┐
         │  OUTPUT PIPELINE │
         │                 │
         │ • POD (Printful)│
         │ • Gumroad/Etsy  │
         │ • Social Media  │
         │ • Websites      │
         └─────────────────┘
```

---

## 📊 BUSINESS STREAMS (Priority Order)

### Stream 1: Print-on-Demand Products (Fastest to Money)
**Products:** Coloring books, puzzle books, learning books, journals, planners
**Pipeline:** Gemini prompt → n8n → ComfyUI → PDF assembly → POD upload

### Stream 2: AI Influencer Accounts
**Platforms:** Instagram, TikTok, YouTube Shorts
**Pipeline:** Character design → daily content gen → caption gen → scheduled posting

### Stream 3: Digital Products (Etsy/Gumroad)
**Products:** Templates, printables, educational resources, prompt packs
**Pipeline:** Template design → automated variations → listing creation

### Stream 4: Personalized Products Shop
**Pipeline:** Customer order → template + input → Canva/ComfyUI render → approval → POD fulfillment

### Stream 5: Niche Websites (SEO + Affiliate)
**Products:** Content sites with affiliate links, ad revenue
**Pipeline:** Keyword research → AI content → auto-publish → monetize

---

## 🆓 FREE RESOURCE STACK

### AI Models & APIs (Free Tiers)
| Service | Free Tier | Use For |
|---------|-----------|---------|
| **Google Gemini API** | 60 req/min, 1500/day (Flash) | Prompt generation, text content, book outlines |
| **Groq API** | 14,400 req/day (Llama 3) | Fast text gen, captions, descriptions |
| **Together AI** | $5 free credit | Image prompts, text tasks |
| **Hugging Face** | Free inference API | Backup image gen, text models |
| **Cloudflare Workers AI** | 10,000 neurons/day free | Text gen, translation |
| **Mistral API** | Free tier available | Text generation |
| **OpenRouter** | Some free models | Fallback text gen |

### Local Models (Your Hardware)
| Tool | Install On | Purpose |
|------|-----------|---------|
| **ComfyUI** | Dell G7700 | Image generation (SDXL, Flux) |
| **Ollama** | HP 840 | Local LLMs (Llama 3, Mistral, Phi) |
| **Stable Diffusion WebUI** | Dell G7700 | Backup image gen |
| **Whisper.cpp** | Either | Speech-to-text |
| **Bark / Piper** | Dell G7700 | Text-to-speech for videos |
| **FFmpeg** | Both | Video/audio processing |

### Platforms (Free)
| Platform | Use |
|----------|-----|
| **n8n** (self-hosted) | Workflow automation |
| **Cloudflare Pages** | Free website hosting |
| **GitHub Pages** | Free website hosting |
| **Printful** | POD (no upfront cost) |
| **Etsy** | Marketplace ($0.20/listing) |
| **Gumroad** | Digital product sales |
| **Buffer (free)** | Social media scheduling (3 channels) |
| **Canva (free)** | Design templates |
| **GIMP** | Image editing |
| **Inkscape** | Vector graphics |
| **Calibre** | eBook creation |
| **Scribus** | PDF/book layout |

---

## 🔧 SETUP GUIDE

### Phase 0: Foundation (Day 1)

#### On BOTH machines:
```bash
# Install Python 3.11+
# Install Node.js 20+
# Install Git
# Install Docker Desktop (for n8n)
```

#### On HP EliteBook 840 ("The Brain"):
```bash
# Install n8n via Docker
docker run -d --name n8n \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  n8nio/n8n

# Install Ollama
# Download from ollama.com
ollama pull llama3.1:8b
ollama pull mistral:7b
ollama pull phi3:mini

# Install Piper TTS
pip install piper-tts
```

#### On Dell G7700 ("The Factory"):
```bash
# Install ComfyUI
git clone https://github.com/comfyanonymous/ComfyUI.git
cd ComfyUI
pip install -r requirements.txt

# Download models:
# - SDXL 1.0 base (for general images)
# - DreamShaper XL (for artistic/coloring book style)
# - Juggernaut XL (for photorealistic AI influencers)
# - Flux.1 dev (if VRAM allows)

# Install ComfyUI Manager (for easy node installation)
cd custom_nodes
git clone https://github.com/ltdrdata/ComfyUI-Manager.git

# Install Whisper
pip install openai-whisper

# Install Bark
pip install git+https://github.com/suno-ai/bark.git
```

### Phase 1: n8n Workflows (Day 1-2)

See `n8n-workflows/` folder for importable JSON workflows:
1. `coloring-book-pipeline.json`
2. `ai-influencer-daily.json`
3. `puzzle-book-generator.json`
4. `learning-book-pipeline.json`
5. `social-media-scheduler.json`
6. `product-personalization.json`
7. `daily-task-sheet.json`

### Phase 2: Content Production (Day 2-3)
- Generate first coloring book (30 pages)
- Create AI influencer character
- Build first puzzle book
- Set up Etsy/Gumroad listings

### Phase 3: Automation (Day 3-5)
- Connect all pipelines
- Set up daily cron jobs
- Test end-to-end flows
- Launch social media accounts

### Phase 4: Scale (Week 2+)
- Add more product lines
- Grow AI influencer following
- Optimize based on sales data
- Add personalized product shop

---

## 💰 REVENUE PROJECTIONS (Conservative)

| Stream | Month 1 | Month 3 | Month 6 |
|--------|---------|---------|---------|
| POD Books | £50-200 | £300-800 | £1000-3000 |
| Digital Products | £100-400 | £500-1500 | £2000-5000 |
| AI Influencer | £0 | £100-500 | £500-2000 |
| Personalized Shop | £0 | £200-600 | £1000-3000 |
| Niche Websites | £0 | £50-200 | £500-2000 |
| **TOTAL** | **£150-600** | **£1150-3600** | **£5000-15000** |

---

## 📋 DAILY OPERATIONS SHEET

Each morning, n8n generates a task sheet at `C:\ZedFactory\daily\YYYY-MM-DD.md`:

```
## Today's Production Queue
- [ ] Review 10 coloring book pages (auto-generated overnight)
- [ ] Approve AI influencer posts (3 posts queued)
- [ ] Check new orders (personalized products)
- [ ] Review and publish 2 blog posts
- [ ] Check Etsy/Gumroad analytics

## Assets Ready for Review
📁 C:\ZedFactory\output\coloring-pages\pending\
📁 C:\ZedFactory\output\social-posts\pending\
📁 C:\ZedFactory\output\blog-posts\pending\

## Auto-Published (no action needed)
- Scheduled social posts: ✅
- Website updates: ✅
- Email newsletters: ✅
```

---

## 🗂️ FOLDER STRUCTURE (Both Machines)

```
C:\ZedFactory\
├── n8n-data\           # n8n persistent data
├── models\             # AI models (ComfyUI, Ollama)
├── templates\          # Product templates
│   ├── coloring-books\
│   ├── puzzle-books\
│   ├── learning-books\
│   └── social-media\
├── output\             # Generated content
│   ├── pending\        # Awaiting your review
│   ├── approved\       # Ready to publish/upload
│   └── published\      # Already live
├── workflows\          # n8n workflow backups
├── websites\           # Site source files
├── daily\              # Daily task sheets
└── assets\             # Shared assets (fonts, logos, etc.)
```

---

## Next Steps
See individual business stream docs in this folder for detailed workflows.
