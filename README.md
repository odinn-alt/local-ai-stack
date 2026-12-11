<div align="center">

# Local AI Stack

**A private, self-hosted AI setup: local models on a gaming PC, a chat app for the whole house,
and an agent that writes code through a guarded pull-request committee.**

![Ollama](https://img.shields.io/badge/Ollama-local_models-202020?style=for-the-badge)
![Proxmox](https://img.shields.io/badge/Proxmox-LXC-E57000?style=for-the-badge&logo=proxmox&logoColor=white)
![Open WebUI](https://img.shields.io/badge/Open_WebUI-chat-202020?style=for-the-badge)
![Hermes Agent](https://img.shields.io/badge/Hermes_Agent-tools-202020?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-stdlib_only-3776AB?style=for-the-badge&logo=python&logoColor=white)

[Walkthrough](docs/walkthrough.md) · [Parts](docs/parts.md) · [Wiki](docs/wiki/README.md) · [Worklog](docs/worklog/)

</div>

## What it is

| Piece | Runs on | Job |
|---|---|---|
| **Ollama** | Gaming PC (RTX 5070 Ti, 16 GB) | Serves every model to the house |
| **Home AI** (Open WebUI + SearXNG) | Proxmox container | Chat for PC and phone, private web search |
| **Hermes Agent** | Its own Proxmox container | An agent with a terminal, files, web reading, read-only homelab access and GitHub |
| **Code committee** | Inside the Hermes container | Builder, breaker and reviewer agents turn a task into a tested pull request |
| **Scheduled jobs** | Hermes cron | Homelab report and watchdog, main-branch guard, GitHub issue pickup |

Nothing leaves the house by default: models are local, search is self-hosted, page reading is
local, alerts go to a self-hosted ntfy server, and the agent has no cloud fallback.

```mermaid
flowchart LR
  phone[Phone / PC browser] --> webui[Home AI<br/>Open WebUI]
  phone --> webapp[Hermes Webapp]
  webui --> api[Hermes API]
  webapp --> api
  api --> ollama[(Ollama on the<br/>gaming PC)]
  webui --> ollama
  issue[GitHub issue<br/>labelled hermes] --> pickup[issue pickup<br/>cron] --> committee[Code committee] --> pr[Pull request on a<br/>hermes/* branch]
  committee --> ollama
  cron[Hermes cron jobs] --> ntfy[ntfy] --> phone
```

## The interesting parts

- **A committee, not one agent.** The builder never grades its own work: a breaker writes tests to
  break it, and the reviewer judges against a real test run the script performs itself.
- **Guard rails in git, not in the prompt.** A git wrapper and a pre-push hook allow only `hermes/*`
  branches, no force pushes, no skipped hooks. The agent opens pull requests; a person merges.
- **Models chosen by running the real task.** Each switch followed a head-to-head on the same coding
  task, measured in minutes and in bugs found, not on a leaderboard.

## Model results (same committee task, 2026)

| Model | Time | Result |
|---|---|---|
| Qwen 4 35B-A3B Heretic | 28 min | Breaker proved 3 real leaks, fixed in a 10-line change; reviewer re-ran the old code to confirm. **Current default.** |
| Qwen 4 35B-A3B (stock) | 41 min | Good tests, but marked two leaks as known gaps instead of fixing them. |
| Qwen 3.8 27B Heretic | 175 min | Found a real bug plus 4 more from the breaker, all fixed. |
| Qwen 3.6 35B-A3B coding | 22 min | Fast, but its fix broke bot detection and its reviewer approved it. |

Quick bench on the PC: Qwen 4 Heretic runs about 48 tokens/s (76 on short prompts) with 0 refusals
in 12 test prompts. The full tables are in the [wiki](docs/wiki/04-decisions-and-lessons.md).

## Repo layout

| Path | What |
|---|---|
| [docs/walkthrough.md](docs/walkthrough.md) | Build the whole stack from zero, with a check after every step |
| [docs/wiki/](docs/wiki/README.md) | Overview, history, architecture, decisions, runbook, metrics |

The real config, scripts and addresses are kept private on purpose: this repo shows the approach,
not a map of the live setup.

Built by Odinn W. McLoughlin with Claude (most scripts were written in Claude Code sessions).

## License

Code, scripts and config: [MIT](LICENSE). Written docs: [CC BY 4.0](LICENSE-docs).
