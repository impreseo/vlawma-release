# VLAWMA `v0.1.1` — Release Notes (Windows Internal Prerelease)

**Product:** VLAWMA — *Your AI. Your Models. Your Workspace.*  
**Version:** `0.1.1` (`v0.1.1`)  
**Channel:** `alpha` (Internal Windows Prerelease)  
**Signing Status:** `UNSIGNED` (`updaterSigned: false`)  
**Platform:** Windows 10 / Windows 11 (64-bit, `x86_64`)  
**Build Date:** `2026-12-25`  
**Telemetry:** Zero external telemetry; local-first architecture.

> **Important:** This release is an **unsigned internal prerelease**. It is **not** a signed production release and must **not** be treated as final GA.

---

## Build Provenance

- **Source Commit:** `b40601f`
- **Build Environment:** GitHub Actions `windows-latest` CI pipeline (run `51731916587`)
- **Distribution Channel:** `impreseo/vlawma-release` (Windows EXE distribution only)

---

## Included Executables & SHA-256 Checksums

| File | Type | Size | SHA-256 |
|---|---|---|---|
| `Vlawma_0.1.1_x64-setup.exe` | NSIS Installer (Recommended) | `8,470,679` bytes (8.08 MiB) | `2FE1FCC5259AD24FD8EE6712AE0AD67FC5400B6A1B8EC60C21B44A656CB27862` |
| `vlawma.exe` | Standalone Binary* | `34,651,648` bytes (33.05 MiB) | `5C83E65806BFA4C1F0BDE99551E2F56CA2DC62B1541E9D7F6F2808CE9FD61A4E` |

\* *Standalone `vlawma.exe` requires `WebView2Loader.dll` in the same directory. Most users should install using **`Vlawma_0.1.1_x64-setup.exe`**.*

---

## Key Changes in `v0.1.1`

### Product Stabilization & Navigation Focus
- Streamlined the primary sidebar to core workspaces: **Home**, **Chat**, **Projects**, **Models**, **Activity**, and **System Monitor** (plus **Settings**).
- Withdrew **Code Studio** from the user-facing `v0.1.1` build to ensure a stable, dependable desktop experience.
- Preserved existing local SQLite WAL data (`%APPDATA%\vlawma\data\vlawma.sqlite`) without destructive migrations.

### Native Windows Experience & Installer Hardening
- Fixed the NSIS installer hook so temporary test installations no longer overwrite production Desktop or Start Menu shortcuts.
- Added native Windows clipboard integration (explicit user-initiated paste and copy without WebView2 clipboard permission prompts).
- Replaced browser-native right-click menus with custom VLAWMA context menus across editable inputs and workspaces.

### Release Pipeline Stabilization
- Stabilized the automated Windows release workflow on GitHub Actions using Node.js 22 and `pnpm@11.13.0` (`pnpm install --frozen-lockfile`).

---

## Verification & Open Release Gates

### Completed Prior to Publication
- Automated CI production build succeeded end-to-end (run `51731916587`).
- Published EXE artifacts verified byte-for-byte via SHA-256 against the CI build output.
- Frontend unit tests, Rust tests, and TypeScript lint passed in the release verification baseline.
- Local Windows installation integrity checks passed (x64 binary architecture, `WebView2Loader.dll` presence, valid Desktop & Start Menu shortcuts, SQLite database preservation).

### Pending Gates (Not Yet Completed)
- **Authenticode Code Signing:** No signing certificate is configured yet; binaries are unsigned.
- **Auto-Updater Signing:** `updaterSigned` is `false`; updater signing keys are not configured.
- **Clean-VM Certification:** Full install/launch/uninstall verification on a clean Windows 10/11 VM has not been completed.
- **Upgrade / Repair Matrix:** Cross-version upgrade and repair testing on varied Windows hardware is pending.
- **72-Hour Stability Soak:** Long-running stability soak testing has not been completed.
