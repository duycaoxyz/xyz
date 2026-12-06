# Duy Cao

Technology entrepreneur and Mechanical Engineering graduate based in Melbourne, Australia. 11+ years across enterprise partnerships, commercial banking, and early-stage product building (Commonwealth Bank, Banxa, Sky, functionSPACE), paired with hands-on AI systems engineering: production web applications, tool-calling client agents, eval-gated RAG, and bare-metal local GPU inference.

- Live hardware and 38-model benchmark tracker: [ai.duycao.xyz](https://ai.duycao.xyz/)
- Onchain prediction market beta application: [beta.functionspace.app](https://beta.functionspace.app/)
- LinkedIn: [linkedin.com/in/duycaoxyz](https://www.linkedin.com/in/duycaoxyz)

## 12-Month AI Acceleration

| Period | Milestone |
|---|---|
| Nov 2025 - Jan 2026 | Adopted Claude Code and rolled out agentic engineering across the full functionSPACE team within two months. |
| Feb 2026 | Deployed autonomous agent gateways (Hermes) across daily GTM, CRM, and research workflows. |
| Jun - Oct 2026 | Built bare-metal local inference from a mini-PC and AMD Radeon R9700 eGPU to dual RX 7900 XTX GPUs (48 GB VRAM), benchmarking frontier open-weight drops daily (Mistral Large 4, Qwen4-35B-A3B, Inkling 2 Mini). |
| Nov - Dec 2026 | Ordered 2x Tenstorrent Blackhole p150a accelerators to explore non-Nvidia/AMD hardware alternatives and help advance sovereign local AI in Australia. |

## Public Repositories

| Repository | Focus |
|---|---|
| [sovereign-ai-stack](https://github.com/duycaoxyz/sovereign-ai-stack) | 4-container Proxmox fleet on dual AMD RX 7900 XTX GPUs (`llama.cpp`, `hipfire`, `Nib`), 8.8x SSD weight-load speedup, 91% ROCm idle-power drop (106 W to 9 W), OAuth 2.1 PKCE MCP servers, and Tenstorrent Blackhole roadmap. |
| [ai-deployment-playbook](https://github.com/duycaoxyz/ai-deployment-playbook) | Production playbooks and zero-dependency Python linters for eval-gated hybrid RAG (SQLite FTS5 + 1024-dim local GPU vectors, 19 ms warm query), multi-agent verification, and mobile-first UI/prose QA. |
| [ai-growth-ops](https://github.com/duycaoxyz/ai-growth-ops) | Multi-source investor and partner CRM pipelines (Telegram MTProto, DocSend, Fireflies, self-hosted SearXNG/Crawl4AI), autonomous pipeline audits, and Notion/AFFiNE sync. |
| [ai-video-pipeline](https://github.com/duycaoxyz/ai-video-pipeline) | Local 4K launch-film pipeline using HyperFrames HTML-to-video, beat-grid alignment, Qwen-Image stills, Wan 2.2 motion, and SeedVR2 upscaling. |
| [xyz](https://github.com/duycaoxyz/xyz) | Architecture overview across local inference, enterprise deployments, and open-source benchmarks. |

## Selected Production Deployments

- **Onchain Prediction Market Beta ([beta.functionspace.app](https://beta.functionspace.app/)):** End-to-end onchain trading, deposits, real-time odds pricing, Simple/Pro trading views, ZeroDev passkey smart-account onboarding, and Arbitrum One volume tracking.
- **IoT Telemetry & Tool-Calling "Ask the Data" Agent:** Live 15-minute dataTaker facade sensor pipeline across 37,765 samples paired with a tool-grounded analyst agent (deterministic Python query tools, BOM weather data, prompt-injection-isolated search; flagged 4 miscalibrated probes and 3 dead channels).
- **Engineering Tender & Specification RAG:** Hybrid retrieval and drafting system over 1,000+ historical engineering projects, gated on a golden eval set with explicit refusal rules.
- **Hardware & 38-Model Benchmark Platform ([ai.duycao.xyz](https://ai.duycao.xyz/)):** Weekly automated pipeline tracking AU/USD GPU street pricing, OpenRouter rankings, and 228 verified Artificial Analysis and Epoch AI scores (including Mistral Large 4, Qwen4, Inkling 2, GPT-6.2, and Gemini 4).
