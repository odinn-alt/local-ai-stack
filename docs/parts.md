# Parts list

The hardware and the models behind the stack, with the settings that matter. Prices are left out
on purpose. Back to the [README](../README.md).

## Hardware

| Part | Exact model | What it does | Notes |
|---|---|---|---|
| GPU | NVIDIA GeForce RTX 5070 Ti, 16 GB | Runs every model through Ollama | 16 GB of VRAM is the limit that decides which models fit. A 35B mixture-of-experts model at about 4 bits fits with a 64K context. |
| CPU | AMD Ryzen 7 9700X | The gaming PC's CPU | Models run on the GPU; the CPU matters little here |
| Memory | 32 GB system RAM | The gaming PC's memory | |
| Service host | The [homelab](https://github.com/odinn-alt/homelab) server (Proxmox) | Runs Home AI, SearXNG and Hermes in containers | Its [parts list](https://github.com/odinn-alt/homelab/blob/main/docs/parts.md). The containers stay up when the PC is off and report that Ollama is down. |

The models live on the gaming PC because it has the only capable GPU in the house. Nothing runs
on a cloud GPU.

## Models

| Model | Source | Role | Notes |
|---|---|---|---|
| Qwen 4 35B-A3B Heretic, SMX4_L quant | GGUF from Hugging Face, imported with a Modelfile | **Current default** for chat and the code committee | About 48 tokens/s (76 on short prompts); best result on the committee task |
| Qwen 3.8 27B Heretic | Community abliterated build | Default from 2026-11-30 to 2026-12-05 | Found real bugs but took about three hours per committee run |
| Qwen 3.6 35B-A3B abliterated (Huihui) | Ollama library, with a 64K context Modelfile | Tried head to head | Sharp tests, but changed behaviour the task did not ask for |
| Qwen 4 35B-A3B (stock), Qwen 3.6 35B-A3B coding | Ollama library and Hugging Face | Tried head to head | Results in the [README](../README.md#model-results-same-committee-task-2026) and [wiki page 4](wiki/04-decisions-and-lessons.md) |

## Ollama settings on the PC

| Setting | Value | Why |
|---|---|---|
| `OLLAMA_CONTEXT_LENGTH` | `65536` | Agent runs need long context |
| `OLLAMA_FLASH_ATTENTION` | `1` | Needed for a quantized KV cache |
| `OLLAMA_KV_CACHE_TYPE` | `q4_0` | Matched `q8_0` accuracy at about 20 to 30 percent more speed |
| `OLLAMA_KEEP_ALIVE` | `30m` | Keeps the model loaded between requests |

## Software

| Piece | What |
|---|---|
| Home AI chat | Open WebUI |
| Private search | SearXNG |
| Agent | Hermes Agent |
| Benchmarks | Small Python and shell scripts, kept in the private config repo |

How to put it together: the [walkthrough](walkthrough.md).
