# 2. History

Dates are from git. Work before the first commit (choosing Ollama settings, the KV cache
benchmark on 2026-11-27) is recorded in the [walkthrough](../walkthrough.md).

## 2026-11-29: the whole setup in one day

The first commit captured Ollama settings, Home AI, Hermes skills, the web reader plugin, the
GitHub push guard and the first code committee. The same day:

- Leak checks were added to the committee.
- Phone alerts moved to the existing ntfy server with a locked topic, rather than a second server.
- Committee roles got a 3 hour limit with no retry. Roles are streamed, because a role that was
  not streamed kept running after its timeout and resumed after restarts.
- The scheduled jobs arrived: homelab report and watchdog, main-branch guard, issue pickup.
- A three model comparison on the same CBLEsim task picked Qwen 3.8 27B. The comparison also
  exposed a crash when Hermes asked for approval of a flagged command. The committee now always
  answers deny and lists the command in its report.

## 2026-11-30: rules for agents, and an abliterated default

`AGENTS.md` was added, and the committee now reads each repo's `AGENTS.md` before any task.
Odinn chose Heretic, an abliterated
Qwen 3.8, as the default for all roles. A head to head with Huihui confirmed it: Huihui's breaker
was sharper but its change went past the brief.

## 2026-12-01: visibility

Each committee role now runs in a named session, so every step and its reasoning can be read and
questioned afterwards.

## 2026-12-05: Qwen 4

Both Qwen 4 builds beat Heretic 27B on the committee task. Qwen 4 Heretic fixed three proven
leaks with a 10 line change in 28 minutes and became the default for Hermes, the committee and
Home AI. A CUDA failure in Ollama 0.40.21, which broke about half of model loads, was fixed with
eager module loading.
