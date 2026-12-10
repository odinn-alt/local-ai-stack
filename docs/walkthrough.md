# Walkthrough: build the stack from zero

First built November 2026. Each step ends with **Check**. Do not move on until the check passes.

This is the approach, not a copy of the live setup. Addresses, ports, account names, file paths,
tokens and the real config files are kept private on purpose. Secrets go in a password manager and
the agent's environment file, never in a repo.

## What you need

| Item | This build |
|---|---|
| GPU machine | Windows 11 PC, RTX 5070 Ti 16 GB, Ryzen 7 9700X, 32 GB RAM |
| Server | A Proxmox VE host with room for two small containers |
| Accounts | A separate GitHub account for the agent, optional |
| Time | An evening for steps 1 to 5; another for 6 to 9 |

The model and its context must fit in VRAM plus system RAM. With 16 GB VRAM and 32 GB RAM the
ceiling is about 45 GB, which rules out 100B+ models.

## 1. Ollama on the PC

1. Install Ollama.
2. Set it to listen on the home network as well as the PC itself, and allow it through the Windows
   firewall for the home network only. Performance settings that mattered here:

   ```
   OLLAMA_FLASH_ATTENTION=1
   OLLAMA_KV_CACHE_TYPE=q4_0          # measured: same accuracy as q8_0, 20 to 30% faster
   OLLAMA_KEEP_ALIVE=30m
   OLLAMA_CONTEXT_LENGTH=65536
   ```

**Check:** another machine on the home network gets a version back from Ollama's API.

## 2. The model

Import a mixture-of-experts model (35B total, 3B active, about 4-bit) from a GGUF file with a
Modelfile. At about 37 to 42 GB, roughly a third sits on the GPU and the rest in RAM. It still runs
about 48 tokens/s because few weights are active per token.

**Check:** a one-line prompt answers, and `ollama ps` shows the model with a CPU/GPU split.

To compare models later, run the same real task on each (see step 9) plus a short speed and
long-context recall bench.

## 3. Home AI (Open WebUI and SearXNG)

1. In Proxmox, create an unprivileged Debian container and install Docker.
2. Run Open WebUI and SearXNG with Docker Compose, with Open WebUI pointed at the PC's Ollama.
3. Create the admin account (the first account is admin), then turn sign-up off.

**Check:** a chat with the model answers, and a search runs through SearXNG.

Away from home, phones reach it over the home VPN only.

## 4. The agent's container

1. Create an unprivileged Debian container for the agent alone. The container is the sandbox: the
   agent gets a full terminal inside it and nothing outside.
2. Install Hermes Agent (Nous Research, MIT) with the project's own instructions.
3. Point it at Ollama with a 64K context, and route every side task to the same local model so
   nothing ever falls back to a cloud model.
4. Give it an instructions file describing the house and its limits.

**Check:** ask it to write and run a script that prints the first 10 primes and the free disk
space. It should finish in under a minute.

## 5. Web search and page reading, locally

1. Search through the self-hosted SearXNG.
2. Page reading through a small local plugin built on trafilatura, so no outside reader service is
   called.

**Check:** ask "what is the latest Ollama release?" The log shows a local search and a local
extract, and no outside service.

## 6. The agent in the chat app

1. Turn on the agent's OpenAI-style API with a long random key.
2. In Open WebUI, add it as a connection with that key. Turn off Open WebUI's own web and code tools
   on that model so it does not get a second set of tools.

**Check:** the API refuses a request without the key; in Home AI, the agent answers a question that
needs its terminal (for example "how much RAM is free?").

## 7. Read-only homelab access (optional)

Give the agent its own Proxmox user with a read-only role and an API token, so it can report on the
server but never change it.

**Check:** a read call works; any write call is refused.

## 8. GitHub with a guard

1. Give the agent a separate GitHub account, added only to the repos it may work on, with its token
   kept in its environment file.
2. Put guard rails in git itself, not in the prompt: the agent may push only to its own branch
   prefix, never force-push and never skip hooks. It opens pull requests; a person merges.
3. A scheduled check confirms that every agent commit on a default branch arrived through a merged
   pull request, and alerts if not.

**Check:** a push to the default branch and a force push are both blocked; a push to the agent's
own branch prefix works.

## 9. The code committee

1. One task, three roles: a builder writes the change, a breaker writes tests to break it, and a
   reviewer judges against a real test run that the script performs itself.
2. Give each repo an `AGENTS.md`; the committee reads it before every task.
3. Do a dry run with no pull request first.

**Check:** the run ends with a report that lists the builder's change, the breaker's tests, a real
test run and the reviewer's verdict. Without the dry-run flag, it opens a pull request.

## 10. Scheduled jobs and alerts

1. Alerts go to a self-hosted ntfy server on a topic that requires a login. The agent only sends;
   it takes no commands from ntfy.
2. Scheduled jobs: a daily homelab report, a regular watchdog, the nightly main-branch check, and a
   job that picks up GitHub issues labelled for the agent.

**Check:** running the report by hand sends one message to the phone.
