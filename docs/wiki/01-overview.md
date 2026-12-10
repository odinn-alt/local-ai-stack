# 1. Overview

## What it does

- **Ollama** on the gaming PC (16 GB GPU) runs every model.
- **Home AI** (Open WebUI with SearXNG search, in an LXC container) is the chat interface for
  the PC and phone.
- **Hermes** (Hermes Agent, in its own LXC container) is an agent with a terminal, web reading,
  files, read-only homelab access and GitHub. It has its own GitHub account.
- **The code committee** turns a task into a pull request: a builder makes the change, a breaker
  writes tests to break it, the builder fixes what was proven, a reviewer judges the result
  against a real test run, and a PR is opened. Odinn reviews and merges; Hermes never merges.
- **Scheduled jobs** without AI: a homelab morning report, a regular homelab watchdog, a
  nightly check that nothing reached a main branch without a merged PR, and an issue pickup that
  starts the committee for labelled GitHub issues. One weekly AI job looks for new model releases.

## Status (2026-12-08)

| Item | State |
|---|---|
| Home AI and Hermes | In daily use since late November 2026 |
| Default model | Qwen 4 Heretic (35B, mixture of experts), since 2026-12-05 |
| Code committee | Working on several of Odinn's private repos |
| Scheduled jobs | Live, alerts to a locked phone notification topic |
| This repo | Public walkthrough and wiki; the live config is private and installed by Odinn only |

## Who works on it

Odinn owns it, picks the models and installs every change. Claude sessions wrote most of the
scripts with him; every commit carries a Claude co-author line. Hermes may propose changes to its
own setup by pull request, under extra care rules.
