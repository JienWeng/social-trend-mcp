<p align="center"><img src="docs/banner.svg" alt="Social Trends MCP: public social feeds, PostgreSQL history and evidence reports for AI agents" width="100%"></p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.12-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.12">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL 16">
  <img src="https://img.shields.io/badge/MCP-stdio-D97706?style=flat-square" alt="MCP over stdio">
  <img src="https://img.shields.io/badge/status-local%20single--worker-lightgrey?style=flat-square" alt="Status: local single-worker service">
  <img src="https://img.shields.io/github/last-commit/JienWeng/social-trend-mcp?style=flat-square" alt="Last commit">
</p>

# Social Trends MCP

Public social feeds, PostgreSQL history and evidence reports for AI agents. Supports X, TikTok, YouTube music charts, Instagram Reels samples and Douyin. Default sources need no paid API key.

## Overview

This repository is a maintained patch layer over [caicai-yao/social-trends-mcp](https://github.com/caicai-yao/social-trends-mcp). `setup.sh` checks out upstream at a pinned commit, applies the tracked repair patch (`verification/repairs.patch`) and restores the regression tests. The result is a local FastAPI service that collects public trend feeds into PostgreSQL, plus a stdio MCP server that lets an AI client read, capture and analyse them.

The outputs are sampled signals, not virality predictions, and not exhaustive global realtime rankings.

## Features

- **Five keyless sources**: X (third-party trends24 ranking), TikTok (limited public preview), YouTube (weekly music-video charts), Instagram (logged-out public Reels sample) and Douyin (public China hot list).
- **22 MCP tools over stdio**: 10 trend tools (`get_report`, `get_trends`, `get_all_trends`, `exact_search`, `search_trends`, `discover_search`, `list_regions`, `get_changes`, `capture_trends`, `analyze_trends`) and 12 creative-reference tools. See [ENDPOINTS.md](docs/ENDPOINTS.md).
- **REST and WebSocket API** with Swagger at `/docs` and an agent guide at `/llms.txt`.
- **Stored history and analysis**: captures are saved to PostgreSQL; `analyze_trends` measures sustained movement and `get_changes` compares against a saved checkpoint.
- **Evidence-first report**: `get_report({})` combines freshness, coverage, metric checks, momentum and next actions without scraping.
- **Collection controls**: a shared 120-second fetch cache, per-platform attempt budgets, failure cooldowns and `Retry-After` handling. No login or challenge bypass is implemented.
- **Video reference workflow**: for an authorised local video, extract frames, OCR and scene changes, then let the connected AI write an original creative brief.

## Start locally

Requires Git, uv, Docker and Python 3.12. See [installation and MCP configuration](docs/AGENT-SETUP.md) for a fresh machine.

```bash
git clone https://github.com/JienWeng/social-trend-mcp.git
cd social-trend-mcp
./setup.sh
./manage-service.sh start
./check-service.sh
```

API: http://127.0.0.1:8000 · [Swagger](http://127.0.0.1:8000/docs). Connect your MCP client to the absolute path of `start-mcp.sh`; keep the API running. Use `./manage-service.sh status|restart|stop` to manage it. Run one worker and keep the service private.

An example client entry (the path in `mcp-config.json` is only an example; use your own checkout's absolute path):

```json
{
  "mcpServers": {
    "social-trends": { "command": "/absolute/path/to/social-trend-mcp/start-mcp.sh" }
  }
}
```

## Use it

Start with **`get_report({})`** for stored coverage, freshness and next actions. `capture_trends` saves observations; `analyze_trends` measures sustained movement; `get_changes` compares against a saved timestamp. These are sampled signals, not virality predictions.

For video briefs, run `./setup-media.sh`, supply an authorised local video, then use `add_reference → attach_reference_media → analyze_reference → get_creation_context → save_creative_brief`. The connected AI interprets frames and writes the draft. Links alone do not download videos; final videos are not rendered.

- [Agent instructions](llms.txt), also served at `/llms.txt`.
- [Endpoints and 22 MCP tools](docs/ENDPOINTS.md).
- [Evidence, coverage and collection controls](docs/EVIDENCE.md).
- [Trend-analysis rules](TREND-ANALYSIS.md) and [video-reference workflow](docs/CREATIVE-REFERENCES.md).
- [Verification status](CURRENT-STATUS.md) and [change summary](docs/CHANGES.md).

## Screenshots

There is no graphical interface: the service is an API and an MCP server. Once it is running, the interactive OpenAPI page at http://127.0.0.1:8000/docs lists every REST endpoint.

## How it works

```mermaid
flowchart LR
    subgraph Sources["Public sources, no paid key"]
        X[X via trends24]
        TT[TikTok preview]
        YT[YouTube charts]
        IG[Instagram Reels sample]
        DY[Douyin hot list]
    end

    Sources -->|httpx / Playwright Chromium| SC["Scrapers and source controls<br/>120 s shared cache"]
    SCH[APScheduler cadence] --> SC
    SC --> API["FastAPI service<br/>127.0.0.1:8000"]
    API <--> DB[("PostgreSQL 16<br/>Docker, port 55433")]
    API -->|after commit| WS["WebSocket /ws/trends"]

    Agent[AI client] <-->|22 MCP tools| MCP["start-mcp.sh<br/>stdio MCP server"]
    MCP -->|REST calls via API_BASE_URL| API

    Media[Authorised local video] --> REF["Reference library<br/>FFmpeg frames, Tesseract OCR"]
    REF --> API
```

By default the MCP server does not scrape on its own: fetch, search, capture and analysis tools call the running API, so every client shares one cache and one set of collection budgets. `MCP_FETCH_MODE=direct` enables standalone fetch and search with a process-local cache; capture, analysis and changes still need the API.

## Tech stack

| Layer | Tools |
| --- | --- |
| API | FastAPI, Uvicorn, Pydantic Settings |
| Storage | PostgreSQL 16 (Docker), SQLAlchemy async, asyncpg |
| Collection | httpx, lxml, Playwright Chromium, APScheduler |
| Agent interface | MCP Python SDK 1.x (stdio) |
| Media (optional) | FFmpeg and FFprobe, Tesseract OCR, faster-whisper |
| Tooling | uv, pytest, pytest-asyncio |

## Development

`./verification/run_tests.sh` runs isolated regression tests. Live checks are listed in [verification](verification/README.md); some collect data and write records.

`setup.sh` reconstructs [upstream](https://github.com/caicai-yao/social-trends-mcp) at `c9f413ad1c8c6b387e8cd1af5f0c709f263ceae2` in ignored `upstream/`, applies `verification/repairs.patch` and restores the regression tests. After source edits, sync `llms.txt` with `upstream/app/llms.txt` and run `.venv/bin/python verification/package_repairs.py` before committing.

## Project structure

```text
social-trend-mcp/
├── setup.sh               # clone pinned upstream, apply patch, install, start PostgreSQL
├── setup-media.sh         # optional FFmpeg, FFprobe and Tesseract
├── start-api.sh           # Uvicorn on 127.0.0.1:8000
├── start-mcp.sh           # stdio MCP server
├── manage-service.sh      # start | status | restart | stop
├── check-service.sh       # read-only readiness check
├── mcp-config.json        # example MCP client entry
├── llms.txt               # agent guide, also served at /llms.txt
├── TREND-ANALYSIS.md      # analysis rules
├── CURRENT-STATUS.md      # verified current state
├── operations/            # service supervisor and readiness check
├── docs/                  # endpoints, evidence, setup, creative references, changes
├── assets/icon.svg
└── verification/
    ├── repairs.patch      # every change applied to upstream
    ├── regression-tests/  # copied into upstream/tests by setup.sh
    └── *.py, *.json       # live checks and recorded evidence
```

## Licence

This repository has no LICENSE file of its own. The upstream project, [caicai-yao/social-trends-mcp](https://github.com/caicai-yao/social-trends-mcp), is published under the MIT License.
