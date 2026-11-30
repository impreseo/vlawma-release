# VLAWMA — Windows Alpha (`v0.1.0-alpha.1`)

**VLAWMA** is a private, local-first Windows desktop AI workspace combining local model inference, BYOK cloud provider connections, project-scoped knowledge/RAG, agents, automations, autonomous missions, and developer tooling.

> **Alpha Notice:** This is an early Alpha release intended for volunteer testing. Core local workflows are functional, while several secondary modules are marked **Limited** or **Coming Soon**. Do not rely on Alpha builds as your sole copy of critical data without exporting backups.

---

## Windows Requirements

- **OS:** Windows 10 (64-bit) or Windows 11 (64-bit)
- **WebView:** Microsoft Edge WebView2 Runtime (the NSIS installer bootstraps WebView2 automatically if missing)
- **Memory:** 8 GB RAM minimum (16 GB+ recommended for 7B–8B local models)
- **Storage:** 2 GB+ free disk space for the application and SQLite workspace data (plus space for local GGUF / Ollama models)

---

## Download & Install

Two Windows installers are included in `installer/`:

1. **`installer/VLAWMA_0.1.0_x64-setup.exe`** (Recommended — NSIS per-user installer)
   - Double-click `VLAWMA_0.1.0_x64-setup.exe` and follow the setup prompts.
   - Installs for the current Windows user without requiring system-wide elevation.
2. **`installer/VLAWMA_0.1.0_x64_en-US.msi`** (MSI installer)
   - Alternative Windows Installer package for standard MSI deployment.

Verify file integrity before installing using `checksums.txt`:

```powershell
Get-FileHash .\installer\VLAWMA_0.1.0_x64-setup.exe -Algorithm SHA256
```

---

## Launching & First-Use Setup

1. Launch **VLAWMA** from the Start Menu or Desktop shortcut.
2. On first launch, VLAWMA initializes a local SQLite database (WAL mode) inside your Windows AppData directory.
3. **Local AI Runtime Setup (Required for Local Inference):**
   - **Ollama (Recommended):** Install [Ollama for Windows](https://ollama.com), start it, and pull a model (e.g., `ollama pull llama3.1:8b`). VLAWMA automatically detects Ollama on `http://localhost:11434`.
   - **llama.cpp (`llama-server.exe`):** Configure an external or managed `llama-server.exe` binary and `.gguf` model in **Model Hub** / **Settings → Runtime**.
   - **Cloud Providers (Optional, Opt-In):** Add your own OpenAI, Anthropic, Gemini, or OpenAI-compatible endpoint keys in **Providers** (stored encrypted via Windows DPAPI).

---

## Privacy & Alpha Limitations

- **Local-First & Zero Telemetry:** VLAWMA includes **no external telemetry subsystem**. Prompts, documents, and usage analytics stay on your machine unless you explicitly configure a cloud API provider or web research.
- **Alpha Scope:** Incomplete features (**Multimodal Studio**, **Experiment Lab**, **Custom Space**, and **Inbound Webhook Listener**) are locked as **Coming Soon** in this Alpha. See [FEATURES.md](FEATURES.md) and [KNOWN_ISSUES.md](KNOWN_ISSUES.md).

---

## Reporting Feedback

Please report bugs and usability feedback using the template in [FEEDBACK.md](FEEDBACK.md) via the public Alpha release repository:

- **Public Alpha Repository:** https://github.com/impreseo/vlawma-release

