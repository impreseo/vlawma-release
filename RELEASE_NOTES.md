# VLAWMA Windows Alpha — `v0.1.1-alpha.4` (`0.1.1`)

**Product:** VLAWMA — *Your AI. Your Models. Your Workspace.*  
**Channel:** `alpha` (Hardened Controlled Alpha Build · `UNSIGNED`)  
**Commit:** `d548ed3`  
**Telemetry:** Zero external telemetry; local-first and offline-first.

> **Important Notice:** This is a hardened **controlled Alpha** build (`v0.1.1-alpha.4`). Human internal Alpha testing across varied tester hardware has **not** yet been completed, and this release is **not** a Beta or production release.

---

## What Changed Since `v0.1.1-alpha.3`
1. **Dedicated VLAWMA IDE Workspace (`ide`):** Added an AI-native desktop IDE with a lazy `Files` / `Search` / `Git` sidebar, multi-tab CodeMirror 6 + diff editor, interactive ConPTY `xterm.js` terminal (`SharedTerminalPanel`), `Problems` diagnostics parser (`tsc` / `cargo` / `python`), supervised `Processes & Output`, loopback `Preview`, and an independent `IDE AI Assistant`.
2. **VLAWMA Chat Coding Capabilities:** Preserved the existing Chat workspace while adding contextual repository connection (`ChatRepoPill`), `@file` mentions, `Code Agent` mode with `InlineToolApprovalCard`, `DiffReviewCard`, and on-demand `ChatDevDrawer`.
3. **Shared Rust Developer Core & Security:** Added SQLite Migration 33 (`dev_workspaces`, `dev_changesets`, `file_patch` tool), SHA-256 conflict-checked multi-file `ChangeSet` apply/revert, ConPTY `DevTerminalManager` (`portable-pty`), `DevProcessManager` with Windows `JobGuard` and scrubbed environment variables, and `validate_dev_workspace_root` boundary enforcement (allowing local verbatim paths while blocking UNC network shares, path traversal, symlinks/junctions, and protected system directories).

---

## Installation & Verification
- **OS:** Windows 10 (64-bit) or Windows 11 (64-bit) with Edge WebView2 (bootstrapped by NSIS installer if missing).
- **Local AI Runtimes:** Install **Ollama** (`http://127.0.0.1:11434`) or configure **llama.cpp** (`llama-server.exe` + `.gguf` weights).
- **Unsigned Installer Warning:** `signingStatus` is `UNSIGNED` (`updaterSigned: false`). Verify SHA-256 against `SHA256SUMS.txt` before running `Vlawma_0.1.1_x64-setup.exe` or `Vlawma_0.1.1_x64_en-US.msi`.
