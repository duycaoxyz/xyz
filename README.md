# xyz

Full-stack AI engineering, rapid Proof-of-Value systems, sovereign local GPU inference, and open-weight model benchmarking built in Melbourne, Australia.

- **Live full-stack AI PoV workbench (FastAPI + React/TS + SSE + RAG + Eval Gate):** [ai.duycao.xyz/pov/](https://ai.duycao.xyz/pov/) ([source](https://github.com/duycaoxyz/pov-workbench))
- **Live hardware and 38-model benchmark platform:** [ai.duycao.xyz](https://ai.duycao.xyz/)

![Fleet Architecture](assets/fleet-architecture.svg)

## Core Engineering Pillars

1. **Rapid Proof-of-Value, Data Pipelines & Tool-Calling Systems:** Full-stack Python (FastAPI, SQL) and web applications backed by deterministic tool-calling agents and audit-ready Bronze/Silver/Gold data pipelines with PII redaction and JSONL audit trails. CI-tested reference code: [ask_the_data_fastapi](https://github.com/duycaoxyz/ai-deployment-playbook/tree/main/examples/ask_the_data_fastapi) and [data_assurance_pipeline](https://github.com/duycaoxyz/ai-deployment-playbook/tree/main/examples/data_assurance_pipeline).
2. **Eval-Gated Hybrid RAG, QA & HITL Review:** SQLite FTS5 + 1024-dim local GPU vector retrieval with Reciprocal Rank Fusion (19 ms warm query), explicit refusal gates, golden eval harnesses (`rag-eval`, `hermes-eval`), Playwright multi-viewport QA (`site-qa` at 390/768/1440 px), split-screen HITL review (`notes-panel`), and zero-dependency linters. Reference code: [hybrid_rag_eval](https://github.com/duycaoxyz/ai-deployment-playbook/tree/main/examples/hybrid_rag_eval).
3. **Sovereign Local Inference & Open-Weight Benchmarking:** Dual AMD RX 7900 XTX GPUs running independent single-card replicas of `Qwen4-35B-A3B-Heretic-IQ4_XS` on `llama.cpp` `rdna-boosts` (`97fade1`, ROCm 7.2.4): Card A dedicated to interactive chat + 320K vision (132 tok/s short / 80 tok/s at 115K / 165.5 tok/s 2-slot agg) and Card B dedicated to a 3-slot `q8_0` `opencode` coding & subagent `llm-pool` (98-100 tok/s short / 80.5 tok/s at 115K / 2,718 tok/s prefill), plus local full-duplex voice (Whisper, Kokoro-82M, Moshi, MiniCPM-o 4.5). Separately, [ai.duycao.xyz](https://ai.duycao.xyz/) tracks 38 frontier and open-weight models (including Mistral Large 4, Qwen4 Max, Inkling 2, GPT-6.2, and Gemini 4).
4. **Agentic Engineering Platforms, Per-VM MCP (BYO-AI) & Governance:** Hermes gateway routing Telegram/Slack channels to local Qwen4 slots or Antigravity/Claude Code ([hermes_agy_bridge.py](https://github.com/duycaoxyz/sovereign-ai-stack/blob/main/scripts/hermes_agy_bridge.py), `agy-orchestrator.mjs` + `vm-index` FTS5), sandboxed async agent runtime guard ([agent_runtime_guard.py](https://github.com/duycaoxyz/sovereign-ai-stack/blob/main/scripts/agent_runtime_guard.py) with concurrency caps and JSONL audit logs), per-VM OAuth 2.1 PKCE Remote MCP servers so teammates connect using Claude, Grokbot, Gemini, or Cursor ([vm_mcp_server.py](https://github.com/duycaoxyz/sovereign-ai-stack/blob/main/scripts/vm_mcp_server.py)), GitOps drift checks (`fleet-standard-sync`), and Proxmox host resilience (`wan-cap`, `pve-mem-sentinel`, `pve-storage-sentinel`, `gpu-card-guard`, encrypted PBS backups).

![Local Inference Benchmarks](assets/local-benchmarks.svg)

## Public Repositories

| Repository | What is inside |
|---|---|
| [pov-workbench](https://github.com/duycaoxyz/pov-workbench) | **Live full-stack AI Proof-of-Value app** ([ai.duycao.xyz/pov/](https://ai.duycao.xyz/pov/)): FastAPI + React 19/TypeScript + Docker, SSE tool-calling IoT telemetry analyst, SQLite FTS5 + 1024-dim RAG with citations & refusal gate, live PII redaction, golden eval runner, and pluggable Mistral API / local `llama.cpp` synthesis. |
| [ai-deployment-playbook](https://github.com/duycaoxyz/ai-deployment-playbook) | Runnable FastAPI tool-calling analyst, SQLite FTS5 + vector hybrid RAG with golden eval harness, medallion data assurance pipeline, production playbooks, and zero-dependency Python QA linters (`prose_lint.py`, `site_lint.py`, `site-qa`). |
| [sovereign-ai-stack](https://github.com/duycaoxyz/sovereign-ai-stack) | Dual-GPU Proxmox single-card serving architecture, ROCm idle-power systemd tuning (106 W to 9 W), full-duplex local voice stack, `pve` host resilience, OAuth 2.1 PKCE MCP design, and self-hosted SearXNG/Crawl4AI retrieval. |
| [ai-growth-ops](https://github.com/duycaoxyz/ai-growth-ops) | Multi-source CRM and outreach pipelines (Telegram MTProto, DocSend joins, Fireflies transcripts, self-hosted SearXNG/Crawl4AI), autonomous pipeline audits, and Notion/AFFiNE sync. |
| [ai-video-pipeline](https://github.com/duycaoxyz/ai-video-pipeline) | Local 4K launch-film pipeline using HyperFrames HTML-to-video, beat-grid alignment, Qwen-Image stills, Wan 2.2 motion, and SeedVR2 upscaling. |

## 12-Month Local AI Acceleration & Hardware Roadmap

| Period | Milestone |
|---|---|
| Nov 2025 - Jan 2026 | Adopted Claude Code and standardised agentic engineering workflows, multi-agent verification, and automated QA linters. |
| Feb 2026 | Deployed autonomous agent gateways (Hermes) and persistent multi-VM orchestration across daily research, RAG, and ops pipelines. |
| Jun - Oct 2026 | Scaled bare-metal local inference from a mini-PC and AMD Radeon R9700 eGPU to dual RX 7900 XTX GPUs (independent single-card interactive + 3-slot `opencode` pool), solving 8.8x SSD load speedup and 91% ROCm idle-power drop. |
| Nov 2026 - Feb 2027 | Shipped 38-model / 228-score automated benchmark tracker ([ai.duycao.xyz](https://ai.duycao.xyz/)), expanding sovereign hardware with **2x Tenstorrent Blackhole p150a (64 GB)** and an ordered **Mac Studio M5 Ultra 256 GB** (arriving Feb 2027, 192 GB usable MLX memory cap). |
