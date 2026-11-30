<p align="center">
  <img src="branding/tsp-bradn.png" alt="VLAWMA Logo" width="120" />
</p>

<h1 align="center">VLAWMA — Windows Alpha (<code>v0.1.0-alpha.1</code>)</h1>

<p align="center">
  <a href="https://github.com/impreseo/vlawma-release/releases/tag/v0.1.0-alpha.1"><img src="https://img.shields.io/badge/Release-v0.1.0--alpha.1-FF6B2C.svg" alt="Alpha Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D4.svg" alt="Windows x64" />
  <img src="https://img.shields.io/badge/Architecture-Local--First-10B981.svg" alt="Local-First" />
  <img src="https://img.shields.io/badge/Telemetry-Zero%20External-111827.svg" alt="Zero External Telemetry" />
  <img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT" />
</p>

<p align="center">
  <strong>Your AI. Your Models. Your Workspace.</strong><br />
  A private, local-first Windows desktop AI workspace combining local models, BYOK cloud providers, project-scoped RAG, agents, automations, and autonomous missions.
</p>

---

> **Alpha Release Notice:** This is the first public Alpha build of VLAWMA for volunteer testing. Core local workflows are functional and feature-locked, while incomplete modules are clearly gated as **Coming Soon**. Please export backups before testing critical data.

---

## Download & Install (Windows x64)

| Package | Format | Size | Notes |
|---|---|---|---|
| **[VLAWMA_0.1.0_x64-setup.exe](installer/VLAWMA_0.1.0_x64-setup.exe)** | NSIS Installer | 8.33 MiB | **Recommended** — per-user install, auto-bootstraps WebView2 if missing |
| **[VLAWMA_0.1.0_x64_en-US.msi](installer/VLAWMA_0.1.0_x64_en-US.msi)** | Windows MSI | 12.08 MiB | Standard Windows Installer package |

### Verify Checksums (`checksums.txt`)

```powershell
Get-FileHash .\installer\VLAWMA_0.1.0_x64-setup.exe -Algorithm SHA256
Get-FileHash .\installer\VLAWMA_0.1.0_x64_en-US.msi -Algorithm SHA256
```

Expected SHA-256 hashes are published in [checksums.txt](checksums.txt).

---

## System Requirements

- **OS:** Windows 10 (64-bit) or Windows 11 (64-bit)
- **WebView:** Microsoft Edge WebView2 Runtime (bootstrapped automatically by the NSIS installer)
- **RAM:** 8 GB minimum (16 GB+ recommended for 7B–8B local models)
- **Disk:** 2 GB+ free space for the app and SQLite WAL workspace (plus storage for local GGUF / Ollama models)

---

## Quick Start

1. **Install & Launch:** Run `VLAWMA_0.1.0_x64-setup.exe` and open **VLAWMA** from the Start Menu or Desktop shortcut.
2. **Connect an AI Runtime:**
   - **Ollama (Recommended):** Install [Ollama](https://ollama.com), run `ollama pull llama3.1:8b`, and VLAWMA auto-detects it on `http://localhost:11434`.
   - **llama.cpp:** Point VLAWMA to a local `llama-server.exe` and `.gguf` file in **Model Hub** / **Settings → Runtime**.
   - **Cloud Providers (Opt-In):** Add OpenAI, Anthropic, Gemini, or OpenAI-compatible API keys in **Providers** (encrypted with Windows DPAPI).
3. **Explore Core Workspaces:** Start in **Home**, **Chat**, **Projects**, **Tasks**, **Knowledge**, **Agents**, **Automations**, and **Mission Control**.

---

## Release Documentation

| Document | Purpose |
|---|---|
| [RELEASE_NOTES.md](RELEASE_NOTES.md) | Highlights, architecture summary, and Alpha freeze changes |
| [TESTER_GUIDE.md](TESTER_GUIDE.md) | Step-by-step walkthrough for volunteer Alpha testers |
| [FEATURES.md](FEATURES.md) | Full matrix of **Ready**, **Limited**, **Coming Soon**, and **Disabled** features |
| [KNOWN_ISSUES.md](KNOWN_ISSUES.md) | Non-blocking Alpha limitations and gated capabilities |
| [FEEDBACK.md](FEEDBACK.md) | Bug report and usability feedback template |
| [checksums.txt](checksums.txt) | SHA-256 verification hashes for both installers |

---

## Privacy & Feedback

- **100% Local-First:** VLAWMA contains **no external telemetry subsystem**. All chats, SQLite WAL data, documents, and analytics stay on your machine unless you explicitly use a cloud API key or web research.
- **Report Bugs & Feedback:** Open an issue in this repository using the template in [FEEDBACK.md](FEEDBACK.md):
  **https://github.com/impreseo/vlawma-release/issues**
