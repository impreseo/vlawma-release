# Vlawma Release Notes — `v0.1.0-alpha.5`

- **Release Version:** `0.1.0-alpha.5` (`0.1.0`)
- **Release Date:** 2026-11-30
- **Platform:** Windows x64 (Tauri 2 + Rust + WebView2 + React 19 + SQLite WAL)

---

## Major Working Capabilities

- **Chat:** Multi-turn streaming chat with Ollama and llama.cpp (external and Vlawma-managed); image attachment transmission; Edit/Regenerate turn consistency; Stop/Cancel mid-stream; SQLite WAL persistence.
- **Model Hub & Downloads:** Hugging Face GGUF search, Ollama library discovery, isolated concurrent downloads with pause/resume/cancel, SHA-256 verification, and GGUF inspection.
- **Home, Projects, Tasks & Memory:** Command Center with Quick Capture, Daily Briefing (local calendar), Focus timers, Kanban/List/Calendar task views, project containers, and persistent memory.
- **Activity & System Monitor:** Real token usage metrics, local-calendar engagement heatmap, hardware/VRAM monitoring, and operational logs.
- **Security & Persistence:** SQLite WAL persistence, Windows DPAPI credential storage, SSRF/redirect protection on outbound fetches, and read-only SQLite query guard.

---

## Alpha `v0.1.0-alpha.5` Improvements

- **Visible Locked Sidebar Items (`Coming Soon`):** All `Coming Soon` modules remain visible in the sidebar with a lock icon (`🔒`) and open the **Coming Soon** screen when clicked instead of being hidden.

- **Focused Core-Only Alpha Lock:** Locked `Providers`, `Agents`, `Knowledge`, `Mission Control`, `Automations`, `Security Center`, `Browser & Research`, `Developer Center`, `Toolchains`, `Integrations`, `Marketplace`, `Extension Studio`, `Model Router`, `Task Center`, `Prompt Studio`, `Skills`, `Multimodal Studio`, `Experiment Lab`, and `Custom Space` behind **Coming Soon**.
- **No Console Window Flashes:** Applied `CREATE_NO_WINDOW` across all Windows helper/probe processes.
- **Native Desktop Polish:** Disabled default WebView2 browser right-click menu (`Back / Refresh / Save as / Print / Share`), cleaned up Chat sidebar rows & dark-mode dropdowns, updated product branding casing to **Vlawma**, and fixed NSIS Desktop/Start Menu shortcut icon binding.

---

## Known Limitations

- Secondary and in-progress modules are locked as **Coming Soon** in Alpha (see [FEATURES.md](FEATURES.md) and [KNOWN_ISSUES.md](KNOWN_ISSUES.md)).
