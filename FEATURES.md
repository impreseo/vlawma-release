# VLAWMA Feature Overview (`v0.1.1` Windows Prerelease)

VLAWMA `v0.1.1` focuses on a streamlined, local-first desktop AI workspace built around the core verified modules below.

---

## Core Workspaces Included in `v0.1.1`

- **Home:** Time-aware greeting, live runtime availability status, Quick Ask prompt composer, recent conversations, and workspace shortcuts.
- **Chat:** Multi-turn streaming with local models (Ollama, llama.cpp), attachments, knowledge/citations, edit & regenerate, stop/cancel, draft persistence, and SQLite WAL history.
- **Projects:** Project containers for organizing linked conversations and context.
- **Models:** Local model discovery, installed model management, and runtime configuration.
- **Activity:** Token usage metrics, activity overview, and local event history.
- **System Monitor:** Live host CPU, memory, GPU, storage telemetry, and operational logs.
- **Settings:** Obsidian Dark and Pearl Light themes, runtime endpoints, data backup/export, and diagnostics.

---

## Native Windows Capabilities

- **Native Clipboard:** User-initiated copy, cut, paste, and paste-as-plain-text without browser clipboard permission prompts.
- **Custom Context Menus:** Consistent VLAWMA right-click menus replacing browser-native menus inside editable controls.
- **Local Persistence:** SQLite database in WAL mode (`%APPDATA%\vlawma\data\vlawma.sqlite`) preserved across uninstall and upgrades.

---

## Withdrawn / Deferred in `v0.1.1`

- **Code Studio:** Withdrawn from the `v0.1.1` user-facing build to prioritize core desktop stability.
- **Signed Auto-Updater:** Disabled/unsigned until signing keys are provisioned.
