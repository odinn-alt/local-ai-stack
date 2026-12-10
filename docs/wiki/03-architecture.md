# 3. Architecture

## Pieces and paths

```
Phone / PC browser
  -> Home AI (Open WebUI)  ----\
  -> Hermes Webapp          ----> Hermes Agent API --> Ollama on the gaming PC
GitHub issue with the `hermes` label
  -> issue pickup (cron) -> committee -> pull request on the agent's own branch -> Odinn reviews and merges
Hermes cron jobs -> ntfy (one way) -> phone
```

## The code committee

The committee (about 600 lines of Python) runs one task at a time:

1. Builder makes the change and runs the repo's tests.
2. Breaker writes new tests that try to break it.
3. Builder fixes what the breaker proved.
4. Reviewer judges the change against the task, using the script's own test run, not the builder's claims.
5. Up to two fix rounds, then a PR. The title starts `[NOT READY]` if tests fail or the reviewer did not approve.

Each role has a 3 hour limit and runs in a named Hermes session. Each repo has its own test runner,
which builds from fake data and never reads real data.

## Guard rails

These are load-bearing, and no agent may weaken them.

| Guard | What it stops |
|---|---|
| Git wrapper | Force pushes, `--no-verify`, branch deletes, mirror pushes, tags, changing the hooks path |
| Pre-push hook | Any push outside the agent's own branch prefix |
| Committee allowed-repo list and secret scan | Work on repos not on the list; secrets in a diff |
| Always deny approval requests | A flagged command running unattended |
| Main-branch guard (nightly) | Alerts if a Hermes commit reached a main branch without a merged PR |
| Read-only homelab access | The homelab skill and scripts only read the Proxmox API |
| One-way alerts | Hermes sends to ntfy and takes no commands from it |

## Secrets

No token or key is ever in a repo, and the install script never touches the agent's secrets.
