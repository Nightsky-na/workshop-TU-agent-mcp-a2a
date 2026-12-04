# AI Agent, MCP & A2A Workshop

**"AI Agent, MCP, A2A: when AI no longer works alone"** is a hands-on workshop by [Kontawat Wisetpaitoon (Meng)](https://www.linkedin.com/in/kontawat-wisetpaitoon/). He taught it at **CSTU Spark Camp, Thammasat University** (June 2026) as part of the *Modern AI Applications* session, which also included project pitching.

Over one day, participants build **"Research Buddy"**, a research assistant for students, with [Google ADK](https://google.github.io/adk-docs/) and Gemini. It starts as a single agent with Python tools. Its tools then move out to an MCP server, and it hands work to other agents over A2A, including agents running on a classmate's laptop.

> 🇹🇭 The step-by-step guides inside each folder are in Thai (the language the workshop was taught in). This page is the English overview.

## What it covers

| Part | Topic | What you build | Concepts |
|------|-------|----------------|----------|
| [Workshop 1](workshop1-agentic-ai/) | **AI agents** | `research_agent` (searches arXiv, reads PDFs, saves notes), then a `deadline_buddy` agent written from scratch | agent = model + instruction + tools; a tool is a Python function plus a good docstring; the agent picks tools and formats arguments itself |
| [Workshop 2](workshop2-mcp-a2a/) | **MCP & A2A** | `host_agent` gets its tools from an MCP server (`paper_mcp.py`) and hands summaries to `summarizer_agent` over A2A | MCP = agent ↔ tools, A2A = agent ↔ agent, Agent Cards at `/.well-known/agent-card.json`, calling an agent on another machine |
| [Project 3](project3-accounting-office/) | **Multi-agent demo** | "AI Accounting Office": a CEO agent with no tools delegates to Analyst, Accountant and CFO agents, each a separate A2A server | community MCP server (`set-mcp`, Thai SET financial statements), a self-written MCP server (PDF invoices with VAT, a CSV ledger), `transfer` vs `AgentTool` delegation |

```
Workshop 1                        Workshop 2
┌──────────────────┐              ┌───────────────────────────────┐
│ research_agent   │              │ host_agent (adk web)          │
│  tools in code:  │   ───────▶   │  ├── MCP ──▶ paper_mcp.py     │
│  search_arxiv    │              │  │          (separate process)│
│  read_paper      │              │  └── A2A ──▶ summarizer_agent │
│  save_note       │              │             (:8001, any host) │
└──────────────────┘              └───────────────────────────────┘
```

## Who it is for

University students and developers who know basic Python and want to see how agents, MCP and A2A fit together in running code. You do not need any prior experience with LLM APIs. Every step happens in the `adk web` UI, which shows each tool call the agent makes.

## Prerequisites

- **Python 3.11 – 3.13**. `google-adk` needs ≥3.10 and `set-mcp` needs ≥3.11. The original workshop notes report that Python 3.14 did not work.
- A free **Gemini API key** from <https://aistudio.google.com/apikey>.
- Internet access. The agents call Gemini, the arXiv API and SET data.
- For Workshop 2's cross-machine step, two laptops on the same Wi-Fi.

## Repo map

```
.
├── requirements.txt              # google-adk[a2a]==2.2.0, mcp<2, set-mcp, pypdf, fpdf2
├── workshop1-agentic-ai/
│   ├── research_agent/           # agent.py + tools.py (arXiv search, PDF reader, notes)
│   ├── deadline_buddy/           # finished version of the agent built live
│   └── solutions/deadline_buddy/ # same finished version, kept as the answer key
├── workshop2-mcp-a2a/
│   ├── mcp_server/paper_mcp.py   # FastMCP server: search_papers, save_note, read_notes
│   ├── host_agent/               # McpToolset (stdio) + RemoteA2aAgent
│   └── summarizer_agent/         # agent.py + a2a_server.py (port 8001)
└── project3-accounting-office/
    ├── mcp_server/invoice_mcp.py # create_invoice, record_transaction, list_transactions, financial_summary
    ├── ceo_agent/                # orchestrator, sub_agents over A2A (adk web)
    ├── analyst_agent/            # set-mcp tools, A2A on port 8003
    ├── accountant_agent/         # invoice_mcp tools, A2A on port 8002
    └── finance_agent/            # CFO, calls the accountant through AgentTool, A2A on port 8004
```

Each agent folder has a `.env.example`. The `README.html` files are rendered copies of the Thai guides from the workshop day.

## Setup

```bash
git clone https://github.com/Nightsky-na/workshop-TU-agent-mcp-a2a.git
cd workshop-TU-agent-mcp-a2a

python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

ADK loads the `.env` file inside each agent folder. Create one per agent you run:

```bash
cp workshop1-agentic-ai/research_agent/.env.example workshop1-agentic-ai/research_agent/.env
# edit it: GOOGLE_API_KEY=<your key>   (keep GOOGLE_GENAI_USE_VERTEXAI=FALSE)
```

`.env` files are gitignored, so your key will not be committed.

## Running

Activate the venv in every terminal, then run commands from the folder shown.

### Workshop 1: first agent

```bash
cd workshop1-agentic-ai
adk web                            # open http://localhost:8000 and pick research_agent
```

Try: *"Find papers about multi agent systems"*, then *"Summarize the first paper and save a note"*. The Thai guide in [`workshop1-agentic-ai/README.md`](workshop1-agentic-ai/README.md) walks through writing `deadline_buddy` line by line. The repo already contains a finished `deadline_buddy/`, so if you follow along from scratch, create your agent under a new folder name.

### Workshop 2: MCP and A2A

```bash
cd workshop2-mcp-a2a
cp ../workshop1-agentic-ai/research_agent/.env host_agent/.env
cp ../workshop1-agentic-ai/research_agent/.env summarizer_agent/.env

# terminal 1: the A2A agent
uvicorn summarizer_agent.a2a_server:app --host 0.0.0.0 --port 8001
# Agent Card: http://localhost:8001/.well-known/agent-card.json

# terminal 2: the host agent (it starts paper_mcp.py over stdio by itself)
adk web                            # pick host_agent
```

To call a classmate's summarizer instead: they run `A2A_HOST=<their-ip> uvicorn summarizer_agent.a2a_server:app --host 0.0.0.0 --port 8001`, and you run `SUMMARIZER_URL=http://<their-ip>:8001 adk web`.

### Project 3: AI Accounting Office

Copy a `.env` into each of `ceo_agent/`, `analyst_agent/`, `accountant_agent/` and `finance_agent/`. Then run four terminals from `project3-accounting-office/`. Start the accountant before the CFO.

```bash
uvicorn accountant_agent.a2a_server:app --host 0.0.0.0 --port 8002
uvicorn analyst_agent.a2a_server:app    --host 0.0.0.0 --port 8003
uvicorn finance_agent.a2a_server:app    --host 0.0.0.0 --port 8004
adk web                            # pick ceo_agent
```

Generated invoices go to `mcp_server/invoices/` and the ledger to `mcp_server/ledger.csv` (both gitignored). PDF invoices need a Thai font on the machine, and the server looks in the usual macOS, Windows and Linux paths. Without one it writes only the `.txt` invoice. The [Thai guide](project3-accounting-office/README.md) has the demo script.

### Environment variables

| Variable | Read by | Default |
|----------|---------|---------|
| `GOOGLE_API_KEY`, `GOOGLE_GENAI_USE_VERTEXAI` | every agent, from its `.env` | (none) |
| `A2A_HOST` | every `a2a_server.py`, as the host advertised in the Agent Card | `localhost` |
| `SUMMARIZER_URL` | `workshop2-mcp-a2a/host_agent` | `http://localhost:8001` |
| `ACCOUNTANT_URL` | `ceo_agent`, `finance_agent` | `http://localhost:8002` |
| `ANALYST_URL` / `FINANCE_URL` | `ceo_agent` | `http://localhost:8003` / `:8004` |

## What was verified

These checks ran on macOS with Python 3.13 in a fresh venv, in December 2026:

- `pip install -r requirements.txt` installs and provides the `adk`, `uvicorn` and `set-mcp` commands (`google-adk` 2.2.0, `mcp` 1.30.0).
- Every agent package and every `a2a_server:app` imports cleanly.
- Over MCP stdio, `paper_mcp.py`, `invoice_mcp.py` and `set-mcp` each start and list their tools.
- `uvicorn summarizer_agent.a2a_server:app` serves its Agent Card.

Not verified here: full conversations, which need a real Gemini key, and the cross-machine A2A calls.

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| `adk: command not found` | Activate the venv: `source .venv/bin/activate` |
| `API key not valid` | Check the key in that agent's `.env` for missing characters or spaces |
| `429 RESOURCE_EXHAUSTED` | Free-tier rate limit. Wait a minute and retry |
| `No module named 'mcp.server.fastmcp'` | You have `mcp` 2.x. Reinstall with this repo's `requirements.txt`, which pins `mcp<2` |
| Python 3.14 install fails | Use Python 3.13 (`brew install python@3.13`) |

## About the author

Kontawat Wisetpaitoon (Meng) is an AI engineer in Bangkok who builds RAG and MCP agents, computer vision and Thai speech systems. He writes Thai-language explainers on LLMs and AI engineering on the Facebook page [Cringe Code - ครินจ์โค้ด](https://www.facebook.com/profile.php?id=61584816479912) and on [Medium](https://medium.com/@kontawat.wis). More: [GitHub](https://github.com/Nightsky-na) · [LinkedIn](https://www.linkedin.com/in/kontawat-wisetpaitoon/).
