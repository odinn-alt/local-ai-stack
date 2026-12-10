# 4. Decisions and lessons

## Decisions

| Decision | Why |
|---|---|
| Models on the gaming PC, services in containers | The PC has the only capable GPU; the containers stay up when the PC is off and report that Ollama is down. |
| A committee of roles, not one agent | A builder grading its own work missed bugs. A separate breaker and a reviewer that reads a real test run caught them. |
| Pull requests only, enforced in git | Collaborators on a personal account always get write access, so the limit has to live in the wrapper and hook. |
| Deny every approval request during a run | No one is watching a committee run; a flagged command waits for a person instead. |
| Scheduled jobs without AI | Reports and watchdogs must be fast, cheap and predictable. Empty output means no alert. |
| Pick models by running the real task | Benchmarks on short prompts did not predict committee results. Every switch followed a head to head on the same CBLEsim task. |

## Lessons

- A fast model can be confidently wrong. The quickest model in the first comparison (22 minutes)
  broke bot detection and its own reviewer approved it.
- Timeouts need streaming. A role that was not streamed kept running after its timeout.
- A reviewer that reruns the old code to check a claim is worth the extra minutes.
- Read the brief back. Huihui's committee did good work but changed behaviour nobody asked for.
- The KV cache at `q4_0` matched `q8_0` accuracy at about 20 to 30 percent more speed.
- Driver and runtime updates can break model loading silently. Keep a load test (26 loads) to
  confirm a fix.

## Model trials in full

All runs used the same CBLEsim coding task as a dry run (no pull request).

**2026-11-29, three models:**

| Model | Time | Result |
|---|---|---|
| Qwen 3.8 27B | 144 min | Builder found 3 real bugs, breaker 6 more, all fixed; reviewer re-ran the old code to check the claims. Best of the three. |
| Heretic (Qwen 3.8 27B abliterated) | 181 min | Builder found none; breaker found 8. Crashed in review on an approval event (since fixed). |
| Qwen 3.6 35B-A3B coding | 22 min | Fast, but its fix stopped counting two search crawlers as bots, and its reviewer approved that. |

**2026-11-30, abliterated head to head:**

| Model | Time | Result |
|---|---|---|
| Heretic | 175 min | Found a real bug (local IPv6 referrers counted as a traffic source); breaker found 4 more, all fixed in a tight change. Became the default. |
| Huihui | 204 min | Sharper breaker (9 findings) and an honest reviewer, but changed behaviour the task did not ask for and broke bare IPv6 hosts. |

**2026-12-05, Qwen 4:**

| Model | Time | Result |
|---|---|---|
| Qwen 4 35B-A3B Heretic | 28 min | Breaker proved 3 real leaks; fixed with a 10-line change; reviewer re-ran the old code to confirm. Default since. |
| Qwen 4 35B-A3B stock | 41 min | Good tests, but pinned two leaks as known gaps instead of fixing them, and the reviewer approved that. |

**Quick bench** (`bench2.py` at 64K context, `refusals.py`): Heretic 27B 12 tok/s on a 38K prompt,
reasoning 4/5; Qwen 4 stock 53 tok/s, 5/5, 1 refusal in 12; Qwen 4 Heretic 48 tok/s (76 on short
prompts), 4/5, 0 refusals.
