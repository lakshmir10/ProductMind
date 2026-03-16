# PM Research Assistant

Multi-agent strategic product analysis. 8 specialized agents. Framework-driven prompts. BYOK.

## What It Does

Give it a **product** and a **strategic question** → get a **consulting-grade deliverable** (one-pager, PRD, or strategy memo) with bottoms-up market sizing, competitive landscape, strategic fit, business model, customer journey, and adversarial validation.

## Pipeline

```
Brief Architect → ★ PM Review → Market Scanner → Competitive Intel → 
Strategic Fit → Business Designer → Experience Architect → 
Validator → Assembler → ★ PM Final Edit
```

★ = Human PM injects organizational context, corrects assumptions, shapes the output.

## Quick Start

```bash
# Install
pip install -r requirements.txt

# Configure (BYOK — bring your own keys)
cp .env.byok .env
# Add at least one LLM key. Cheapest: free Gemini key from aistudio.google.com

# Run CLI (3-agent MVP)
python pipeline.py "Uber" "New growth opportunities"

# Run CLI (full 8-agent pipeline)
python pipeline_full.py "Uber" "New growth opportunities" "strategy_memo"

# Run Streamlit UI
streamlit run app.py
```

## BYOK — Bring Your Own Key

You control the costs. The system auto-detects which provider you've configured and picks the cheapest available.

| Provider | Key to Set | Economy Cost/Run | Free Tier |
|----------|-----------|-----------------|-----------|
| **Google Gemini** | `GEMINI_API_KEY` | ~$0.05 | Yes — aistudio.google.com |
| **OpenAI** | `OPENAI_API_KEY` | ~$0.02 | No |
| **Anthropic** | `ANTHROPIC_API_KEY` | ~$0.38 | No |

Add `SERPER_API_KEY` for web search (2,500 free queries at serper.dev).

## Analysis Modes

| Mode | When to Use | Data Sources |
|------|-------------|-------------|
| **External** | Analyzing other companies (Uber, Notion, etc.) | Web search |
| **Internal** | Analyzing your own product | RAG from your docs |
| **Hybrid** | Your product vs. competitors | Web search + RAG |

## Internal Analysis (RAG)

```bash
# 1. Put your docs in a folder (PDF, DOCX, MD, TXT, CSV)
mkdir docs && cp your_files.* docs/

# 2. Ingest (one-time)
python tools/rag.py --ingest ./docs

# 3. Set mode in .env
ANALYSIS_MODE=internal
RAG_DOCS_FOLDER=./docs

# 4. Run
python pipeline_full.py "eAkte" "Where should we add AI capabilities?"
```

## Hosting

### Streamlit Community Cloud (Free)

1. Push this repo to GitHub
2. Go to share.streamlit.io → New app → point to your repo
3. Add secrets in Streamlit Cloud dashboard (Settings → Secrets):
   ```
   GEMINI_API_KEY = "your-key"
   SERPER_API_KEY = "your-key"
   ```
4. Deploy

### Local

```bash
streamlit run app.py
# Opens at localhost:8501
```

## Project Structure

```
pm-research-assistant/
├── app.py                    # Streamlit UI (production)
├── pipeline.py               # 3-agent MVP pipeline
├── pipeline_full.py          # Full 8-agent pipeline
├── requirements.txt
├── .env.byok                 # BYOK config template
├── .gitignore
├── .streamlit/config.toml    # Streamlit theme
├── config/
│   ├── __init__.py
│   └── settings.py           # BYOK auto-detection, models, frameworks
├── agents/
│   ├── brief_architect.py    # Scopes the research question
│   ├── market_scanner.py     # Bottoms-up market sizing
│   ├── competitive_intel.py  # Competitive landscape mapping
│   ├── strategic_fit.py      # Right-to-win assessment
│   ├── business_designer.py  # Business model + unit economics
│   ├── experience_architect.py # Customer journey + features
│   ├── validator.py          # Adversarial quality review
│   └── assembler.py          # Final deliverable assembly
└── tools/
    └── rag.py                # Document ingestion + search
```

## Frameworks (Configurable)

Each agent applies named consulting frameworks. Users select which lenses to apply.

| Agent | Default Frameworks | Optional |
|-------|-------------------|----------|
| Market Scanner | TAM/SAM/SOM, Rogers' Diffusion, Porter's Five Forces, Three Horizons | PESTEL, Gartner Hype Cycle, BCG Attractiveness |
| Competitive Intel | Three Rings, Blue Ocean Canvas, 7 Powers | Porter's Generic, Wardley Mapping, JTBD, Aggregation Theory |
| Strategic Fit | Playing to Win, VRIO, What Must Be True | Ansoff, Four Risks, DHM |
| Business Designer | BMC, Unit Economics, Value Chain | Lean Canvas, Platform Model |
| Experience Architect | JTBD+ODI, Kano, Service Blueprint | Hook Model, Fogg Behavior |
| Validator | Pyramid Principle, Pre-Mortem, Fermi | Outside View |

---

Built by Lakshmi · [System Design Doc](./docs/system_design_doc.md)
