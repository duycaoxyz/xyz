# xyz

Local AI infrastructure, open-weight model benchmarks, and production deployment tooling built in Melbourne, Australia.

- Live hardware and 38-model benchmark tracker: [ai.duycao.xyz](https://ai.duycao.xyz/)

## Local Inference & Hardware Timeline

| Period | Milestone |
|---|---|
| Nov 2025 - Jan 2026 | Adopted Claude Code and standardised agentic engineering workflows and QA linters. |
| Feb 2026 | Deployed autonomous agent gateways (Hermes) across daily research and automation pipelines. |
| Jun - Oct 2026 | Built bare-metal local inference from a mini-PC and AMD Radeon R9700 eGPU to dual RX 7900 XTX GPUs (48 GB VRAM), benchmarking frontier open-weight drops daily (Mistral Large 4, Qwen4-35B-A3B abliterated, Inkling 2 Mini). |
| Nov - Dec 2026 | Ordered 2x Tenstorrent Blackhole p150a accelerators to explore non-Nvidia/AMD hardware alternatives for sovereign local AI in Australia. |

## Public Repositories

| Repository | Focus |
|---|---|
| [sovereign-ai-stack](https://github.com/duycaoxyz/sovereign-ai-stack) | 4-container Proxmox fleet on dual AMD RX 7900 XTX GPUs (`llama.cpp`, `hipfire`, `Nib`), 8.8x SSD weight-load speedup, 91% ROCm idle-power drop (106 W to 9 W), OAuth 2.1 PKCE MCP servers, and Tenstorrent Blackhole roadmap. |
| [ai-deployment-playbook](https://github.com/duycaoxyz/ai-deployment-playbook) | Production playbooks and zero-dependency Python linters for eval-gated hybrid RAG (SQLite FTS5 + 1024-dim local GPU vectors, 19 ms warm query), multi-agent verification, and mobile-first UI/prose QA. |
| [ai-growth-ops](https://github.com/duycaoxyz/ai-growth-ops) | Multi-source CRM and outreach pipelines (Telegram MTProto, DocSend joins, Fireflies transcripts, self-hosted SearXNG/Crawl4AI), autonomous pipeline audits, and Notion/AFFiNE sync. |
| [ai-video-pipeline](https://github.com/duycaoxyz/ai-video-pipeline) | Local 4K launch-film pipeline using HyperFrames HTML-to-video, beat-grid alignment, Qwen-Image stills, Wan 2.2 motion, and SeedVR2 upscaling. |

## Selected Systems

- **Hardware & 38-Model Benchmark Platform ([ai.duycao.xyz](https://ai.duycao.xyz/)):** Weekly automated pipeline tracking AU/USD GPU street pricing, OpenRouter rankings, and 228 verified Artificial Analysis and Epoch AI scores (including Mistral Large 4, Qwen4, Inkling 2, GPT-6.2, and Gemini 4).
- **IoT Telemetry & Tool-Calling "Ask the Data" Agent:** Live 15-minute sensor telemetry pipeline across 37,765 samples paired with a tool-grounded analyst agent (deterministic Python query tools, BOM weather data, prompt-injection-isolated search).
- **Eval-Gated Hybrid RAG:** SQLite FTS5 plus 1024-dim local GPU vector retrieval with reciprocal rank fusion (19 ms warm query), measured against a golden eval set with explicit refusal rules.
