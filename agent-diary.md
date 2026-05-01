# Agent Diary

_Chronological session log. Append-only. Newest at the bottom._
_Format: `## YYYY-MM-DD HH:MM` (24-hour). 2-5 sentence summary. Always include model used._

## 2026-05-01 12:00
Initial research session. Investigated self-hosted LLM runtimes (llama.cpp, Ollama, vLLM, SGLang, LM Studio), agentic coding harnesses (opencode, Aider, Cline, Continue, Serena MCP), and current open-weight coding models (Qwen3-Coder, DeepSeek-V3, GLM-4.5/4.6/4.7, gpt-oss). Wrote `README.md`, `docs/landscape.md` (opinionated guide with hardware tiers and recommended stacks), and `docs/resources.md` (annotated link directory). Updated `STATE.md`, `decisions.md`, and `histories/planner.md`. Model used: Claude Opus 4.7.

## 2026-04-30 15:00
Second research pass. Updated docs/landscape.md with well-sourced Ollama criticism (~1.8x perf gap, custom ggml backend, CVE-2025-51471, tool-calling bugs), added llama-swap as the graduation path, added new Section 8 covering cheap API providers (DeepSeek, Groq, Google AI Studio, OpenRouter, Fireworks, Cerebras, Together, SambaNova, Mistral). Updated docs/resources.md with Jan.ai, Open WebUI, hermes-agent, Gemini CLI, MLC-LLM, Aphrodite Engine, MCP registries, and a full Cheap API Providers section. Model used: Claude Sonnet 4.6.
