# VLAWMA `v0.1.1` — Installation Guide (Windows x64)

## 1. Choose the Right Download

Download from the **[v0.1.1 GitHub Release](https://github.com/impreseo/vlawma-release/releases/tag/v0.1.1)**:

- **Recommended:** **`Vlawma_0.1.1_x64-setup.exe`** — Installs VLAWMA per-user, creates Desktop and Start Menu shortcuts, includes `WebView2Loader.dll`, and automatically bootstraps Microsoft Edge WebView2 Runtime if it is missing.
- **Standalone binary:** **`vlawma.exe`** — Provided for inspection or manual replacement only. On Windows, `vlawma.exe` **requires `WebView2Loader.dll` in the same directory**. Launching it by itself in an empty folder will fail to start.

## 2. Verify File Integrity

Before running the installer, verify its SHA-256 hash in PowerShell:

```powershell
Get-FileHash .\Vlawma_0.1.1_x64-setup.exe -Algorithm SHA256
```

Expected hash:

- `Vlawma_0.1.1_x64-setup.exe`: `2FE1FCC5259AD24FD8EE6712AE0AD67FC5400B6A1B8EC60C21B44A656CB27862`
- `vlawma.exe`: `5C83E65806BFA4C1F0BDE99551E2F56CA2DC62B1541E9D7F6F2808CE9FD61A4E`

## 3. Install VLAWMA

1. Run `Vlawma_0.1.1_x64-setup.exe`.
2. Because this prerelease is **unsigned**, Windows Defender SmartScreen may show an *"Unknown publisher"* prompt. Only proceed after verifying the SHA-256 hash above and confirming you downloaded the file from `https://github.com/impreseo/vlawma-release`. Do **not** disable Windows Defender.
3. Follow the installer prompts. By default, VLAWMA installs to:
   `%LOCALAPPDATA%\Vlawma\vlawma.exe`
4. Launch **Vlawma** from the Start Menu or Desktop shortcut.

## 4. Connect a Local AI Runtime

### Option A: Ollama (Recommended)

1. Download and install Ollama from [https://ollama.com](https://ollama.com).
2. Pull a model in a terminal:
   ```powershell
   ollama pull llama3.1:8b
   ```
3. Make sure Ollama is running (`http://127.0.0.1:11434`). VLAWMA detects it automatically.

### Option B: llama.cpp

1. Open **Models** or **Settings → Runtime** inside VLAWMA.
2. Configure your local `llama-server.exe` path and `.gguf` model file.

## 5. Where Your Data Is Stored

- **Active SQLite Database (WAL mode):** `%APPDATA%\vlawma\data\vlawma.sqlite`
- **Legacy Workspace Path (if present):** `%APPDATA%\Vlawma\workspace.sqlite3` (never deleted automatically)
- **Backups:** Use **Settings → Data & Backup** to export a backup archive before upgrading or testing prereleases.

## 6. Uninstalling

1. Open **Windows Settings → Apps → Installed apps**.
2. Search for **Vlawma** and select **Uninstall**.
3. Your user database under `%APPDATA%\vlawma\data\` is preserved unless you delete it manually.

## 7. Troubleshooting

### `WebView2Loader.dll` was not found
- Ensure you installed using `Vlawma_0.1.1_x64-setup.exe` rather than running a standalone `vlawma.exe` without `WebView2Loader.dll` beside it.
- Verify your Desktop and Start Menu shortcuts point to `%LOCALAPPDATA%\Vlawma\vlawma.exe`.

### No models appear in Chat or Models
- Confirm Ollama is running (`ollama list` in PowerShell) or verify your `llama.cpp` server endpoint in **Settings → Runtime**.

### Window fails to render
- Ensure **Microsoft Edge WebView2 Runtime** is installed and up to date. Running `Vlawma_0.1.1_x64-setup.exe` bootstraps it if missing.
