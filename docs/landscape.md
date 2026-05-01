# The Local Agentic Coding Landscape — A Pragmatic Guide

> Last updated: 2026-05. Snapshot of the state of self-hosted LLMs + agentic harnesses for software development. Opinionated. Cite your sources before yelling at me.

---

## TL;DR — The Cheap Stack That Actually Works

If you just want a recipe and don't care about the why:

| Tier | Hardware | Runtime | Model | Harness |
|---|---|---|---|---|
| **Bronze** (laptop, no GPU) | 16–32 GB RAM | [Ollama](https://ollama.com) | Qwen3-Coder 7B Q4_K_M or gpt-oss-20B | [Aider](https://aider.chat) or [Continue](https://continue.dev) (autocomplete only) |
| **Silver** (1× consumer GPU) | RTX 3090/4090 24GB | [llama-swap](https://github.com/mostlygeek/llama-swap) or Ollama | Qwen3-Coder-30B-A3B Q4 / GLM-4.7-Flash 30B | [opencode](https://opencode.ai) + [Serena MCP](https://github.com/oraios/serena) |
| **Gold** (Mac Studio / 2× 3090) | 64–128 GB unified or 48 GB VRAM | [vLLM](https://github.com/vllm-project/vllm) or llama.cpp | Qwen3-Coder-480B AWQ partial, or GLM-4.5-Air 106B-A12B FP8 | [Cline](https://github.com/cline/cline) or opencode + Serena |
| **Platinum** (8× H100 / DGX) | $$$$ | vLLM / [SGLang](https://github.com/sgl-project/sglang) | DeepSeek-V3 671B FP8, GLM-4.7 355B FP8 | Anything; you're frontier-class |

**Honest take**: Silver tier is the sweet spot for solo devs. Below that, you're using LLMs as glorified autocomplete. Above that, you're a small business buying capex. Frontier closed models still beat local for hard agentic loops, but the gap is now measured in months, not years.

---

## 1. Local LLM Runtimes

### llama.cpp — The foundation
- **What**: C/C++ inference engine, GGUF format. ~108k stars. Powers most other tools (Ollama, LM Studio).
- **Strengths**: Runs on literally everything — CUDA, Metal, ROCm/HIP, Vulkan, SYCL, even RISC-V. CPU+GPU hybrid offload. 1.5–8-bit quants.
- **Weaknesses**: Lower-level. You'll touch a CLI. Single-user throughput is fine; concurrent serving is not its strength.
- **When to use**: When you want max compatibility, custom builds, or to run on weird hardware (Snapdragon, IBM Z, Apple Silicon).
- Repo: https://github.com/ggml-org/llama.cpp · License: MIT

### Ollama — The Docker-for-LLMs experience
- **What**: Go wrapper around llama.cpp + MLX. ~170k stars. Pull-and-run model registry.
- **Strengths**: Trivial setup (`ollama run qwen3-coder`), OpenAI-compatible API on `localhost:11434`, model library, native `ollama launch claude/codex/opencode` integrations as of late 2025.
- **Weaknesses**: Measurable performance gap vs native llama.cpp (~1.8x slower in multiple independent benchmarks, including issue #14861). Mid-2025 custom ggml backend fork diverged from upstream and reintroduced bugs already fixed in llama.cpp. Ongoing tool-calling parser failures for some models (for example Gemma4 issue #15315, still open in 0.21.0). Misleading model naming (`deepseek-r1` defaults to an 8B distill, not full R1). No sharded GGUF support (issue #5245). Security note: CVE-2025-51471 (CVSS 6.9) in 0.6.7 allows cross-domain token exfiltration via `/api/pull` if exposed; localhost-only solo installs are low risk, team/server installs need auth in front.
- **When to use**: Valid beginner on-ramp and quick local demo tool. Great UX, but treat it as a stepping stone once performance/reliability/security constraints matter.
- **Graduation path**: Move to `llama-server` + [llama-swap](https://github.com/mostlygeek/llama-swap) when you want Ollama-like ergonomics with native llama.cpp performance.
- Repo: https://github.com/ollama/ollama · License: MIT

### llama-swap — The Ollama replacement you didn't know existed
- **What**: Thin YAML-configured hot-swap proxy over llama-server. Behaves like Ollama from the API consumer's view; uses native llama.cpp under the hood.
- **Strengths**: Full llama.cpp perf (no ~1.8x overhead), model hot-swapping, OpenAI-compatible, zero extra dependencies.
- **When to use**: When you've outgrown Ollama and want performance without switching your whole harness.
- Repo: https://github.com/mostlygeek/llama-swap · License: MIT

### LM Studio — The GUI
- **What**: Closed-source desktop app + open-source SDKs/CLI (`lms`). Native MLX engine for Mac.
- **Strengths**: Best GUI for browsing/testing models, MCP support, OpenAI-compatible server, fast Apple Silicon perf via MLX.
- **Weaknesses**: App itself is **not open source** (free for personal/commercial use, but proprietary). If "100% FOSS" is non-negotiable, skip.
- **When to use**: Mac users who want a polished UI; teams evaluating models before scripting them.
- Repos: https://github.com/lmstudio-ai · License: MIT (SDKs only)

### vLLM — Production serving
- **What**: Berkeley research project turned industry standard. PagedAttention, continuous batching, 200+ model architectures.
- **Strengths**: Massive throughput, multi-tenant serving, all the quantizations (FP8, MXFP4, NVFP4, AWQ, GPTQ, GGUF), tensor/pipeline/expert parallelism, OpenAI-compatible.
- **Weaknesses**: Serious dependency footprint, GPU-centric (NVIDIA/AMD), overkill for solo use.
- **When to use**: You're serving multiple users, need throughput, or running large MoE models like DeepSeek-V3 or GLM-4.7.
- Repo: https://github.com/vllm-project/vllm · License: Apache-2.0

### SGLang — vLLM's faster cousin for big MoE
- **What**: Specialized inference framework, currently the recommended runtime for DeepSeek-V3 and GLM-4.x.
- **Strengths**: Best-in-class for MLA models, FP8 KV cache, EAGLE/MTP speculative decoding, PD-disaggregation.
- **When to use**: Specifically running DeepSeek-V3/V4, GLM-4.5/4.6/4.7, or Qwen3 MoE at scale.
- Repo: https://github.com/sgl-project/sglang

### Honorable mentions
- **MLX** (Apple) — native Apple Silicon framework, used by LM Studio's mlx-engine. Faster than llama.cpp on Mac.
- **TensorRT-LLM** (NVIDIA) — peak NVIDIA perf, painful to set up.
- **LMDeploy / LightLLM** — alternatives, niche.
- **llamafile** — single-file executable LLMs (Mozilla). Cute for distribution.

---

## 2. Agentic Coding Harnesses

> All of these speak OpenAI-compatible APIs, so they all work with Ollama / vLLM / LM Studio / llama.cpp-server. The differentiator is UX, tool design, and how well they degrade with weaker models.

### opencode — The TUI darling
- **What**: TypeScript, MIT, 100% open source, provider-agnostic terminal coding agent. ~150k stars.
- **Strengths**: Built-in LSP support, client/server architecture (run on box A, drive from box B/mobile), `build`/`plan` agent modes, designed for local models from day one.
- **Caveat (2026)**: There's an ownership/fork situation — original SST repo now lives at `anomalyco/opencode`. Watch the project governance.
- **When to use**: Your default modern terminal-based agent.
- Repo: https://github.com/sst/opencode (redirects) · https://opencode.ai

### Aider — The grandparent
- **What**: Python, Apache-2.0. The original AI pair programmer. ~44k stars.
- **Strengths**: Mature, deep git integration (auto-commits per change), repo-map for large codebases, voice-to-code, works with literally any LLM, runs in any terminal.
- **Weaknesses**: Less "agentic" than newer tools — more pair-programming, less autonomous loops. UI is utilitarian.
- **When to use**: Surgical edits in existing repos; when you want git-native workflow; when you don't trust agents to YOLO.
- Repo: https://github.com/Aider-AI/aider

### Cline — VS Code, autonomous loops
- **What**: TypeScript, Apache-2.0, VS Code extension. ~61k stars.
- **Strengths**: Full IDE integration, MCP support (can write its own tools), browser use, checkpoints/restore, terminal execution.
- **Weaknesses**: Designed assuming Claude Sonnet — degrades noticeably on smaller local models. Token-hungry.
- **When to use**: VS Code user with strong local model (30B+) or a paid API as fallback.
- Repo: https://github.com/cline/cline

### Continue — Now CI-focused
- **What**: TS/Python, Apache-2.0. Pivoted in 2026 to "source-controlled AI checks" running in CI; the CLI (`cn`) is the new core.
- **Strengths**: GitHub status checks driven by markdown agent files in `.continue/checks/`. VS Code/JetBrains extension still exists.
- **When to use**: Want AI checks in CI/PRs, not interactive coding.
- Repo: https://github.com/continuedev/continue

### Serena — Not a harness, an MCP toolkit (READ THIS)
- **What**: Python, MIT. ~24k stars. **Provides semantic, LSP-backed code tools to any MCP client.**
- **Why it matters**: This is the secret weapon. Plug Serena into Claude Code, opencode, Cline, etc., and your agent gets IDE-grade `find_symbol`, `find_references`, `rename`, `replace_symbol_body` instead of grep+sed. End-user agents (Opus, GPT-5) consistently rate it as their single most impactful tool addition. Supports 40+ languages via LSP.
- **When to use**: Always. Bolt onto whichever harness you pick.
- Repo: https://github.com/oraios/serena

### Quick mentions
- **OpenHands** (formerly OpenDevin) — sandbox-first autonomous agent, Docker-heavy.
- **Goose** (Block) — CLI agent, decent local-model support, MCP-native.
- **hermes-agent** (NousResearch, ~127k stars, MIT) — open-source Claude Code alternative, not Anthropic-locked.
- **Gemini CLI** (Google, ~103k stars, Apache-2.0) — 1k req/day free tier, terminal agent using Gemini models.
- **Roo Code** / **Kilo Code** — Cline forks with different defaults.
- **Plandex** — long-horizon planning agent.
- **Tabby** — self-hosted Copilot-style autocomplete (different category).
- **Void** — open-source Cursor alternative (full editor, not extension).

---

## 3. Open-Weight Models Worth Running

### For coding, ranked by "actually usable locally"

#### Tier S — Fits on a single beefy workstation
- **Qwen3-Coder-30B-A3B-Instruct** — MoE, only 3B active params, 256K context. Sweet spot for 24GB VRAM. Q4_K_M ~17GB.
- **GLM-4.7-Flash (30B-A3B)** — Z.ai's lightweight 2026 release, designed for agentic coding. Runs on 1× H100 BF16 or a 3090 quantized.
- **Qwen3-Coder-Next (80B-A3B)** — Hybrid attention + MoE, only ~3B active, 256K native / 1M with YaRN. The "small big model" — fits in ~48GB at FP8, ~24GB at Q4.
- **gpt-oss-20B** — OpenAI's 2025 open release, native MXFP4, runs on 16GB GPUs.

#### Tier A — Need a fat workstation or mini-server
- **Qwen3-Coder-480B-A35B-Instruct** — MoE, 35B active. Needs ~250GB at Q4, multi-GPU or Mac Studio 192GB.
- **GLM-4.5-Air (106B-A12B)** — Small ARC foundation model, BF16 needs 4× H100, FP8 needs 2×.
- **DeepSeek-Coder-V2 / V3 distills** — Older but solid; many community distills fit smaller GPUs.

#### Tier B — Frontier, basically server-only
- **DeepSeek-V3 (671B-A37B)** — MIT license, FP8 weights only ~700GB. Needs 8× H100 / H200 minimum. Beats most closed models on coding/math benchmarks (HumanEval 82.6, LiveCodeBench 40.5, Aider-Polyglot 49.6).
- **GLM-4.7 (355B-A32B)** — 73.8% SWE-bench, 41% Terminal Bench 2.0. Needs 8× H100 FP8 minimum, 16× for full 200K context.
- **Kimi-K2 / MiniMax-M1** — newer Chinese options, also 8× H100 territory.

### Other notable open-weight families
- **Llama 3.3 / 4** (Meta) — solid generalists, weaker for code than the dedicated coder models.
- **Mistral Codestral / Devstral** — Apache-2.0 coder models (Devstral specifically agent-tuned).
- **Granite Code** (IBM) — Apache-2.0, sizes 3B–34B, good for FIM.
- **StarCoder2** (BigCode/HuggingFace) — Apache-2.0, decent at FIM.
- **Yi-Coder** (01.AI) — Chinese, 1.5B/9B sizes, punches above weight.
- **OLMo / Tülu 3** (AllenAI) — fully open (data + weights + code), more for research than coding.
- **SmolLM3** (HuggingFace) — tiny, edge-deployable, surprisingly capable.

### The Chinese Tide (worth taking seriously)
The 2024–2026 open-weight leaderboard is dominated by Chinese labs releasing genuinely competitive weights under permissive licenses:
- **Alibaba Qwen** — Qwen3, Qwen3-Coder, Qwen3-VL. Apache-2.0. Best-in-class for size.
- **DeepSeek** — V3, R1, Coder-V2. MIT for code, custom commercial-friendly for weights.
- **Z.ai (Zhipu) GLM** — GLM-4.5/4.6/4.7. MIT. Specifically tuned for agentic coding.
- **Moonshot Kimi-K2** — long-context specialist.
- **MiniMax** — text-01, M1.
- **01.AI Yi** — solid mid-tier.

---

## 4. Hardware Reality Check

### VRAM requirements by quantization (rule of thumb)
For a dense N-billion-parameter model:
- **FP16/BF16**: ~2N GB
- **FP8**: ~N GB
- **Q8_0**: ~1.1N GB
- **Q4_K_M** (sweet spot): ~0.6N GB
- **Q3_K_M**: ~0.45N GB (quality drops noticeably)
- **Q2_K**: ~0.35N GB (don't, except for 70B+ where it's better than nothing)

Add **2–8 GB for KV cache** depending on context length. For MoE models, only "active" params need fast access — total params still need to fit somewhere.

### Recommended hardware tiers

| Budget | Build | What runs |
|---|---|---|
| **$0** | Existing laptop, 16GB RAM | 7B Q4 models, very slow agent loops |
| **~$1500** | Used 3090 24GB + 64GB RAM | Qwen3-Coder-30B-A3B Q4, decent speed |
| **~$3000** | RTX 4090 24GB + 64GB DDR5 | Same as above + better single-stream perf |
| **~$5000** | Mac Studio M4 Max 128GB | GLM-4.5-Air, Qwen3-Coder-Next at usable speed via MLX |
| **~$8–10k** | Mac Studio M3 Ultra 192GB | Qwen3-Coder-480B at Q4, slow but works |
| **~$10k** | 2× used 3090 (NVLink) + EPYC | Same models, faster on NVIDIA tooling |
| **$25k+** | Strix Halo / Ryzen AI Max+ 395 mini-cluster, or 4× 5090 | Frontier MoE at usable speeds |
| **$$$$** | 8× H100 server | Anything |

### Underrated hardware notes
- **Used Tesla P40 (24GB)** — ~$200 each on eBay, works with llama.cpp/CUDA. Slow but cheap VRAM.
- **AMD MI50 (32GB)** — even cheaper, ROCm support is finally usable in 2026.
- **Strix Halo / Ryzen AI Max+ 395** — 128GB unified memory APU, runs MoE models surprisingly well, ~$2k mini-PCs.
- **Apple Silicon unified memory** — best perf-per-dollar per GB for MoE inference. M3/M4 Ultra is the indie dev king.
- **Intel Arc B580 / B770** — Vulkan/SYCL support is real now, cheapest new VRAM/$.

---

## 5. The Pragmatic Recommended Stacks

### Stack A — "I have a laptop and rage at OpenAI's bill"
```
Ollama → qwen3-coder:7b → Aider in WSL/terminal
+ Continue.dev for autocomplete in VS Code (pointed at Ollama)
```
Reality: Use this for boilerplate, refactors, autocomplete. Hard agentic loops will frustrate you. Keep one paid API key for when you're stuck.

### Stack B — "I bought a used 3090 specifically for this" ⭐ RECOMMENDED
```
Ollama → qwen3-coder:30b-a3b-q4 (or glm-4.7-flash:q4)
+ opencode (TUI) with Serena MCP attached
+ Continue.dev autocomplete in your IDE
```
This is the realistic local-only stack. Serena turns your local model from "decent autocompleter" into "actual agent" by giving it semantic code tools.

### Stack C — "I have a Mac Studio"
```
LM Studio (mlx-engine) → Qwen3-Coder-Next 80B-A3B FP8
+ opencode or Cline → http://localhost:1234/v1
+ Serena MCP
```
Apple Silicon is shockingly good for MoE inference. Don't sleep on this.

### Stack D — "I have a server room / startup budget"
```
SGLang → DeepSeek-V3 FP8 or GLM-4.7 FP8 on 8× H100
+ vLLM as fallback / for smaller models
+ Any harness; serve OpenAI-compat to the team
+ Serena MCP for everyone
```
Frontier-class local. Cost-justified at ~5+ devs vs Anthropic/OpenAI bills.

---

## 6. What's Actually Hard / Common Pitfalls

1. **Tool calling is the gating factor.** Most local models technically support tool calling; few do it *reliably enough* for autonomous loops. Qwen3-Coder, GLM-4.7, and DeepSeek-V3 are the current leaders. Most others will hallucinate tool args.
2. **Context window ≠ usable context.** Models trained on 256K tokens often degrade past 32–64K in practice. Test before you trust.
3. **MoE active params lie about speed.** A 30B-A3B model has 3B active per token but you still need 30B in fast memory. The "active" number predicts compute, not VRAM.
4. **Quantization breaks tool calling first.** Q4 is usually safe; Q3 and below often break structured output. Test agentic flows specifically.
5. **`ollama run` ≠ production.** Ollama is single-user-ish. For team serving, jump to vLLM/SGLang.
6. **Don't pay for "AI PCs" with NPUs.** As of 2026, NPU support in inference engines is still embryonic. Buy a GPU or unified memory.

---

## 7. Where to Watch (Living Sources)

- **Hugging Face Trending** — https://huggingface.co/models (filter by `gguf`)
- **OpenRouter rankings** — https://openrouter.ai (sort by usage; reveals what people actually use)
- **r/LocalLLaMA** — best community signal, noisy but timely
- **Aider's leaderboard** — https://aider.chat/docs/leaderboards/ (real coding benchmarks)
- **vLLM/SGLang release notes** — track which models get day-one support
- **llama.cpp Discussions** — quantization quality, hardware support news

See [resources.md](resources.md) for the full annotated link directory.

---

## 8. Cheap API Providers (When Local Isn't Enough)

> Local inference still loses for hard agentic loops that need frontier-model reasoning. Keep one cheap API key as insurance — it's not defeat, it's pragmatic.

### The cache economics revelation

For agentic coding specifically: your agent reads the same codebase context on almost every call. With a provider that supports prompt caching, those repeated reads cost 50-100x less than fresh tokens. A 10K-token context read 20 times in a session = ~$0.0006 in cache reads at DeepSeek rates. Model-cost estimates that ignore caching overstate real spend by 10x. **Always check if a provider supports context caching before comparing sticker prices.**

### Provider comparison

| Provider | Best Cheap Coding Model | Input $/M | Output $/M | Cache Hit $/M | Free Tier |
|---|---|---|---|---|---|
| **DeepSeek API** | deepseek-v4-flash | $0.14 | $0.28 | $0.0028 | No (cheap enough) |
| **Google AI Studio** | Gemini 2.5 Flash | $0.30 | $2.50 | Yes (see docs) | Yes (rate-limited) |
| **Google AI Studio** | Gemini 2.5 Pro | $1.25 | $10.00 | Yes | Yes (rate-limited) |
| **Groq** | Qwen3-32B | $0.29 | $0.59 | No | Yes (rate-limited) |
| **Groq** | gpt-oss-120B | $0.15 | $0.60 | No | Yes (rate-limited) |
| **Together AI** | LFM2-24B-A2B | $0.03 | $0.12 | No | $1 credit |
| **Together AI** | DeepSeek-V3.1 | $0.60 | $1.70 | No | $1 credit |
| **Fireworks AI** | gpt-oss-20B | $0.07 | $0.30 | Partial | $1 credit |
| **Cerebras** | gpt-oss-120B | $0.35 | $0.75 | No | Yes (rate-limited) |
| **OpenRouter** | (routes to above) | varies | varies | depends on backend | No |

*Comparison: Claude Sonnet 4.6 = $3/$15/M. GPT-4o-mini = $0.15/$0.60/M. DeepSeek V4 Flash is cheaper than GPT-4o-mini while benchmarking comparably on coding tasks.*

### Provider write-ups

**DeepSeek API** (`platform.deepseek.com`) — The single best bang-for-buck API for coding. Two models: `deepseek-v4-flash` ($0.14/$0.28) and `deepseek-v4-pro` ($1.74/$3.48, currently 75% off until promotion ends - verify current pricing). Cache hit price of $0.0028/M is the killer feature for agentic loops. 1M context window. Direct OpenAI-compatible API, no middleman.

**Google AI Studio** (`ai.google.dev`) — The free tier is genuinely real. Gemini 2.5 Pro is free (rate-limited by RPM/RPD, not monthly quota). Paid tier adds Batch API at 50% off. Best "zero-cost ceiling" option for solo devs. Rate limits are on a separate page from pricing - check `ai.google.dev/gemini-api/docs/rate-limits`.

**Groq** (`groq.com`) — LPU inference (not GPU). Extremely low latency - ~840 TPS on Llama 3.1 8B, ~662 TPS on Qwen3-32B. Not the most capable models on the roster, but best for interactive/latency-sensitive work. Free tier (rate-limited). Batch API 50% off.

**Together AI** (`together.ai`) — Broad model selection, competitive prices. LFM2-24B-A2B at $0.03/$0.12/M is currently the cheapest capable non-toy model available anywhere. DeepSeek V3.1 and Qwen3-Coder 480B also available. Good $1 free credit to start.

**Fireworks AI** (`fireworks.ai`) — Size-tiered pricing (simplest mental model). Good selection of open-weight models including gpt-oss variants. $1 free credit. DeepSeek V4 Pro with caching available.

**Cerebras** (`cerebras.ai/inference`) — Wafer-scale inference chip. ~3000 TPS on gpt-oss-120B. When you need responses NOW. Not cheapest, but fastest. Free tier rate-limited.

**OpenRouter** (`openrouter.ai`) — Aggregator/proxy, 300+ models. Auto-fallback, usage rankings (best signal for "what devs actually use"). Top agentic coding apps (Cline, Kilo Code, Qwen Code) default to it. Set `deepseek/deepseek-v4-flash` as default model; `deepseek/deepseek-v4-pro` as smart-escalation. Note: effective price varies by provider load; list price != what you pay.

**SambaNova** (`sambanova.ai`) — $5 free credits, no credit card required. Models include DeepSeek-V3.1 and Llama-4-Maverick. Pricing not publicly listed - check their site directly.

**Mistral** (`console.mistral.ai`) — Devstral 2 (MIT-licensed) and Codestral for code. Mistral Small 4 for cheap general tasks. Pricing is auth-gated; check the console or `artificialanalysis.ai` for community-sourced numbers. Note: Devstral 2 is MIT licensed - worth running locally instead.

### Recommended API stacks

| Use case | Stack |
|---|---|
| **Free ride** | Google AI Studio free tier -> Gemini 2.5 Pro -> opencode/Cline |
| **Cheapest paid** | DeepSeek V4 Flash direct -> any OpenAI-compat harness; ~$5-10/mo for heavy solo use with caching |
| **Best quality/dollar** | DeepSeek V4 Pro (verify current promo pricing) or Qwen3-Coder via OpenRouter |
| **Latency-first** | Groq -> Qwen3-32B or gpt-oss-120B for interactive work |
| **No-headache routing** | OpenRouter -> `deepseek/deepseek-v4-flash` default, escalate to `-pro` for hard tasks |
