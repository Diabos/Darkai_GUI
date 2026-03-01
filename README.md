# DarkAI -- Dark Web Intelligence Platform

> **AI-powered dark web crawler with Gemini + HuggingFace classification, real-time threat detection, data leak scanning, keyword monitoring, link graph mapping, and a live web dashboard.**

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED)
![License](https://img.shields.io/badge/License-MIT-green)
![Tor](https://img.shields.io/badge/Network-Tor-7D4698)
![Gemini](https://img.shields.io/badge/AI-Gemini%202.0%20Flash-4285F4)

---

## What Makes DarkAI Unique

No open-source tool combines **all** of these in one package:

| Feature | DarkAI | Others |
|---------|--------|--------|
| Dual AI classification (Gemini + local NLP fallback) | Yes | No |
| Automated data leak detection (emails, cards, crypto) | Yes | No |
| Real-time web dashboard with charts | Yes | No |
| Interactive link graph visualization | Yes | No |
| Keyword monitoring with alerts | Yes | No |
| Discord / Slack / Email alerts | Yes | Partial |
| Site change detection | Yes | No |
| Fingerprint avoidance (UA rotation, random delays) | Yes | No |
| Anti-dead-state algorithm | Yes | No |
| Full REST API with JSON/CSV export | Yes | No |
| Screenshot evidence archive | Yes | Partial |
| Purge all data from dashboard | Yes | No |
| One-command Docker deployment | Yes | Yes |

---

## Architecture

```
+------------------------------------------------------------------+
|                        DOCKER COMPOSE                            |
|                                                                  |
|  +--------------+     SOCKS5      +--------------------------+   |
|  |  Tor Service  |<-------------->|       Sentinel-AI         |   |
|  |  (port 9050)  |                |                           |   |
|  +--------------+                |  +-------------------+    |   |
|                                   |  |  Crawl Engine      |    |   |
|                                   |  |  Selenium+Chrome   |    |   |
|                                   |  +---------+---------+    |   |
|                                   |            |               |   |
|                                   |  +---------v---------+    |   |
|                                   |  |  AI Pipeline       |    |   |
|                                   |  |  1. Gemini 2.0     |    |   |
|                                   |  |     Flash (API)    |    |   |
|                                   |  |  2. DistilBART     |    |   |
|                                   |  |     (local NLP)    |    |   |
|                                   |  |  3. EasyOCR        |    |   |
|                                   |  +---------+---------+    |   |
|                                   |            |               |   |
|                                   |  +---------v---------+    |   |
|                                   |  |  Feature Engines   |    |   |
|                                   |  |  * Leak Detector   |    |   |
|                                   |  |  * Keyword Monitor |    |   |
|                                   |  |  * Change Detect   |    |   |
|                                   |  |  * Alert System    |    |   |
|                                   |  +---------+---------+    |   |
|                                   |            |               |   |
|  +----------------+              |  +---------v---------+    |   |
|  |  Web Dashboard  |<------------|  |  SQLite + Flask    |    |   |
|  |  localhost:5000 |  REST API    |  |  API (9 tables)    |    |   |
|  +----------------+              |  +-------------------+    |   |
|                                   +--------------------------+   |
|  +----------------+                                              |
|  |  Alert Channels |  Discord / Slack / Email                    |
|  +----------------+                                              |
+------------------------------------------------------------------+
```

---

## Features

### Dual AI Classification
- **Google Gemini 2.0 Flash** -- primary classifier via API (fast, accurate)
- **HuggingFace DistilBART** -- automatic local fallback when Gemini is unavailable
- **18 categories** -- 10 threat types + 8 safe categories
- **Zero-shot NLP** -- classifies content without domain-specific training
- **EasyOCR** -- extracts text from page screenshots before classification

### Intelligent Crawling
- **Chain crawling** -- follows cross-domain `.onion` links automatically
- **Unlimited mode** -- `MAX_DEPTH=0` and `MAX_SITES=0` for continuous crawling
- **Queue-based** -- submit URLs via dashboard, no seed URL required
- **Anti-dead-state** -- per-URL retry cap, consecutive failure breaker, idle detection
- **Fingerprint avoidance** -- rotates user-agents, randomized delays, WebRTC disabled

### Data Leak Detection
- Emails, credit cards (Visa/MC/Amex/Discover with Luhn validation)
- Cryptocurrency wallets (BTC, ETH, XMR)
- Phone numbers, Social Security Numbers
- Password hashes (MD5, SHA-1, SHA-256, bcrypt)
- IPv4 addresses, API keys/tokens (Stripe, AWS, GitHub, Slack, Google, OpenAI, etc.)

### Keyword Monitoring
- Add keywords via dashboard or API
- Real-time scanning with context snippets
- Alerts on match with surrounding text

### Link Graph
- Interactive network visualization (vis.js)
- Directed graph showing crawl paths
- Color-coded: green = safe, red = threat, gray = unscanned
- Incoming/outgoing link analysis per site

### Web Dashboard (Shadow Aura Theme)
- **Real-time overview** -- live stats, category charts, scan timeline
- **Threat intelligence** -- threat grid with confidence scores
- **Data leak browser** -- filterable leak table with type badges
- **Full-text search** -- search across URLs, page content, and leaks
- **Site detail modal** -- screenshot, links, leaks, keywords per page
- **URL submission** -- add scan targets directly from the dashboard
- **Export** -- JSON and CSV download
- **Purge all data** -- one-click wipe with double confirmation

### Alert System
- **Discord** -- rich embeds with color-coded threat levels
- **Slack** -- formatted blocks with context
- **Email** -- HTML-styled alerts via SMTP
- Rate limiting to prevent spam
- Alert types: threat, leak, keyword match, content change

### Analytics
- Category distribution (doughnut chart)
- Scan timeline (line chart)
- Threat timeline (bar chart)
- Leak type breakdown (polar area chart)
- Top linked pages ranking
- Scan session history

---

## Quick Start

```bash
# Clone the repo
git clone https://github.com/Diabos/Darkai_GUI.git
cd Darkai_GUI

# (Optional) Set your Gemini API key for AI-powered classification
cp .env.example .env
# Edit .env and add your GEMINI_API_KEY

# Build and start
docker compose up --build -d

# Open the dashboard
# http://localhost:5000

# View crawler logs
docker compose logs -f sentinel-ai

# Stop
docker compose down
```

> **No Gemini key?** DarkAI works without it -- classification falls back to the local HuggingFace DistilBART model automatically.

---

## Configuration

All settings via environment variables in `docker-compose.yml`:

### Core Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `SEED_URL` | *(empty)* | Starting URL (leave empty to use dashboard submission) |
| `GEMINI_API_KEY` | *(empty)* | Google Gemini API key (optional, falls back to local model) |
| `MAX_DEPTH` | `0` | Max link depth (0 = unlimited) |
| `MAX_SITES` | `0` | Max sites to scan (0 = unlimited) |
| `CRAWL_DELAY` | `5` | Seconds between requests |
| `MIN_CONFIDENCE` | `0.20` | AI classification threshold |
| `MAX_RETRIES` | `2` | Per-URL retry cap |
| `MAX_CONSEC_FAIL` | `10` | Abort after N consecutive failures |

### Feature Toggles

| Variable | Default | Description |
|----------|---------|-------------|
| `ENABLE_LEAK_DETECTION` | `true` | Scan pages for data leaks |
| `ENABLE_KEYWORD_MONITOR` | `true` | Monitor pages for keywords |
| `ENABLE_CHANGE_DETECTION` | `true` | Detect content changes |
| `ENABLE_FINGERPRINT_ROTATION` | `true` | Rotate user-agents + random delays |
| `ENABLE_API` | `true` | Run web dashboard |
| `API_PORT` | `5000` | Dashboard port |

### Alert Channels (Optional)

Set these in `.env` or uncomment in `docker-compose.yml`:

| Variable | Description |
|----------|-------------|
| `DISCORD_WEBHOOK` | Discord webhook URL |
| `SLACK_WEBHOOK` | Slack incoming webhook URL |
| `SMTP_HOST` | SMTP server (e.g., smtp.gmail.com) |
| `SMTP_PORT` | SMTP port (default: 587) |
| `SMTP_USER` | SMTP username |
| `SMTP_PASS` | SMTP password / app password |
| `ALERT_EMAIL_TO` | Recipient email address |

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/status` | Crawler status + live stats |
| GET | `/api/sites` | All scanned sites (filterable) |
| GET | `/api/sites/<url>` | Site detail + leaks + links |
| GET | `/api/threats` | Threat sites only |
| GET | `/api/leaks` | All detected data leaks |
| GET | `/api/keywords` | Keyword watchlist |
| POST | `/api/keywords` | Add keyword `{"keyword": "..."}` |
| DELETE | `/api/keywords/<id>` | Remove keyword |
| GET | `/api/keyword-hits` | Keyword match results |
| GET | `/api/link-graph` | Graph data (nodes + edges) |
| GET | `/api/stats` | Charts + analytics data |
| GET | `/api/search?q=` | Full-text search |
| POST | `/api/scan/submit` | Submit URL `{"url": "http://...onion"}` |
| POST | `/api/data/purge` | Purge all crawl data |
| GET | `/api/export/json` | Download full data as JSON |
| GET | `/api/export/csv` | Download sites as CSV |
| GET | `/api/screenshot/<hash>` | Page screenshot by hash |
| GET | `/api/screenshot-by-url?url=` | Page screenshot by URL |
| GET | `/api/sessions` | Scan session history |
| GET | `/api/alerts/config` | Alert channel status |
| GET | `/api/alerts/history` | Alert log |

---

## Project Structure

```
Darkai_GUI/
+-- docker-compose.yml          # Orchestration (Tor + Sentinel)
+-- .env.example                # Environment variable template
+-- README.md                   # This file
+-- MANUAL.md                   # Run manual and troubleshooting
+-- LICENSE                     # MIT License
+-- .gitignore
+-- data/                       # Runtime data (gitignored)
|   +-- .gitkeep
+-- sentinel/
    +-- Dockerfile              # Python 3.10 + Chromium + AI models
    +-- main.py                 # Crawler engine + Gemini AI integration
    +-- api.py                  # Flask REST API + web dashboard server
    +-- leak_detector.py        # Data leak regex engine (Luhn, etc.)
    +-- alerts.py               # Multi-channel alert system
    +-- requirements.txt        # Pinned dependencies
    +-- .dockerignore
    +-- data/                   # Mounted data volume (DB, screenshots)
    +-- templates/
    |   +-- index.html          # Dashboard SPA (Shadow Aura theme)
    +-- static/
        +-- css/
        |   +-- style.css       # Shadow Aura dark theme
        +-- js/
            +-- app.js          # Dashboard frontend logic
```

---

## Tech Stack

| Component | Technology |
|-----------|-----------|
| **AI (Primary)** | Google Gemini 2.0 Flash API |
| **AI (Fallback)** | HuggingFace DistilBART (zero-shot classification) |
| **OCR** | EasyOCR |
| **Crawler** | Selenium + headless Chromium |
| **Network** | Tor SOCKS5 proxy |
| **Leak Detection** | Custom regex engine with Luhn validation |
| **Database** | SQLite WAL mode (9 tables) |
| **API** | Flask (threaded, daemon) |
| **Dashboard** | Vanilla JS + Chart.js 4.4.1 + vis-network 9.1.6 |
| **Theme** | Shadow Aura (deep purple, glow effects) |
| **Alerts** | Discord / Slack webhooks + SMTP email |
| **Container** | Docker Compose (2 services) |

---

## AI Classification Pipeline

DarkAI uses a **dual-model approach** for maximum accuracy and availability:

1. **Gemini 2.0 Flash** (primary) -- sends page text + URL to Google's API, receives structured JSON with category and confidence score
2. **DistilBART** (fallback) -- local zero-shot classification model, activates automatically if Gemini is unavailable or fails

### Threat Categories (10)
Cryptocurrency Scam, Drug Market, Hacking Service, Phishing, Weapons Market, Human Trafficking, Counterfeit Documents, Ransomware, Stolen Data Market, Malware Distribution

### Safe Categories (8)
Safe Blog, Directory, Search Engine, News Site, Privacy Tool, Forum, Email Service, Whistleblower Platform

---

## Anti-Dead-State Design

| Mechanism | What it prevents |
|-----------|-----------------|
| Per-URL retry cap (MAX_RETRIES=2) | Infinite retry loops on broken pages |
| Consecutive failure breaker (MAX_CONSEC_FAIL=10) | Stuck crawling when Tor/network dies |
| Idle detection (IDLE_RETRIES=3) | Spinning forever on empty queue |
| Page timeout (60s) | Hanging on slow/dead pages |
| Browser crash recovery | Automatic restart on Selenium crash |
| Queue watcher (post-crawl) | Dashboard stays live, resumes on new URLs |
| Fingerprint rotation | Detection avoidance |
| Randomized delays | Traffic pattern obfuscation |

---

## Dashboard

The Shadow Aura themed dashboard includes 8 pages:

| Page | Description |
|------|-------------|
| **Overview** | Live stats, charts, top linked pages, URL submission |
| **Sites** | All scanned pages with filters (category, score, threat) |
| **Threats** | Threat grid with confidence scores |
| **Data Leaks** | Filterable leak table with type badges |
| **Keywords** | Watchlist management + match results |
| **Link Graph** | Interactive network visualization |
| **Search** | Full-text search across all data |
| **Alerts** | Channel status, URL submission, alert history, purge |

---

## Security

- Non-root Docker user (`appuser`)
- Path traversal protection on file-serving endpoints
- LIKE wildcard escaping on search queries
- URL scheme validation (http/https only)
- `.onion` domain enforcement on submissions
- SQLite WAL mode with read-only connections for API queries
- Healthcheck with fallback to DB ping
- All API keys loaded from environment variables (not hardcoded)

---

## Disclaimer

This tool is for **authorized security research and educational purposes only**. Accessing dark web content may violate laws in your jurisdiction. The authors are not responsible for misuse. Always obtain proper authorization before scanning any network or website.

---

## License

MIT License -- see [LICENSE](LICENSE)

---

**Created by Ansh Verma** -- [github.com/Diabos](https://github.com/Diabos)
