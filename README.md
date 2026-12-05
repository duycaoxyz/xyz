# Duy Cao

Founder and hands-on AI deployment builder based in Melbourne, Australia. I design and ship sovereign local-model infrastructure, autonomous sales and CRM systems, hybrid RAG, and production agent workflows from bare-metal GPUs up to executive outcomes.

Live hardware and 33-model benchmark tracker: [ai.duycao.xyz](https://ai.duycao.xyz) | Playbooks and linters: [ai-deployment-playbook](https://github.com/duycaoxyz/ai-deployment-playbook)

![Production AI architecture spanning owned GPUs to frontier routing](assets/fleet-architecture.svg)

## Work systems (clients anonymised)

Production revenue automation and client AI deployments running across isolated Linux containers.

| System | What it runs | Measured outcome |
|---|---|---|
| Sales intelligence loop | Multi-source ingestion joining chat history, deck analytics, call transcripts, and search enrichment into CRM stages | 2,536 partners tracked; 247 active rooms swept twice daily by agents |
| Investor and outbound engine | Automated daily email batches, deck-engagement nudges, warm referrer mapping, and browser-agent outreach cohorts | 463 contacts joined across 173 rooms and 327 viewers |
| Autonomous CRM hygiene | Scheduled 6-hourly oneshot coding agent auditing deal velocity and flagging stale opportunities | Runs continuously with zero manual triage |
| Client AI deployments | 30-min ad enquiry attribution pipelines, sensor telemetry dashboards, booking/client portals, broker AI co-pilot, and RFQ apps | Shipped across engineering, services, and financial clients |

## Personal infrastructure

Self-hosted AI stack running 24/7 with zero cloud lock-in and 48 shared operational standards.

- **Always-on agents and voice:** Telegram gateway, persistent tmux bridge to coding agents, and local multimodal voice (LFM3-Omni 0.18s first audio, Whisper v3 turbo, Kokoro TTS).
- **Remote VM MCP v2.0:** Zero-dependency Node Streamable HTTP MCP server with OAuth 2.1 PKCE, 14 read/write tools, secret-path denylists, and async session spawning.
- **Zero-cost search and hybrid RAG:** Self-hosted SearXNG into CPU FlashRank into Crawl4AI Playwright extraction, paired with SQLite FTS5 + 1024-dim local GPU vector search (19 ms warm query, eval-gated).
- **Automated AI radar:** Weekly AU/USD hardware and 33-model benchmark tracker ([ai.duycao.xyz](https://ai.duycao.xyz)), daily Tenstorrent Discord/GitHub/HF watch summarized on local GPUs, and daily hardware price tracking.

## Local models and bare-metal GPUs

![Measured local GPU decode speeds and bare-metal engineering wins](assets/local-benchmarks.svg)

Compiled and benchmarked `llama.cpp` (`rdna-boosts`), `hipfire` (Rust RDNA kernels), and `Nib` (ROCm 7.2.4) across owned AMD RX 7900 XTX (48 GB live VRAM), Radeon AI PRO R9700 (32 GB), and owned 2x Tenstorrent Blackhole p150a cards. Tested LLMs include **Qwen4-35B-A3B abliterated** (live dual-card IQ4_XS multimodal), Inkling 2 Mini abliterated, Qwen3.6-35B, Qwen3.8-27B, Nemotron 3.5 30B (1M context), Gemma 4 26B, plus ComfyUI 4K media pipelines (Qwen-Image, MOSS-Image, Wan 2.2, SeedVR2).

## Open-source repositories

Everything I have built across infrastructure, growth ops, fleet standards, and local 4K video is split into focused public repos:

| Repo | Focus |
|---|---|
| [sovereign-ai-stack](https://github.com/duycaoxyz/sovereign-ai-stack) | Proxmox dual-GPU serving, Hermes + Telegram gateway, Grokbot voice-to-MCP, OAuth 2.1 remote MCP, self-hosted search and hybrid RAG |
| [ai-deployment-playbook](https://github.com/duycaoxyz/ai-deployment-playbook) | Fleet standards, RAG/workflow/security playbooks, and runnable zero-dependency Python QA linters (`prose_lint.py`, `site_lint.py`) |
| [ai-growth-ops](https://github.com/duycaoxyz/ai-growth-ops) | Anonymised Telegram MTProto pipeline classification, DocSend/CRM joins, X browser-agent cohorts, Notion/AFFiNE sync, and 6-hourly CRM audit agents |
| [ai-video-pipeline](https://github.com/duycaoxyz/ai-video-pipeline) | Code-driven 4K launch films: HyperFrames, beat-grid alignment, local Qwen-Image stills, Wan 2.2 motion, SeedVR2 4K upscaling |
