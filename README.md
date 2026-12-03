# A-Share Theme Tracker (`hot-theme`)

> **AI-powered industry chain research workbench for China A-share thematic investing** — built with Streamlit, SQLite, AKShare, PyVis interactive knowledge graphs, and a 300-test offline suite.

[![CI](https://github.com/Bruceqiu67/hot-theme/actions/workflows/ci.yml/badge.svg)](https://github.com/Bruceqiu67/hot-theme/actions/workflows/ci.yml)
[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.36+-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Tests](https://img.shields.io/badge/Offline%20Tests-300%20Passed-brightgreen)](#running-tests)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

面向题材投研与产业链分析的全栈 Python 数据工作台（48 个模块 / 17,000+ LOC）。将热点资讯采集、多源搜索自动降级、两阶段 LLM 产业链拆解与个股核验、Serenity 四维题材评级以及交互式产业链图谱整合在 Bloomberg 暗色终端风格界面中。

---

## System Architecture

```mermaid
flowchart TB
    subgraph UI["Presentation Layer (Streamlit + Bloomberg Dark Theme)"]
        APP["app.py\n(4-Group Navigation & Onboarding)"]
        VIEWS["views/ (10 Interactive Pages)\nHot Topics · Drafts · Graph · Compare · Backtest"]
        GRAPH["PyVis + Tom-Select\n(Interactive Industry Chain Graph)"]
    end

    subgraph Tasks["Async Workflow & Task Layer"]
        TM["tasks/task_manager.py\n(Background Jobs & Watchlist)"]
        OB["tasks/onboarding.py & report_generator.py"]
    end

    subgraph Core["Core Engine (12 Modular Services)"]
        NEWS["fetch_news.py & search_providers.py\n(Bing / DDGS Fallback + Heat Scoring)"]
        MKT["market_data.py\n(AKShare Market & Financial Data)"]
        AI["ai_client.py + ai_prompts.py + ai_validators.py\n(JSON Repair, Schema Validation, Fernet Key Vault)"]
        VER["stock_verifier.py & serenity_analyzer.py\n(Dual-Stage Verification & 4D Scoring)"]
        OBS["data_freshness.py & token_monitor.py\n(Health Dashboard & Cost Telemetry)"]
    end

    subgraph Storage["Local Persistence & Security"]
        DB[("SQLite\ndata/theme_tracker.db")]
        KEY[("Fernet Encrypted Vault\ndata/api_config.json + ~/.marvis_key")]
    end

    APP --> VIEWS --> GRAPH
    VIEWS --> TM --> AI
    VIEWS --> OB
    NEWS & MKT --> VER
    AI --> VER
    AI --> OBS
    VER --> DB
    AI --> KEY
    DB --> VIEWS
```

---

## Key Engineering Highlights

- **Serenity 四维分析框架 (`core/serenity_analyzer.py`)**：从热度（Hype）、持续性（Durability）、产业链深度（Depth）、个股映射精度（Mapping）四个维度评估题材质量，替代单一热度排序。
- **两阶段 AI 草稿工作台 (`views/analysis_draft.py`)**：将「产业链环节拆解」与「个股映射」解耦，配合截断 JSON 自动修复与结构化校验（`core/ai_validators.py`），支持逐节点编辑审核后入库，避免脏数据污染主库。
- **个股双阶段自动核验 (`core/stock_verifier.py`)**：结合多源搜索反查（Bing 优先 / DDGS 自动降级）与 AKShare 财报/行情数据校验，显著降低 LLM 幻觉率与待核验字段比例。
- **本地凭据安全加密 (`core/ai_client.py`)**：使用 `cryptography.fernet` 对称加密存储 `data/api_config.json`，密钥隔离存于用户目录 `.marvis_key`，并支持旧版明文配置自动加密迁移。
- **可观测性与数据治理**：内置数据新鲜度健康评分（`core/data_freshness.py`）与 LLM Token 消耗/费用埋点监控（`core/token_monitor.py`）。
- **高密度暗色终端 UI (`ui_components.py`)**：Bloomberg Terminal 暗色风格 + PyVis 交互式产业链图谱 + 多题材横向对比视图 + 后台任务状态指示。

---

## Quick Start

```bash
# 1. Clone repository & create virtual environment
git clone https://github.com/Bruceqiu67/hot-theme.git
cd hot-theme
python -m venv .venv

# 2. Activate virtual environment & install dependencies
.venv\Scripts\Activate.ps1    # Windows (PowerShell)
source .venv/bin/activate     # macOS / Linux
pip install -r requirements.txt

# 3. Launch Streamlit workbench
streamlit run app.py          # Cross-platform CLI
# Or on Windows, double-click: 启动.bat
```

Open `http://localhost:8501` in your browser. First-time launch provides a guided onboarding flow: welcome → API key setup (Fernet encrypted locally) → sample dataset import (AI computing, low-altitude economy, humanoid robots).

---

## Running Tests

项目包含 **300 个离线单元与集成测试**（Mock 外部 LLM 与网络请求，无需 API Key 即可快速验证核心数据层、校验器、四维分析与 UI 组件）：

```bash
# Run offline unit & integration tests (same as GitHub Actions CI)
pytest tests/ \
  --ignore=tests/test_real_api.py \
  --ignore=tests/run_integration_test.py \
  --ignore=tests/test_prompts_direct.py \
  -v

# (Optional) Run live LLM API integration checks (requires DEEPSEEK_API_KEY)
export DEEPSEEK_API_KEY="your-key"
python tests/run_integration_test.py
```

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Python 3.11+ |
| UI & Visualization | Streamlit, PyVis (`vis-network`), Tom-Select |
| Storage & Data | SQLite, pandas |
| AI & Validation | OpenAI-compatible API (DeepSeek / OpenAI), Structured JSON Repair |
| Search & Market Data | Bing / `ddgs` fallback, `akshare` |
| Security & Testing | `cryptography` (Fernet), `pytest` (300 offline tests) |

---

## Project Structure

```text
hot-theme/
├── app.py                        # Streamlit entry point & navigation
├── config.py                     # Global paths, logging, search provider order
├── ui_components.py              # Shared Bloomberg dark theme & badges
├── 启动.bat                       # Windows one-click launcher (UTF-8 / v1.0)
├── requirements.txt              # Python dependencies
├── LICENSE                       # MIT License
├── .github/workflows/ci.yml      # GitHub Actions CI (300 offline tests)
├── core/                         # 12 core business & data modules
│   ├── ai_client.py              # LLM calls, Fernet encrypted config, retry
│   ├── ai_prompts.py             # Structured prompt templates
│   ├── ai_validators.py          # Truncated JSON repair & schema validators
│   ├── database.py               # SQLite schema, migrations, import/export
│   ├── fetch_news.py             # News scraping, dedup, heat scoring
│   ├── search_providers.py       # Multi-engine search fallback (Bing / DDGS)
│   ├── market_data.py            # AKShare quotes & financial indicators
│   ├── stock_verifier.py         # Dual-stage verification (search + financials)
│   ├── data_freshness.py         # Freshness scoring & staleness alerts
│   ├── token_monitor.py          # API token usage & cost telemetry
│   ├── serenity_analyzer.py      # Serenity 4D thematic scoring engine
│   └── constants.py              # Shared constants
├── views/                        # 10 Streamlit views (list, tree, compare, drafts, backtest...)
├── tasks/                        # Background task manager, onboarding, watchlist, reports
├── tests/                        # 300 offline tests + optional live API test scripts
├── data/                         # Sample CSV seed (runtime DB & keys are .gitignored)
└── lib/                          # Vendored offline frontend assets (vis-network, tom-select)
```

---

## Local Data & Security

The following runtime artifacts are strictly `.gitignored` and never committed:

| File | Purpose / Sensitivity |
|------|-----------------------|
| `data/*.db` | Local SQLite research database |
| `data/api_config.json` | Fernet-encrypted API configuration |
| `~/.marvis_key` | Local symmetric encryption key |
| `data/hot_topics.json` | Local session cache |
| `.streamlit/secrets.toml` | Local Streamlit secrets |

All research data stays locally on your machine with zero telemetry.

---

## License & Disclaimer

Released under the [MIT License](LICENSE) (Copyright © 2026 Bruce Qiu).

本项目仅用于 A 股产业链数据整理与技术研究演示，不构成任何投资建议。
