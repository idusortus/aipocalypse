# aipocalypse

> Surviving the AI cost apocalypse. Pragmatic research into self-hosting LLMs and running open-source agentic coding harnesses locally — so the price wars don't bankrupt your dev workflow.

## What this is

A research repo (markdown-first, no app to run yet). It collects current, no-bullshit data on:

- Local LLM runtimes (Ollama, llama.cpp, vLLM, LM Studio, etc.)
- Agentic coding harnesses that work with local models (opencode, Aider, Cline, Continue, Serena MCP)
- Open-weight coding models worth running (Qwen3-Coder, DeepSeek-V3, GLM-4.6/4.7, gpt-oss)
- Hardware tiers and what's actually realistic

## Quickstart

Nothing to install. This is a docs project.

```powershell
git clone <this-repo>
cd aipocalypse
```

Then read, in order:

1. [PROJECT.md](PROJECT.md) — vision and scope
2. [docs/landscape.md](docs/landscape.md) — opinionated guide: stacks, hardware tiers, top repos
3. [docs/resources.md](docs/resources.md) — annotated link directory
4. [decisions.md](decisions.md) — locked-in choices
5. [STATE.md](STATE.md) — current status

## Usage

This repo answers: **"How do I keep doing agentic dev without selling a kidney?"**

- If you have a single workstation: see the **Bronze / Silver tier** sections in [docs/landscape.md](docs/landscape.md).
- If you have a Mac Studio or 2× 3090: see the **Gold tier**.
- If you want a frontier-class local stack: see **Platinum** (spoiler: you need real money).

## Tech stack

markdown, python, shell scripts, node — mostly markdown. Code samples reference Ollama, llama.cpp, vLLM, opencode, Aider, Continue, Cline, Serena.

## Constraints

Free, self-hosted. No paid APIs in the recommended stacks (paid options are noted as escape hatches).
