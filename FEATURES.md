# VLAWMA Alpha Feature Matrix (`v0.1.0-alpha.1`)

This list matches the exact feature gates enforced in the Alpha application (`src/services/modules/registry.ts`).

---

## Available in Alpha (READY)

- **Home:** Command Center, Quick Capture, Daily Briefing, Focus Sessions, Global Search.
- **Chat:** Multi-turn streaming (Ollama, llama.cpp, BYOK cloud providers), image attachments, Edit/Regenerate, Stop/Cancel, SQLite persistence.
- **Projects:** Project containers, linked chats, documents, and scoped memory/RAG.
- **Tasks:** Task CRUD, priorities, due dates, Board / List / Calendar views.
- **Model Hub:** Installed model management, Hugging Face GGUF search, Ollama library discovery, GGUF inspection, runtime controls.
- **Downloads:** Concurrent download queue, pause/resume/cancel, SHA-256 verification.
- **Providers:** Opt-in OpenAI, Anthropic, Gemini, and custom OpenAI-compatible endpoint connections (Windows DPAPI key storage).
- **Agents:** Agent definitions, workspace tool registry, approval-gated execution loop, execution history.
- **Knowledge:** PDF/DOCX/text ingestion, SHA-256 deduplication, local chunking & RAG retrieval.
- **Memory:** Persistent facts, scopes, usage logs, privacy controls.
- **Prompt Studio:** Versioned prompt templates, `{{variable}}` interpolation, Send to Chat.
- **Mission Control:** Checkpointed multi-step missions (`model_inference`, `tool_step`, `agent_step`, `automation_step`, `synthesize_output`), pause/resume/cancel, approvals.
- **Automations:** Visual DAG workflow editor, validation, scheduler, folder-watch, and app-event triggers.
- **Activity:** Token usage analytics, local-calendar engagement heatmap, event timeline, benchmarks.
- **Integrations:** Outbound integrations (GitHub, Discord, Telegram, Custom API) with SSRF/approval guards.
- **System Monitor:** Real host CPU, RAM, GPU, storage, and operational logs.
- **Notifications:** Workspace alerts and event history.
- **Security Center:** Security policy toggles and audit ledger.
- **Settings:** Appearance (Obsidian Dark / Pearl Light), runtime endpoints, module visibility, backup/export, shortcuts.

---

## Available with Limitations (LIMITED)

- **Browser & Research:** Requires native desktop runtime for WebView2/outbound fetch; subject to SSRF/redirect protections.
- **Developer Center:** Requires native desktop runtime for contained PowerShell terminal, Git status/ops, and GitHub API calls.
- **Toolchains:** Host PATH compiler/runtime detection (desktop-only).
- **Marketplace:** Discovery-only catalog (Hugging Face GGUF + native toolchains); no direct plugin installer.
- **Extension Studio:** Manifest/bundle management UI.
- **Model Router (`Model Intelligence`):** Policy routing and evaluation UI; depends on configured local/cloud models.
- **Task Center:** Read-only unified monitor of agent executions and downloads.
- **Voice Studio:** Opt-in only; depends on physical audio hardware and local/browser speech endpoints.
- **Skills:** Local skill management and manifest parsing; remote discovery requires network access.

---

## Coming Soon (Gated in Alpha)

- **Multimodal Studio:** Locked behind Coming Soon gate.
- **Experiment Lab:** Locked behind Coming Soon gate.
- **Custom Space:** Locked behind Coming Soon gate.
- **Inbound Webhook Listener:** Unavailable in standalone Alpha build.

---

## Disabled / Removed from Alpha Navigation

- Legacy/orphaned combined hub components not wired into Alpha navigation.
- Non-functional Settings toggles (external telemetry and companion IPC pairing) are locked to prevent misleading state.

