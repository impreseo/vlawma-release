# VLAWMA Alpha Feature Matrix (`v0.1.0-alpha.3`)

Only verified, real-time, core workspaces are unlocked in Alpha (`src/services/modules/registry.ts`). All secondary or in-progress modules are locked behind **Coming Soon**.

---

## Unlocked in Alpha (READY — Core Real-Time)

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
- **Mission Control:** Checkpointed multi-step missions (`model_inference`, `tool_step`, `agent_step`, `automation_step`, `synthesize_output`), pause/resume/cancel, approvals.
- **Automations:** Visual DAG workflow editor, validation, scheduler, folder-watch, and app-event triggers.
- **Activity:** Token usage analytics, local-calendar engagement heatmap, event timeline, benchmarks.
- **System Monitor:** Real host CPU, RAM, GPU, storage, and operational logs.
- **Notifications:** Workspace alerts and event history.
- **Security Center:** Security policy toggles and audit ledger.
- **Settings:** Appearance (Obsidian Dark / Pearl Light), runtime endpoints, module visibility, backup/export, shortcuts.

---

## Disabled by Default (Opt-In Limited)

- **Voice Studio:** Disabled by default; opt-in only for users with physical microphone hardware and speech endpoints.

---

## Locked (Coming Soon in Alpha)

- **Browser & Research**
- **Developer Center**
- **Toolchains**
- **Integrations & Inbound Webhook Listener**
- **Marketplace**
- **Extension Studio**
- **Model Router**
- **Task Center**
- **Prompt Studio**
- **Skills**
- **Multimodal Studio**
- **Experiment Lab**
- **Custom Space**
