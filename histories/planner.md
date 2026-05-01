# Planner History

> Accumulated learnings about this project. Read at session start, append non-obvious discoveries.

<!-- Append entries below this line -->

## 2026-05 — Initial research pass
- The local-LLM space moves fast enough that any "current best" doc has a half-life of ~3 months. Date everything; cite repos with star counts so freshness is auditable.
- The single highest-leverage finding: **Serena MCP** (LSP-backed semantic tools) turns mediocre local models into usable agents. It's the multiplier, not the model.
- "How big a model can I run" is the wrong question. The right question is "does this model emit reliable tool calls at Q4?" — most don't. Qwen3-Coder, GLM-4.7, DeepSeek-V3 are the current yes-answers.
- opencode repo has a fork/governance situation (sst → anomalyco). Worth re-checking before recommending it long-term.
- MoE active-param counts mislead about VRAM. Always quote both total and active.
- 2026-05: Ollama criticism is well-founded and multi-sourced. ~1.8x perf gap vs llama.cpp is measured (issue #14861). Custom ggml backend (mid-2025 fork) is the root cause of tool-calling bugs. CVE-2025-51471 exists in 0.6.7. llama-swap is the correct graduation path.
- 2026-05: DeepSeek cache hit price ($0.0028/M) changes agentic API cost math entirely. Repeated context reads in agentic loops mean cache ratio can hit 80-90%, making effective cost 10x lower than sticker price.
- 2026-05: OpenRouter usage rankings (openrouter.ai/rankings) are ground truth for "what devs actually use." Best live signal for the space.
- 2026-05: Google AI Studio free tier is real (not just a trial). Rate limits per-minute/day, not monthly quota. Best zero-cost fallback for solo devs.
- 2026-05: hermes-agent (NousResearch, ~127k stars) is the open-source Claude Code alternative. Not Anthropic-locked. Worth tracking.
- 2026-05: Gemini CLI (google-gemini/gemini-cli, ~103k stars, Apache-2.0) has 1k req/day free on AI Studio key - enough for daily dev use at $0.
- 2026-05: oobabooga's text-generation-webui may have moved repos - verify URL before referencing.
- 2026-05: GPT4All (77k stars) appears stalled as of 2026; don't recommend as primary option.
