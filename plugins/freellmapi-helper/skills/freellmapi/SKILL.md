---
name: freellmapi
description: Help the user install, configure, use and troubleshoot FreeLLMAPI (github.com/tashfeenahmed/freellmapi), a self-hosted router that puts many free LLM provider tiers behind one OpenAI-compatible /v1 API. Use when the user mentions FreeLLMAPI or freellmapi, its dashboard, unified key, fallback chain, or wants to call it from code or a coding agent.
---

# FreeLLMAPI helper

FreeLLMAPI is a self-hosted app (Node 20+), not a Claude plugin. It stores the user's
provider API keys encrypted in SQLite, routes each request to an available free model,
and fails over on 429/5xx. Clients talk to it at `http://localhost:3001/v1` with one
"unified key" (`freellmapi-...`).

## Ground rules

- The official docs change often. Before giving exact commands, settings or env vars,
  read the relevant page from the repo (raw files at
  `https://raw.githubusercontent.com/tashfeenahmed/freellmapi/main/<path>`):
  - Install & deploy: `docs/en/install/01-install.md`
  - API reference: `docs/en/api/01-rest-api.md`
  - Coding agents / MCP: `docs/en/clients/01-agent-clients.md`, `docs/en/clients/02-supported-agents.md`
  - Env vars: `docs/en/env/01-variables.md`
  - Troubleshooting: `docs/en/troubleshooting/01-common-issues.md`
  - Docs index: `docs/en/README.md`
  If you cannot fetch them, say so and give the commands below as "from the README, may be outdated".
- Never ask the user to paste provider keys or the unified key into chat. Keys go in the
  dashboard's **Keys** page (or `.env` for `ENCRYPTION_KEY`). Never commit `.env`.
- The quick-start one-liner (`curl -fsSL https://freellmapi.co/install.sh | bash`) runs a
  remote script unseen. Offer the Docker Compose route first, or suggest reading the
  script before running it.
- Remind the user once that each upstream provider's terms of service apply to how they
  use its free tier.

## Install (pick one)

- **Desktop app (easiest)**: macOS `.dmg` / Windows from the Microsoft Store or GitHub
  Releases. No password; get the unified key from the tray popover.
- **Docker Compose** (macOS/Linux):
  ```bash
  git clone https://github.com/tashfeenahmed/freellmapi.git
  cd freellmapi
  printf "ENCRYPTION_KEY=%s\nPORT=3001\n" "$(openssl rand -hex 32)" > .env
  docker compose up -d
  ```
  Then open http://localhost:3001, create the account, add provider keys on **Keys**,
  order the **Fallback Chain**, and copy the unified key from the Keys page header.
  Back up `.env`: losing `ENCRYPTION_KEY` makes stored keys unreadable.

## Use it

- OpenAI SDK: `base_url="http://localhost:3001/v1"`, `api_key=<unified key>`,
  `model="auto"` (or `auto:fast`, `auto:smart`, a profile, or a model id).
  The `X-Routed-Via` response header shows which provider answered.
- Anthropic-format clients use `/v1/messages`; Gemini clients use `/v1beta`.
- Coding agents: `npx freellmapi setup-<agent> --url http://localhost:3001 --api-key <key>`
  (check `02-supported-agents.md` for the exact subcommand; every generator supports `--dry-run`, run that first).

## Common problems

- `400 active chain is empty`: enable models in the active chain on the Fallback page.
- Container can't reach a proxy/Ollama on the host: use `host.docker.internal`, not `127.0.0.1`.
- Dashboard not reachable from another device: it binds to `127.0.0.1` by default;
  `HOST_BIND=0.0.0.0 docker compose up -d` only on a trusted network.
- Forgot server password: "Forgot password?" prints a one-time code to
  `docker compose logs -f freellmapi`.
- Anything else: read `docs/en/troubleshooting/01-common-issues.md` and the logs first.
