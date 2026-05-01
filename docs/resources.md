# Resources — Annotated Links

> Curated, one-or-two-line summaries. Grouped by category. Star counts and notes as of 2026-05.

---

## Local LLM Runtimes

- [llama.cpp](https://github.com/ggml-org/llama.cpp) — C/C++ inference engine, GGUF format, runs on every backend imaginable (CUDA, Metal, ROCm, Vulkan, SYCL, CPU). The foundation everything else is built on. ~108k stars, MIT.
- [Ollama](https://github.com/ollama/ollama) — Go-based "Docker for LLMs" wrapping llama.cpp + MLX. Best UX in the space, OpenAI-compatible API, model registry. ~170k stars, MIT.
- [vLLM](https://github.com/vllm-project/vllm) — Production-grade serving with PagedAttention, continuous batching, 200+ model architectures. Apache-2.0, ~79k stars.
- [SGLang](https://github.com/sgl-project/sglang) — High-throughput serving framework, currently the recommended runtime for DeepSeek-V3 and GLM-4.x MoE models.
- [LM Studio](https://lmstudio.ai) — Closed-source desktop GUI + open SDKs ([lms CLI](https://github.com/lmstudio-ai/lms), [Python](https://github.com/lmstudio-ai/lmstudio-python), [JS](https://github.com/lmstudio-ai/lmstudio-js), [mlx-engine](https://github.com/lmstudio-ai/mlx-engine)). Best Mac UX.
- [MLX](https://github.com/ml-explore/mlx) — Apple's native ML framework; faster than llama.cpp on Apple Silicon for many workloads.
- [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) — NVIDIA's peak-perf inference; complex setup, mostly for serious deployments.
- [LMDeploy](https://github.com/InternLM/lmdeploy) — Alternative high-perf serving from InternLM team.
- [LightLLM](https://github.com/ModelTC/lightllm) — Lightweight serving, supports PD-disaggregation.
- [llamafile](https://github.com/Mozilla-Ocho/llamafile) — Mozilla project bundling llama.cpp + a model into a single executable file.
- [KoboldCpp](https://github.com/LostRuins/koboldcpp) — llama.cpp fork with extra UI features, popular in roleplay/story gen scene.
- [textgen (formerly text-generation-webui)](https://github.com/oobabooga/textgen) — "AUTOMATIC1111 of LLMs" — kitchen-sink Gradio UI supporting every backend.
- [ExLlamaV2](https://github.com/turboderp-org/exllamav2) — Fastest GPTQ/EXL2 inference for NVIDIA, niche but excellent.
- [TabbyAPI](https://github.com/theroyallab/tabbyAPI) — OpenAI-compatible API server wrapping ExLlamaV2.

---

## Agentic Coding Harnesses

- [opencode](https://github.com/sst/opencode) — TypeScript TUI agent, MIT, provider-agnostic, client/server architecture. ~150k stars. (Repo currently redirects to `anomalyco/opencode` — governance situation worth tracking.)
- [Aider](https://github.com/Aider-AI/aider) — Python CLI pair programmer, deep git integration, repo-mapping. The OG, Apache-2.0, ~44k stars. https://aider.chat
- [Cline](https://github.com/cline/cline) — VS Code extension, full autonomous loops, MCP support, browser use. Apache-2.0, ~61k stars.
- [hermes-agent](https://github.com/NousResearch/hermes-agent) — NousResearch's open-source Claude Code alternative (~127k stars, MIT). Not Anthropic-locked; works with any OpenAI-compat endpoint.
- [Gemini CLI](https://github.com/google-gemini/gemini-cli) — Google's terminal agent, Apache-2.0, ~103k stars. 1k requests/day free tier via AI Studio key. Good enough for daily use at $0.
- [Continue](https://github.com/continuedev/continue) — Pivoted to "source-controlled AI checks in CI" via the `cn` CLI; VS Code/JetBrains extensions still exist. Apache-2.0, ~33k stars. https://continue.dev
- [Serena](https://github.com/oraios/serena) — **Not a harness — an MCP toolkit** giving any agent IDE-grade semantic code tools (LSP-backed, 40+ languages). MIT, ~24k stars. The single highest-leverage add-on you can install.
- [OpenHands](https://github.com/All-Hands-AI/OpenHands) — Formerly OpenDevin. Sandboxed autonomous agent, Docker-heavy.
- [Goose](https://github.com/block/goose) — Block's open-source CLI agent, MCP-native, decent local model support.
- [Roo Code](https://github.com/RooCodeInc/Roo-Code) — Cline fork with different defaults, multi-mode agents.
- [Kilo Code](https://github.com/Kilo-Org/kilocode) — Another popular Cline fork.
- [Plandex](https://github.com/plandex-ai/plandex) — Terminal agent specialized for long-horizon planning across many files.
- [Tabby](https://github.com/TabbyML/tabby) — Self-hosted GitHub Copilot alternative; autocomplete-focused, not full agent.
- [Void](https://github.com/voideditor/void) — Open-source Cursor alternative (full editor fork).
- [Qwen Code](https://github.com/QwenLM/qwen-code) — Alibaba's CLI optimized for Qwen3-Coder.
- [Claude Code](https://github.com/anthropics/claude-code) — Closed-source-ish but works with non-Anthropic providers via opencode-style configs; reference for what "good" feels like.

---

## Model Families (Open Weights)

### Chinese labs (currently leading the open-weight pack)
- [Qwen3-Coder](https://github.com/QwenLM/Qwen3-Coder) — Alibaba, Apache-2.0. Sizes: 7B, 30B-A3B, Next-80B-A3B, 480B-A35B. 256K context. https://qwenlm.github.io/blog/qwen3-coder-next/
- [DeepSeek-V3](https://github.com/deepseek-ai/DeepSeek-V3) — 671B-A37B MoE, MIT, native FP8. 14.8T tokens trained. https://chat.deepseek.com
- [DeepSeek-R1](https://github.com/deepseek-ai/DeepSeek-R1) — Reasoning-tuned variant, distills available down to 1.5B.
- [DeepSeek-Coder-V2](https://github.com/deepseek-ai/DeepSeek-Coder-V2) — Older but still excellent code-specific MoE.
- [GLM-4.5/4.6/4.7](https://github.com/zai-org/GLM-4.5) — Z.ai (Zhipu), MIT. Sizes: 30B-A3B (Flash), 106B-A12B (Air), 355B-A32B. Specifically tuned for agentic coding. SWE-bench 73.8%.
- [Kimi-K2](https://github.com/MoonshotAI/Kimi-K2) — Moonshot AI, long-context specialist.
- [MiniMax-M1](https://github.com/MiniMax-AI/MiniMax-M1) — MiniMax, hybrid attention.
- [Yi](https://github.com/01-ai/Yi) — 01.AI, sizes 6B–34B.

### Western labs
- [Llama](https://github.com/meta-llama/llama-models) — Meta, Llama 3.x and 4. Custom commercial-friendly license.
- [Mistral / Codestral / Devstral](https://github.com/mistralai) — Mistral AI, Apache-2.0 for newer models. Devstral is agent-tuned.
- [gpt-oss](https://huggingface.co/openai/gpt-oss-20b) — OpenAI's 2025 open releases (20B and 120B), native MXFP4.
- [Granite Code](https://github.com/ibm-granite/granite-code-models) — IBM, Apache-2.0, sizes 3B–34B.
- [Phi](https://huggingface.co/microsoft) — Microsoft, small but mighty.
- [Gemma](https://github.com/google-deepmind/gemma) — Google DeepMind, sizes 1B–27B.

### Research / academic
- [OLMo / Tülu](https://github.com/allenai/OLMo) — AllenAI, fully open (weights + data + training code). Best for research reproducibility.
- [SmolLM](https://github.com/huggingface/smollm) — HuggingFace, edge-sized models with surprising capability.
- [StarCoder2](https://github.com/bigcode-project/starcoder2) — BigCode/HuggingFace consortium, Apache-2.0.
- [BLOOM](https://huggingface.co/bigscience/bloom) — Earlier multilingual research model.
- [Pythia](https://github.com/EleutherAI/pythia) — EleutherAI, fully open suite for studying LLM training dynamics.
- [Falcon](https://huggingface.co/tiiuae) — TII (UAE), Apache-2.0.

---

## Model Hubs

- [Hugging Face](https://huggingface.co) — The model registry. Filter by `library:gguf` for llama.cpp-ready models.
- [HF GGUF-my-repo Space](https://huggingface.co/spaces/ggml-org/gguf-my-repo) — Convert any HF model to GGUF online.
- [ModelScope](https://modelscope.cn) — Chinese equivalent; sometimes has Chinese models earlier than HF.
- [Ollama Library](https://ollama.com/library) — Curated, opinionated model registry.
- [Smithery](https://smithery.ai) — Community directory of MCP servers. Searchable.
- [PulseMCP](https://pulsemcp.com) — Another MCP server registry.
- [registry.modelcontextprotocol.io](https://registry.modelcontextprotocol.io) — Official MCP server registry.

---

## Benchmarks & Leaderboards

- [Aider's LLM Leaderboard](https://aider.chat/docs/leaderboards/) — Real-world coding edits benchmark; one of the most useful.
- [LiveCodeBench](https://livecodebench.github.io/) — Contamination-resistant coding benchmark with rolling problems.
- [SWE-bench](https://www.swebench.com/) — Real GitHub issues; the agentic coding gold standard.
- [BigCodeBench](https://bigcode-bench.github.io/) — Practical programming tasks with library use.
- [HumanEval+ / MBPP+](https://evalplus.github.io/leaderboard.html) — Classic + augmented test cases.
- [Chatbot Arena](https://chat.lmsys.org/) — Crowd ELO rankings.
- [OpenRouter Rankings](https://openrouter.ai) — Reveals what models people actually use and pay for.

---

## MCP (Model Context Protocol) — Tools for Agents

- [Modelcontextprotocol spec](https://github.com/modelcontextprotocol) — The protocol itself.
- [Official MCP servers](https://github.com/modelcontextprotocol/servers) — Reference implementations: filesystem, git, github, postgres, etc.
- [Serena](https://github.com/oraios/serena) — Semantic code MCP (mentioned again because it's that important).
- [mcp.so](https://mcp.so) — Community directory of MCP servers.

---

## Tutorials, Channels, Communities

### YouTube channels worth following
- **Matthew Berman** — https://www.youtube.com/@matthew_berman — broad AI news, model reviews
- **AICodeKing** — local model + agentic tool tutorials, very practical
- **Sam Witteveen** — https://www.youtube.com/@samwitteveenai — deep technical walkthroughs
- **Bycloud** — https://www.youtube.com/@bycloudAI — research paper explainers
- **Yannic Kilcher** — https://www.youtube.com/@YannicKilcher — paper deep-dives, no-bullshit takes
- **NetworkChuck** — https://www.youtube.com/@NetworkChuck — beginner-friendly self-hosting
- **Cole Medin** — agentic AI tutorials
- **Wolfgang Gassler** / **Wolfgang's Channel** — homelab + LLM hosting

### Communities
- [r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/) — The signal source. Noisy but timely.
- [r/LocalLLM](https://www.reddit.com/r/LocalLLM/)
- [Hugging Face Discord](https://discord.gg/huggingface)
- [Ollama Discord](https://discord.gg/ollama)
- [vLLM Slack](https://slack.vllm.ai/)
- [LM Studio Discord](https://discord.gg/lmstudio)
- [Aider Discord](https://discord.gg/Y7X7bhMQFV)
- [opencode Discord](https://opencode.ai/discord)

### Long-form blogs / newsletters
- [Simon Willison's Weblog](https://simonwillison.net/) — Best practical writing about LLMs, period.
- [Interconnects (Nathan Lambert)](https://www.interconnects.ai/) — Analysis of model releases.
- [Sebastian Raschka's blog](https://magazine.sebastianraschka.com/) — Deep technical content on training/architectures.
- [The vLLM Blog](https://blog.vllm.ai/)
- [LMSys Blog](https://lmsys.org/blog/) — SGLang team, frequent benchmarks.
- [Z.ai Blog](https://z.ai/blog) — GLM release notes.
- [Qwen Blog](https://qwenlm.github.io/blog/) — Qwen release notes.

---

## Adjacent / Useful Tooling

- [LiteLLM](https://github.com/BerriAI/litellm) — Unified proxy/SDK for 100+ LLM providers, lets you swap local↔cloud transparently.
- [LangChain](https://github.com/langchain-ai/langchain) / [LangGraph](https://github.com/langchain-ai/langgraph) — Agent framework; love it or hate it, it's everywhere.
- [LlamaIndex](https://github.com/run-llama/llama_index) — Data framework for RAG.
- [Jan.ai](https://github.com/menloresearch/jan) — FOSS desktop LLM client (Apache-2.0, ~42k stars). Solid LM Studio alternative if you want fully open source.
- [Open WebUI](https://github.com/open-webui/open-webui) — The most popular self-hosted ChatGPT-like UI (~135k stars, custom license with branding clause - check before commercial use). Works with any OpenAI-compat backend.
- [LibreChat](https://github.com/danny-avila/LibreChat) — Another solid self-hosted chat UI.
- [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) — Desktop RAG-focused chat app.
- [llama-swap](https://github.com/mostlygeek/llama-swap) — Thin hot-swap proxy over llama-server. Ollama UX, native llama.cpp perf. MIT.
- [MLC-LLM](https://github.com/mlc-ai/mlc-llm) — TVM-based inference, runs models on phones/edge/browser. Apache-2.0, ~22k stars. Different target from server inference.
- [Aphrodite Engine](https://github.com/PygmalionAI/aphrodite-engine) — vLLM fork with EXL3 support and extra sampling features (DRY sampler). AGPL, ~1.7k stars. Niche but popular in the roleplay/creative scene.
- [LangFuse](https://langfuse.com/) — Open-source LLM observability.
- [Continue.dev autocomplete](https://docs.continue.dev) — IDE inline completion pointed at any backend.
- [llama.vscode](https://github.com/ggml-org/llama.vscode) — FIM completion VS Code extension.
- [llama.vim](https://github.com/ggml-org/llama.vim) — FIM completion for (Neo)vim.
- [aichat](https://github.com/sigoden/aichat) — All-in-one terminal LLM CLI.
- [sgpt / shell-gpt](https://github.com/TheR1D/shell_gpt) — LLM-powered shell helper.

---

## Quantization & Optimization

- [llama.cpp quantize docs](https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md) — Definitive guide on quant types.
- [TheBloke's HF profile](https://huggingface.co/TheBloke) — Historical reference (no longer active, but archive of pre-quantized models).
- [bartowski's HF profile](https://huggingface.co/bartowski) — Current go-to for high-quality GGUF/EXL2 quants.
- [unsloth](https://github.com/unslothai/unsloth) — Fast fine-tuning + Dynamic Quants (high-quality 1.58/2-bit GGUF).
- [AWQ](https://github.com/mit-han-lab/llm-awq) — Activation-aware Weight Quantization (MIT Han Lab).
- [GPTQ](https://github.com/IST-DASLab/gptq) — The original post-training quantization paper + code.

---

## Hardware Info & Build Guides

- [Ollama hardware compat](https://docs.ollama.com/gpu) — Reference for GPU support matrix.
- [llama.cpp build docs](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md) — Backend-by-backend build instructions.
- [LocalLLaMA wiki](https://www.reddit.com/r/LocalLLaMA/wiki/index/) — Community-maintained hardware guide.
- [Tim Dettmers blog](https://timdettmers.com/) — Classic GPU-for-deep-learning analyses (still relevant for VRAM economics).

---

## Academic / Research Orgs Worth Watching

- [AllenAI](https://allenai.org/) — OLMo, Tülu, Molmo. Fully-open release pioneer.
- [EleutherAI](https://www.eleuther.ai/) — Pythia, GPT-NeoX, lm-evaluation-harness.
- [BigCode](https://www.bigcode-project.org/) — StarCoder series, The Stack dataset.
- [LMSys](https://lmsys.org/) — SGLang, Chatbot Arena, Vicuna lineage.
- [MIT Han Lab](https://hanlab.mit.edu/) — AWQ, SmoothQuant, efficient inference research.
- [Stanford CRFM](https://crfm.stanford.edu/) — Foundation model research, HELM benchmark.
- [Berkeley Sky Computing Lab](https://sky.cs.berkeley.edu/) — Birthplace of vLLM.
- [HuggingFace research](https://huggingface.co/papers) — SmolLM, transformers, TGI, datasets.
- [Mistral AI](https://mistral.ai/) — Open-weight European frontier lab.

---

## Cheap API Providers

- [DeepSeek Platform](https://platform.deepseek.com) — Direct API for DeepSeek V4 Flash ($0.14/$0.28/M) and V4 Pro. Cache hit at $0.0028/M makes it exceptional for agentic loops. 1M context.
- [Google AI Studio](https://ai.google.dev) — Free tier for Gemini 2.5 Pro (rate-limited). Paid starts at $0.30/M for Flash. Best zero-cost option for solo devs.
- [OpenRouter](https://openrouter.ai) — Aggregator for 300+ models. Usage rankings show what devs actually pay for. Auto-fallback routing, works with any OpenAI-compat client.
- [Groq](https://groq.com) — LPU-based inference, ~840 TPS on Llama 3.1 8B. Free tier. Best for latency-critical interactive work, not necessarily cheapest.
- [Together AI](https://together.ai) — LFM2-24B-A2B at $0.03/$0.12/M is currently the cheapest capable non-toy model anywhere. Wide open-weight model selection.
- [Fireworks AI](https://fireworks.ai) — Size-tiered pricing, good for gpt-oss variants and DeepSeek. $1 free credit.
- [Cerebras Inference](https://cerebras.ai/inference) — Wafer-scale chip, ~3000 TPS. Fastest inference available. Free tier (rate-limited).
- [SambaNova Cloud](https://cloud.sambanova.ai) — $5 free credits, no credit card. DeepSeek-V3.1, Llama-4-Maverick. Pricing not publicly listed.
- [Mistral Console](https://console.mistral.ai) — Devstral 2 (MIT, agent-tuned coder) and Codestral. Pricing auth-gated; see artificialanalysis.ai for community numbers.
- [artificialanalysis.ai](https://artificialanalysis.ai) — Independent benchmark + pricing aggregator. Best source for current per-token prices across all providers.
