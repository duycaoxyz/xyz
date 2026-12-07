# xyz

Full-stack AI engineering, rapid Proof-of-Value systems, sovereign local GPU inference, and open-weight model benchmarking built in Melbourne, Australia.

- Live hardware and 38-model benchmark platform: [ai.duycao.xyz](https://ai.duycao.xyz/)

![Fleet Architecture](assets/fleet-architecture.svg)

## Core Engineering Pillars

1. **Rapid Proof-of-Value & Tool-Calling Systems:** Full-stack Python (FastAPI) and web applications backed by deterministic tool-calling agents where LLMs never parse raw tabular dumps directly. Reference implementation with unit tests: [ask_the_data_fastapi](https://github.com/duycaoxyz/ai-deployment-playbook/tree/main/examples/ask_the_data_fastapi).
2. **Eval-Gated Hybrid RAG & QA Automation:** SQLite FTS5 + 1024-dim local GPU vector retrieval with Reciprocal Rank Fusion (19 ms warm query), explicit refusal gates when evidence is absent, degraded FTS-only fallback, and zero-dependency QA linters. Reference implementation + golden eval harness: [hybrid_rag_eval](https://github.com/duycaoxyz/ai-deployment-playbook/tree/main/examples/hybrid_rag_eval).
3. **Sovereign Local Inference & Open-Weight Benchmarking:** 4-container Proxmox cluster backed by dual AMD RX 7900 XTX GPUs (48 GB live VRAM) running `llama.cpp`, `hipfire`, and `Nib` (Mistral Large 4, Qwen4-35B-A3B abliterated, Inkling 2 Mini, Qwen3.6-35B at 259 tok/s), 8.8x weight-load speedup via hot SSD staging, 91% ROCm idle-power drop (106 W to 9 W), and 2x Tenstorrent Blackhole p150a accelerators on order for non-Nvidia/AMD sovereign AI in Australia.
4. **Multi-Agent Orchestration & Enterprise Boundaries:** OAuth 2.1 PKCE remote MCP servers, adversarial verification pipelines, prompt-injection-tagged external tool outputs, and strict per-entity container isolation.

![Local Inference Benchmarks](assets/local-benchmarks.svg)

## Public Repositories

| Repository | What is inside |
|---|---|
| [ai-deployment-playbook](https://github.com/duycaoxyz/ai-deployment-playbook) | Runnable FastAPI tool-calling analyst, SQLite FTS5 + vector hybrid RAG with golden eval harness, production playbooks, and zero-dependency Python QA linters (`prose_lint.py`, `site_lint.py`). |
| [sovereign-ai-stack](https://github.com/duycaoxyz/sovereign-ai-stack) | Dual-GPU Proxmox serving architecture, ROCm idle-power systemd tuning, Hermes agent routing configs, OAuth 2.1 PKCE MCP design, and self-hosted SearXNG/Crawl4AI retrieval stack. |
| [ai-growth-ops](https://github.com/duycaoxyz/ai-growth-ops) | Multi-source CRM and outreach pipelines (Telegram MTProto, DocSend joins, Fireflies transcripts, self-hosted SearXNG/Crawl4AI), autonomous pipeline audits, and Notion/AFFiNE sync. |
| [ai-video-pipeline](https://github.com/duycaoxyz/ai-video-pipeline) | Local 4K launch-film pipeline using HyperFrames HTML-to-video, beat-grid alignment, Qwen-Image stills, Wan 2.2 motion, and SeedVR2 upscaling. |

## 12-Month Local AI Acceleration

| Period | Milestone |
|---|---|
| Nov 2025 - Jan 2026 | Adopted Claude Code and standardised agentic engineering workflows, multi-agent verification, and automated QA linters. |
| Feb 2026 | Deployed autonomous agent gateways (Hermes) across daily research, RAG, and ops pipelines. |
| Jun - Oct 2026 | Scaled bare-metal local inference from a mini-PC and AMD Radeon R9700 eGPU to dual RX 7900 XTX GPUs (48 GB VRAM), benchmarking open-weight drops daily. |
| Nov - Dec 2026 | Shipped 38-model / 228-score automated benchmark tracker ([ai.duycao.xyz](https://ai.duycao.xyz/)) and ordered 2x Tenstorrent Blackhole p150a accelerators for sovereign AI in Australia. |
