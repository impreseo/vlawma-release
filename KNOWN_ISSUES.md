# VLAWMA Known Issues & Alpha Limitations (`v0.1.0-alpha.1`)

## Critical / Blocking Issues
- None identified at Alpha release freeze (`npm run release:validate` passed all 7 gates).

---

## Non-Blocking Limitations

### Feature-Gated (Coming Soon in Alpha)
- **Multimodal Studio:** Locked as Coming Soon (use **Chat** image attachments for vision models).
- **Experiment Lab:** Locked as Coming Soon (no batch evaluation runner in Alpha).
- **Custom Space:** Locked as Coming Soon.
- **Inbound Webhook Listener:** No HTTP webhook listener server is embedded in this standalone desktop build; `webhook` triggers are unsupported.

### Functional with Known Limitations
- **UI Localization:** `Settings → Language & Locale` updates `<html lang>` and persists across restarts, but UI strings remain English in Alpha.
- **Companion IPC Bridge:** External device pairing / companion CLI bridge is unavailable in this standalone desktop build.
- **In-Flight Agent Approval Across Restart:** Completed/failed agent execution history persists in SQLite and interrupted `running` records are reconciled on restart, but mid-turn interactive `pendingApproval` prompts cannot be resumed after an app restart.
- **Developer Center Terminal:** `cd` persists within a terminal session inside the active workspace boundary, but each command still executes inside a fresh contained shell process (shell environment variables do not persist across commands).
- **Marketplace:** Discovery-only catalog for Hugging Face GGUF models and native toolchain detection; one-click plugin installation is not included.
- **Voice Studio:** Opt-in only; requires physical microphone hardware and compatible local/browser speech endpoints.
- **Skills:** Local skill import and manifest parsing work; remote skill discovery depends on external endpoint availability.

