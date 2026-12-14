# VLAWMA Windows Alpha â€” `v0.1.1-alpha.3` (`0.1.1`)

**Product:** VLAWMA â€” *Your AI. Your Models. Your Workspace.*  
**Channel:** `alpha` (Hardened Controlled Alpha Build Â· `UNSIGNED`)  
**Commit:** `3b29da7`  
**Telemetry:** Zero external telemetry; local-first and offline-first.

> **Important Notice:** This is a hardened **controlled Alpha** build (`v0.1.1-alpha.3`). Human internal Alpha testing across varied tester hardware has **not** yet been completed, and this release is **not** a Beta or production release.

---

## What Changed Since `v0.1.1-alpha.1`
1. **Security & IPC Boundary Hardening (Phase 3B):** Enforced trusted-main-window authorization across mutating Tauri IPC commands, hardened SQLite Explorer table restrictions, and tightened path/process containment.
2. **Release Integrity & Packaging Hardening (Phase 3C / 3C.1):** Configured pre-bundle Authenticode signing hooks (`bundle.windows.signCommand`), release manifest generation and SHA-256 verification, and Python audio worker preflight diagnostics.
3. **SQLite Reliability, Transactions & Recovery (Phase 3D):** Added `SAVEPOINT`-based transaction boundaries, `swap_and_restore_with` rollback preservation, pre-DDL future schema rejection, Migration 32 foreign-key/hot-query indexes, WAL exit checkpoints, and workspace relocation data preservation.
4. **Runtime Reliability & Cancellation Hardening (Phase 3E):** Fixed `llama.cpp` SSE trailing-buffer flush and unexpected EOF detection, Ollama and cloud provider connection-phase cancellation racing, Windows `JobGuard` cleanup, `spawn_blocking` isolation for subprocess tools, and async listener cleanup.
5. **Branding Cleanup:** Removed all 4MAC Studios branding, attribution, and publisher metadata across the application and installer configuration.

---

## Installation & Verification
- **OS:** Windows 10 (64-bit) or Windows 11 (64-bit) with Edge WebView2 (bootstrapped by NSIS installer if missing).
- **Local AI Runtimes:** Install **Ollama** (`http://127.0.0.1:11434`) or configure **llama.cpp** (`llama-server.exe` + `.gguf` weights).
- **Unsigned Installer Warning:** `signingStatus` is `UNSIGNED` (`updaterSigned: false`). Verify SHA-256 against `SHA256SUMS.txt` before running `Vlawma_0.1.1_x64-setup.exe` or `Vlawma_0.1.1_x64_en-US.msi`.


