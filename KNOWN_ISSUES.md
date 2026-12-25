# VLAWMA Known Issues & Prerelease Limitations (`v0.1.1`)

## Release & Signing Status
- **Unsigned Executables:** `Vlawma_0.1.1_x64-setup.exe` and `vlawma.exe` are unsigned internal prerelease builds. Windows Defender SmartScreen may show an *"Unknown publisher"* warning. Verify SHA-256 hashes before running.
- **Unsigned Updater:** Auto-updater signing keys are not configured (`updaterSigned: false`).
- **Pending Validation Gates:** Clean Windows 10/11 VM certification, cross-version upgrade/repair matrix testing, and a 72-hour stability soak have not yet been completed.

---

## Packaging & Runtime Limitations
- **Standalone `vlawma.exe`:** Requires `WebView2Loader.dll` in the same folder. Always prefer `Vlawma_0.1.1_x64-setup.exe` for installation.
- **Local AI Runtime Required:** VLAWMA does not bundle model weights. Install [Ollama](https://ollama.com) or configure a local `llama-server.exe` + `.gguf` file for local inference.
- **Code Studio:** Intentionally withdrawn from the `v0.1.1` user-facing build.
- **Voice Features:** Require compatible local microphone hardware and speech endpoints.
- **Localization:** UI strings remain English in `v0.1.1`.
