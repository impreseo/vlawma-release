# VLAWMA `v0.1.1` — Tester Guide

Thank you for testing the **VLAWMA `v0.1.1`** Windows internal prerelease. Please focus on the core workflows below and report issues via [impreseo/vlawma-release/issues](https://github.com/impreseo/vlawma-release/issues).

---

## 1. Download & Verify

1. Download **`Vlawma_0.1.1_x64-setup.exe`** from the [v0.1.1 GitHub Release](https://github.com/impreseo/vlawma-release/releases/tag/v0.1.1).
2. Verify SHA-256 in PowerShell:
   ```powershell
   Get-FileHash .\Vlawma_0.1.1_x64-setup.exe -Algorithm SHA256
   ```
   Expected: `2FE1FCC5259AD24FD8EE6712AE0AD67FC5400B6A1B8EC60C21B44A656CB27862`
3. Install VLAWMA and confirm both the Desktop and Start Menu shortcuts target `%LOCALAPPDATA%\Vlawma\vlawma.exe`.

---

## 2. Core Workflow Checks

1. **Startup & Themes:** Launch VLAWMA, toggle between **Obsidian Dark** and **Pearl Light** in **Settings**, restart the app, and confirm the theme persists.
2. **Models & Runtime:** Confirm **Ollama** (`http://127.0.0.1:11434`) or a local `llama.cpp` endpoint is detected in **Models**.
3. **Home (Quick Ask):** Submit a prompt from **Home** and verify it opens the conversation and streams a response.
4. **Chat:** Test multi-turn streaming, **Stop** cancellation, **Edit/Regenerate**, right-click **Copy / Paste / Paste as plain text**, and persistence across restart.
5. **Projects:** Create a project, link a conversation, restart VLAWMA, and verify data persists.
6. **Activity & System Monitor:** Verify real CPU/memory telemetry renders without errors.
7. **Uninstall Safety:** Verify uninstalling VLAWMA leaves `%APPDATA%\vlawma\data\vlawma.sqlite` intact.

---

## 3. Reporting Issues

Use the template in [FEEDBACK.md](FEEDBACK.md) and include your Windows version, RAM/GPU, AI runtime/model, and steps to reproduce. Never attach private API keys or personal database files.
