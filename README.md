# n8n-automations

Weekly automation builds, one folder per build. Part of a 28-week push from media content operations into AI workflow automation.

Each build ships whether or not it's pretty. Every folder has the exported workflow JSON and a README covering what it does, why it's built that way, what broke, and what it can't do yet.

I work in content operations at Skydance (formerly Warner Bros. Discovery), where I automate encoding and OTT delivery pipelines. These are the deliberate practice builds.

## Builds

| # | Build | What it covers |
|---|---|---|
| 1 | [w1-rss-notifier](./w1-rss-notifier) | RSS polling, keyword filtering, Discord webhook |
| 2 | [w2-webhook-http](./w2-webhook-http) | Inbound webhooks, payload validation, structured HTTP responses |
| 3 | [w3-gmail-auto-label](./w3-gmail-auto-label) | Gmail OAuth2, API vs workflow filtering, per-item writes |
| 4 | [w4-ai-email-digest](./w4-ai-email-digest) | Basic LLM Chain, structured output validation, cost per run |
| 5 | [w5-selfhost-docker](./w5-selfhost-docker) | Docker Compose, volumes and data persistence, env-var secrets | 
| 6 | [w6-vps-deploy](./w6-vps-deploy) | Public VPS, pinned version, Caddy reverse proxy, real HTTPS |
| 7 | [w7-media-request-triage](./w7-media-request-triage) | Project 1, two Saturdays. Public form intake, enum-constrained classifier, hand-labeled eval set, Slack approval gate, Google Sheets queue · [walkthrough](https://www.loom.com/share/707c524b660a4813927403be195a0c13) · [post](https://lnkd.in/p/ebpFitpK) |
| 8 | [w8-ops-agent](./w8-ops-agent) | AI Agent node with three tools, chat trigger and memory, agent versus chain cost measured at 14.7x, tool error handling under three configurations, a mock API with real status codes |
| 9 | [w9-rag-sop-assistant](./w9-rag-sop-assistant) | RAG over ten invented SOPs with Qdrant beside n8n, cited answers, a superseded document answered as current and the metadata fix measured, a hand-reviewed twenty question golden set scoring 18 of 20 · [post](https://lnkd.in/p/e2BTy83B) |
| 10 | [w10-sop-assistant-mcp](./w10-sop-assistant-mcp) | Project 2. The w9 SOP search exposed as an MCP tool with Bearer auth, a retrieval filter that fixed the golden set's one real miss, ingest that replaces in place under live searches, Langfuse traces, a security section mapped to NSA's MCP guidance · [walkthrough](https://www.loom.com/share/1404deec8dd842cebafd55f93ed1f014) · [post](https://lnkd.in/p/ea4zB2fp) |
| 11 | [w11-fallback-rows-mcp](./w11-fallback-rows-mcp) | A pattern study, not the flagship: a mock tracker's fallback rows and an invented status vocabulary served over MCP from a sub-workflow, operator labels for all twelve rows, errors returned as data, named checks and Claude Code client runs on a local n8n 2.35.7 |
| 12 | [fallback-triage-agent](https://github.com/MagicMarioTv/fallback-triage-agent) (its own repo) | Project 3, the flagship. An agent that proposes a route for the delivery problems no rule matches: tools over MCP, a Slack approval gate, S3 to Lambda intake, right on 9 of 10 rows labeled blind, then stress tested on 120 more · [walkthrough](https://www.loom.com/share/b1785b21e0cb4baf925a319a48563529) |

## Themes I care about

Automation that runs once in a demo is easy. These builds pay attention to the parts that decide whether something survives in production:

- **Idempotency**: what happens if this runs twice?
- **Error handling**: retries, backoff, and where failures land
- **Cost**: which steps actually need an LLM, and which are just plumbing
- **Verification**: how do you know it worked, rather than assuming

## Stack

n8n (self-hosted and cloud) · Python · REST APIs · webhooks · Docker
