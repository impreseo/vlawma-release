<p align="center">
  <img src="branding/tsp-bradn.png" alt="Vlawma Logo" width="120" />
</p>

<h1 align="center">Vlawma â€” Windows Alpha (<code>v0.1.1-alpha.4</code>)</h1>

<p align="center">
  <a href="https://github.com/impreseo/vlawma-release/releases/tag/v0.1.1-alpha.4"><img src="https://img.shields.io/badge/Release-v0.1.1--alpha.4-FF6B2C.svg" alt="Alpha Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D4.svg" alt="Windows x64" />
  <img src="https://img.shields.io/badge/Architecture-Local--First-10B981.svg" alt="Local-First" />
  <img src="https://img.shields.io/badge/Telemetry-Zero%20External-111827.svg" alt="Zero External Telemetry" />
  <img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT" />
</p>

<p align="center">
  <strong>Your AI. Your Models. Your Workspace.</strong><br />
  A private, local-first Windows desktop AI workspace focused on local Ollama &amp; llama.cpp chat, BYOK cloud providers, model management, projects, tasks, autonomous missions, RAG knowledge, persistent memory, and real-time hardware &amp; usage analytics.
</p>

---

> **Alpha Release Notice:** This is a hardened controlled Alpha build (`v0.1.1-alpha.4`) of **Vlawma**. Please export a `.vlawma-backup` archive in **Settings â†’ Data & Backup** before testing critical data.

---

## Download & Install (Windows x64)

| Package | Format | Size | Notes |
|---|---|---|---|
| **[Vlawma_0.1.1_x64-setup.exe](installer/Vlawma_0.1.1_x64-setup.exe)** | NSIS Installer | 11.03 MiB | **Recommended** â€” per-user install, auto-bootstraps WebView2 if missing |
| **[Vlawma_0.1.1_x64_en-US.msi](installer/Vlawma_0.1.1_x64_en-US.msi)** | Windows MSI | 16.07 MiB | Standard Windows Installer package |

### Verify Checksums (`checksums.txt` / `SHA256SUMS.txt`)

```powershell
Get-FileHash .\installer\Vlawma_0.1.1_x64-setup.exe -Algorithm SHA256
Get-FileHash .\installer\Vlawma_0.1.1_x64_en-US.msi -Algorithm SHA256
```

Expected SHA-256 hashes are published in [checksums.txt](checksums.txt) and [SHA256SUMS.txt](SHA256SUMS.txt).

---

## System Requirements

- **OS:** Windows 10 (64-bit) or Windows 11 (64-bit)
- **WebView:** Microsoft Edge WebView2 Runtime (bootstrapped automatically by the NSIS installer)
- **RAM:** 8 GB minimum (16 GB+ recommended for 7Bâ€“8B local models)
- **Disk:** 2 GB+ free space for the app and SQLite WAL workspace (plus storage for local GGUF / Ollama models)

---

## Quick Start

1. **Install & Launch:** Run `Vlawma_0.1.1_x64-setup.exe` and open **Vlawma** from the Start Menu or Desktop shortcut.
2. **Connect a Local AI Runtime:**
   - **Ollama (Recommended):** Install [Ollama](https://ollama.com), run `ollama pull llama3.1:8b`, and Vlawma auto-detects it on `http://localhost:11434`.
   - **llama.cpp:** Point Vlawma to a local `llama-server.exe` and `.gguf` file in **Model Hub** / **Settings â†’ Runtime**.
3. **Explore Core Workspaces:** Start in **Home**, **Chat**, **Projects**, **Tasks**, **Model Hub**, **Downloads**, **Memory**, **Activity**, **System Monitor**, **Notifications**, and **Settings**.

---

## Release Documentation

| Document | Purpose |
|---|---|
| [RELEASE_NOTES.md](RELEASE_NOTES.md) | Highlights, architecture summary, and Alpha changes |
| [TESTER_GUIDE.md](TESTER_GUIDE.md) | Step-by-step walkthrough for volunteer Alpha testers |
| [FEATURES.md](FEATURES.md) | Full matrix of **Ready**, **Limited**, **Experimental**, and **Unavailable** features |
| [KNOWN_ISSUES.md](KNOWN_ISSUES.md) | Non-blocking Alpha limitations and gated capabilities |
| [FEEDBACK.md](FEEDBACK.md) | Bug report and usability feedback template |
| [checksums.txt](checksums.txt) | SHA-256 verification hashes for both installers |
| [release-manifest.json](release-manifest.json) | Machine-readable release manifest for `v0.1.1-alpha.4` |

---

## Privacy & Feedback

- **100% Local-First:** Vlawma contains **no external telemetry subsystem**. All chats, SQLite WAL data, memories, and analytics stay on your machine.
- **Report Bugs & Feedback:** Open an issue in this repository using the template in [FEEDBACK.md](FEEDBACK.md):
  **https://github.com/impreseo/vlawma-release/issues**

