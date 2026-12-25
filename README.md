<p align="center">
  <img src="branding/tsp-bradn.png" alt="VLAWMA Logo" width="120" />
</p>

<h1 align="center">VLAWMA — Windows Distribution (<code>v0.1.1</code>)</h1>

<p align="center">
  <a href="https://github.com/impreseo/vlawma-release/releases/tag/v0.1.1"><img src="https://img.shields.io/badge/Prerelease-v0.1.1-FF6B2C.svg" alt="Prerelease v0.1.1" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D4.svg" alt="Windows x64" />
  <img src="https://img.shields.io/badge/Architecture-Local--First-10B981.svg" alt="Local-First" />
  <img src="https://img.shields.io/badge/Signing-Unsigned%20Internal-F59E0B.svg" alt="Unsigned Internal Build" />
  <img src="https://img.shields.io/badge/Telemetry-Zero%20External-111827.svg" alt="Zero External Telemetry" />
</p>

<p align="center">
  <strong>Your AI. Your Models. Your Workspace.</strong><br />
  A private, local-first native Windows desktop AI workspace built with Tauri 2, Rust, React, TypeScript, SQLite (WAL), and local inference runtimes (Ollama &amp; llama.cpp).
</p>

---

> **Internal Prerelease Notice:** `v0.1.1` is an **unsigned internal prerelease** (`channel: alpha`) for Windows 10/11 x64. It has **not** completed Authenticode code signing, updater signing, clean-VM validation, cross-version upgrade testing, or a 72-hour stability soak. Please back up your workspace data in **Settings → Data & Backup** before testing.

---

## Download (Windows x64)

Download binaries from the **[v0.1.1 GitHub Release](https://github.com/impreseo/vlawma-release/releases/tag/v0.1.1)**:

| File | Type | Size | SHA-256 | Notes |
|---|---|---|---|---|
| **[Vlawma_0.1.1_x64-setup.exe](https://github.com/impreseo/vlawma-release/releases/download/v0.1.1/Vlawma_0.1.1_x64-setup.exe)** | NSIS Installer | `8,470,679` bytes (8.08 MiB) | `2FE1FCC5259AD24FD8EE6712AE0AD67FC5400B6A1B8EC60C21B44A656CB27862` | **Recommended** — bundles `WebView2Loader.dll` and bootstraps WebView2 Runtime if missing |
| **[vlawma.exe](https://github.com/impreseo/vlawma-release/releases/download/v0.1.1/vlawma.exe)** | Standalone Executable | `34,651,648` bytes (33.05 MiB) | `5C83E65806BFA4C1F0BDE99551E2F56CA2DC62B1541E9D7F6F2808CE9FD61A4E` | Raw binary only — requires `WebView2Loader.dll` alongside it in the same directory |

### Verify Checksums

```powershell
Get-FileHash .\Vlawma_0.1.1_x64-setup.exe -Algorithm SHA256
Get-FileHash .\vlawma.exe -Algorithm SHA256
```

Expected hashes are also listed in [SHA256SUMS.txt](SHA256SUMS.txt) and [checksums.txt](checksums.txt).

> **Important:** Because this prerelease is **unsigned**, Windows Defender SmartScreen may display an *"Unknown publisher"* warning. Verify the SHA-256 hash above before running. Never disable Windows Defender or antivirus protection to run an installer. See [SECURITY.md](SECURITY.md) for details.

---

## System Requirements

- **OS:** Windows 10 (64-bit) or Windows 11 (64-bit)
- **WebView:** Microsoft Edge WebView2 Runtime (bootstrapped automatically by `Vlawma_0.1.1_x64-setup.exe`)
- **RAM:** 8 GB minimum (16 GB+ recommended for 7B–8B local models)
- **Storage:** 2 GB+ free disk space for the app and SQLite database (plus space for local AI models)
- **Local AI Runtime:** [Ollama](https://ollama.com) (recommended, `http://localhost:11434`) or a local `llama-server.exe` + `.gguf` model

---

## Quick Start

1. Download **`Vlawma_0.1.1_x64-setup.exe`** from the [v0.1.1 release page](https://github.com/impreseo/vlawma-release/releases/tag/v0.1.1) and verify its SHA-256 hash.
2. Run the installer and launch **Vlawma** from the Desktop or Start Menu shortcut.
3. Install [Ollama](https://ollama.com) and pull a model (for example, `ollama pull llama3.1:8b`), or configure a local `llama.cpp` server in **Models** / **Settings**.
4. Open **Home**, **Chat**, **Projects**, **Models**, **Activity**, or **System Monitor**.

For full setup, upgrade, troubleshooting, and uninstall instructions, see [INSTALLATION.md](INSTALLATION.md).

---

## Core Workspaces in `v0.1.1`

- **Home:** Greeting, live runtime status, Quick Ask prompt composer, recent conversations, and shortcuts.
- **Chat:** Multi-turn streaming with local models, attachments, citations, edit/regenerate, stop/cancel, and SQLite persistence.
- **Projects:** Project containers with linked conversations and scoped context.
- **Models:** Local model discovery, management, and runtime configuration (Ollama / llama.cpp).
- **Activity:** Usage analytics, token metrics, and local event history.
- **System Monitor:** Live host CPU, memory, GPU, storage telemetry, and operational logs.
- **Settings:** Obsidian Dark and Pearl Light themes, runtime endpoints, backups, and diagnostics.

> Note: **Code Studio** has been withdrawn from the `v0.1.1` user-facing build to focus this prerelease on core stability.

---

## Documentation

| Document | Purpose |
|---|---|
| [INSTALLATION.md](INSTALLATION.md) | Step-by-step installation, runtime setup, troubleshooting, and uninstall guide |
| [RELEASE_NOTES.md](RELEASE_NOTES.md) | Release summary, build provenance, SHA-256 table, and open release gates |
| [FEATURES.md](FEATURES.md) | Overview of workspaces included in `v0.1.1` |
| [KNOWN_ISSUES.md](KNOWN_ISSUES.md) | Current prerelease limitations and pending validation items |
| [SECURITY.md](SECURITY.md) | Security policy, unsigned build disclosure, and vulnerability reporting |
| [TESTER_GUIDE.md](TESTER_GUIDE.md) | Verification walkthrough for internal prerelease testers |
| [FEEDBACK.md](FEEDBACK.md) | Bug report and feedback template |
| [SHA256SUMS.txt](SHA256SUMS.txt) | SHA-256 verification hashes for `v0.1.1` executables |
| [checksums.txt](checksums.txt) | Alternate checksum list for `v0.1.1` executables |

---

## Privacy & Support

- **Local-First & Zero External Telemetry:** Your conversations, projects, settings, and SQLite database stay locally on your device (`%APPDATA%\vlawma\data\vlawma.sqlite`).
- **Issues & Feedback:** Report bugs using the template in [FEEDBACK.md](FEEDBACK.md) at [impreseo/vlawma-release/issues](https://github.com/impreseo/vlawma-release/issues).
