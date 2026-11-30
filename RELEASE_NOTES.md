# VLAWMA Release Notes — `v0.1.0-alpha.1`

- **Release Version:** `0.1.0-alpha.1` (`0.1.0`)
- **Release Date:** 2026-11-30
- **Platform:** Windows x64 (Tauri 2 + Rust + WebView2 + React 19 + SQLite WAL)

---

## Introduction

Welcome to the first public Alpha release of **VLAWMA**. This build locks core desktop functionality for volunteer testing and packages both NSIS (`.exe`) and MSI (`.msi`) Windows installers.

---

## Major Working Capabilities

- **Chat & Multimodal Attachments:** Multi-turn streaming chat with Ollama, llama.cpp (external and VLAWMA-managed), and opt-in cloud providers; edit/regenerate turn consistency; image attachment transmission; stop/cancel mid-stream.
- **Model Hub & Downloads:** Hugging Face GGUF search, Ollama library discovery, isolated concurrent downloads with pause/resume/cancel, SHA-256 verification, and GGUF inspection.
- **Knowledge & RAG:** PDF/DOCX/text document ingestion, SHA-256 deduplication, local chunking, project-scoped grounding, and citation attribution.
- **Projects, Tasks & Home:** Command Center with Quick Capture, Daily Briefing (local calendar), focus timers, Kanban/List/Calendar task views, and project-scoped context.
- **Agents, Automations & Missions:** Approval-gated AI agents with workspace tools, visual DAG automation workflows with scheduler/folder-watch/app-event triggers, and checkpointed multi-step Mission Control (`model_inference`, `tool_step`, `agent_step`, `automation_step`, `synthesize_output`).
- **Activity, Analytics & System Monitor:** Real token usage metrics, local-calendar engagement heatmap, hardware/VRAM monitoring, and operational logs.
- **Security & Persistence:** SQLite WAL persistence, Windows DPAPI credential storage, SSRF/redirect protection on outbound fetches, read-only SQLite query guard, and workspace-contained terminal execution.

---

## Alpha Packaging & Freeze Highlights

- Added `ALPHA` release indicator in the sidebar header and accurate release summary in **Settings → About**.
- Gated incomplete stub modules (**Multimodal Studio**, **Experiment Lab**, **Custom Space**) behind a clean **Coming Soon** state across navigation, Command Palette, and Settings.
- Locked non-functional Settings controls (external telemetry toggle and companion IPC pairing) to prevent misleading state.

---

## Known Limitations

- **Limited Modules:** Browser & Research, Developer Center, Toolchains, Marketplace (discovery-only), Extension Studio, Model Router, Task Center, Voice Studio (opt-in), and Skills have known Alpha limitations (see [FEATURES.md](FEATURES.md)).
- **Coming Soon:** Multimodal Studio, Experiment Lab, Custom Space, and Inbound Webhook Listener are unavailable in Alpha.
- See [KNOWN_ISSUES.md](KNOWN_ISSUES.md) for the full list of non-blocking limitations.

