# AIMICORP

Enterprise-grade AIMI Superday workspace simulation — a single-page assessment environment with roadmap builder, AI copilot, stakeholder inbox, and structured decision analysis.

## Tracks

- **Healthcare Analytics** — Northwind Health throughput investigation
- **Business Consulting** — Meridian Retail AI adoption roadmap
- **Investment Banking** — Crestline Capital valuation stress-test
- **Software Engineering** — Nimbus Cloud latency remediation
- **Business Operations** — Atlas Ventures operating bottleneck analysis

## Run locally

No build step required. Open the file in a browser or serve it locally:

```bash
# Option 1: open directly
open index.html

# Option 2: local static server
python3 -m http.server 8080
# then visit http://localhost:8080
```

## Features

- **4-phase timed assessment** with deliverables checklist and progress tracking
- **Roadmap builder** with draggable nodes and branching logic
- **Stakeholder inbox** with priority messages and context
- **Live AI copilot** (Claude, GPT, Gemini, Grok) with prompt logging and audit trail
- **Session persistence** via `localStorage` / `sessionStorage`
- **Export** assessment state as JSON

## AI copilot setup

1. Select a model in the copilot panel
2. Paste your provider API key (stored in session storage only)
3. For OpenAI/xAI, optionally set a CORS proxy URL

Claude and Gemini support direct browser requests. GPT and Grok require a proxy unless one is configured.

## License

Proprietary — AIMICORP
