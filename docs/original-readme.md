# n8n Workflow Collection — ZedFactory

## Setup
1. Install n8n on HP EliteBook 840: `docker run -d --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n`
2. Open http://localhost:5678
3. Import each .json file via: Menu → Import from File
4. Configure credentials (see CREDENTIALS-SETUP.md)
5. Activate workflows

## Workflows Included
| # | File | Purpose | Schedule |
|---|------|---------|----------|
| 1 | coloring-book-pipeline.json | Generate coloring book pages | Every 2 hours |
| 2 | puzzle-book-generator.json | Create puzzle content | Every 3 hours |
| 3 | learning-book-pipeline.json | Educational content | Every 4 hours |
| 4 | ai-influencer-daily.json | Generate & schedule social posts | 3x daily |
| 5 | social-media-scheduler.json | Cross-platform posting | Hourly check |
| 6 | product-personalization.json | Handle custom orders via webhook | On demand |
| 7 | daily-task-sheet.json | Generate morning briefing | 7:00 AM daily |
| 8 | etsy-listing-creator.json | Auto-create Etsy listings | On demand |
| 9 | content-recycler.json | Repurpose content across platforms | Daily |

## Network Setup
Both machines must be on the same network. The HP 840 (n8n) calls the Dell G7700 (ComfyUI) via local IP.

In n8n, set environment variable:
```
COMFYUI_URL=http://<DELL_G7700_IP>:8188
```
