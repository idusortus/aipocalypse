# Architectural Decisions

> One entry per locked-in choice. Reverse chronological. Concise — not an ADR template.

## Format

    ## YYYY-MM-DD — <decision title>
    **Context:** Why we needed to decide.
    **Choice:** What we chose.
    **Trade-offs:** What we gave up.
    **Revisit:** Trigger that would re-open this decision (or "never").

---

## 2026-05 — Docs-first repo, two-document deliverable structure
**Context:** First session was open-ended research into self-hosted LLMs + agentic harnesses. Needed to decide how to package the output.
**Choice:** Two markdown docs under `docs/`: `landscape.md` (opinionated guide) and `resources.md` (annotated link directory). README points to both. No code/scripts yet.
**Trade-offs:** Docs go stale fast (3–6 months in this space). No automated benchmarks. Chose readability and signal-density over completeness.
**Revisit:** When a chosen stack moves to hands-on validation, or after any major release wave (new Qwen, GLM, DeepSeek, or Llama generation).

## 2026-05 — Scope: agentic *coding*, not general LLM hosting
**Context:** "Self-hosted LLMs" is a huge surface area (chat, RAG, image, voice, fine-tuning).
**Choice:** Scope locked to local LLMs as a replacement for paid agentic-coding APIs (Claude/GPT in Cursor/Cline/etc). Adjacent topics (RAG UIs, fine-tuning) get a single mention each, not deep coverage.
**Trade-offs:** Won't help someone trying to host their own ChatGPT for the family.
**Revisit:** If project goal in `PROJECT.md` expands.

## 2026-05 — Recommend Silver tier (used 3090 + Ollama + opencode + Serena) as default
**Context:** Multiple viable stacks exist; new users need one obvious answer.
**Choice:** Single 24GB consumer GPU running Qwen3-Coder-30B-A3B Q4 via Ollama, driven by opencode in TUI, with Serena MCP attached for semantic code tools.
**Trade-offs:** Mac users get a less-optimal default (recommended Stack C separately). Users without a GPU get a sad answer.
**Revisit:** When a sub-30B model achieves reliable agentic tool calling, or when affordable unified-memory hardware (Strix Halo successor) shifts the calculus.

## 2026-05 — Ollama demoted from primary Silver-tier recommendation
**Context:** Research confirmed ~1.8x performance gap vs llama.cpp, custom ggml backend bugs, tool-calling parser failures (issue #15315), misleading model naming, and CVE-2025-51471.
**Choice:** Ollama stays as valid beginner on-ramp with explicit caveats. Primary Silver-tier runtime updated to llama-swap (mostlygeek/llama-swap) + llama-server.
**Trade-offs:** Slightly higher initial friction. llama-swap requires a YAML config file.
**Revisit:** If Ollama merges custom backend back toward upstream llama.cpp parity and resolves tool-calling parser bugs.

## 2026-05 — Added Section 8: Cheap API Providers to landscape.md
**Context:** DeepSeek, Groq, Google AI Studio free tier represent a legitimate middle path between full local and expensive Anthropic/OpenAI.
**Choice:** Extended landscape.md with Section 8 rather than creating a separate doc. API and local are a continuum; splitting would fragment the narrative.
**Trade-offs:** landscape.md is now longer. Pricing data will rot (promotions end, prices change).
**Revisit:** Quarterly — API prices in this space change every few months.
