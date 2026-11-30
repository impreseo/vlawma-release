# VLAWMA Alpha Tester Guide (`v0.1.0-alpha.1`)

Thank you for testing VLAWMA Alpha. Please focus testing on the **Ready** and **Limited** workflows below. Features marked **Coming Soon** are intentionally locked and do not need testing.

---

## 1. Installation & First Launch

1. Run `installer/VLAWMA_0.1.0_x64-setup.exe` (or `VLAWMA_0.1.0_x64_en-US.msi`).
2. Launch **VLAWMA** and verify the main window opens cleanly with the **ALPHA** badge in the sidebar.
3. Toggle between **Obsidian Dark** and **Pearl Light** themes in the topbar or **Settings → Appearance** and resize the window to confirm clean layout behavior.

---

## 2. Model & Runtime Setup

1. Ensure **Ollama** is running locally (e.g., `ollama pull llama3.1:8b`) or configure a `llama-server.exe` binary + GGUF model in **Model Hub**.
2. Open **Model Hub** and confirm your installed models appear.
3. Optional: Test downloading a small GGUF model and verify **Downloads** shows progress, pause/resume, cancel, and SHA-256 verification.

---

## 3. Chat Testing

1. Open **Chat** (`Ctrl+N` for a new conversation) and select an installed model.
2. Send a prompt and verify streaming output, token/speed metrics, and **Stop** mid-stream cancellation.
3. Test **Edit** and **Regenerate** on a previous message.
4. Restart VLAWMA and confirm your conversation history and active model persist.

---

## 4. Knowledge & Document Grounding

1. Open **Knowledge** and import a `.txt`, `.md`, `.pdf`, or `.docx` file.
2. Link the document to a **Project** or ground a **Chat** conversation on it.
3. Ask a question about the document and verify relevant context/citations are used.
4. Delete a document and verify it no longer influences new answers.

---

## 5. Projects, Tasks & Home

1. Use **Home → Quick Capture** to create a task and a note; verify they appear in **Tasks** and **Knowledge**.
2. Create a **Project**, assign tasks, and check **Tasks** Board/List/Calendar views.
3. Check the **Daily Briefing** card on **Home** for accurate task counts.

---

## 6. Agents, Automations & Missions

- **Agents:** Open **Agents**, run a task on an agent, and verify tool approval prompts and execution logs.
- **Automations:** Open **Automations**, run one of the built-in workflows manually, or test a schedule/folder-watch trigger. *(Note: Webhook triggers are not available in Alpha.)*
- **Mission Control:** Create a mission from a template, run it, test **Pause/Resume** or **Cancel**, and verify checkpoint recovery.

---

## 7. Reporting Bugs

When you encounter an issue:
1. Note the exact steps to reproduce, expected behavior, and actual behavior.
2. Check **Settings → Diagnostics** or **System Monitor → Logs** for relevant error messages (no secrets are logged).
3. Submit your report using the template in [FEEDBACK.md](FEEDBACK.md) at https://github.com/impreseo/vlawma-release.

