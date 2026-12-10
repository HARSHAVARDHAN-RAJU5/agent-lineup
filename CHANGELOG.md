# Changelog

## 0.1.2 (in progress)

- **Test scores:** a test edited together with its code file will score LOW instead of MED.
- **Test names:** Kotlin, Java and C++ test files (like `ParserTest.kt`) will link to their code file.
- **Usage log:** test edits are counted under their own rule type, not "other".
- **Session start on Windows:** fix a hook error when two sessions start at once.
- **Build files:** `build.gradle`, `settings.gradle`, `CMakeLists.txt` and `AndroidManifest.xml` count as config: MED, and Scope checks them.
- **Report and export:** count how often the agent said it changed a file that didn't change.
- **Handoff file:** lineup keeps a short summary of the session for the next agent session, without using AI tokens.

### Known issues (found in 0.1.1)

- **Branch switch:** lineup treats it as a commit. Rollback can then restore the wrong version and lose your own uncommitted edits.
- **C++ and Kotlin tests:** some removed checks, deleted tests and added skips get MED instead of HIGH.
- **Committed changes:** a risky file edited and committed in the same reply gets no ⚠ warning, and Scope and Claims don't check it.
- **End of reply on Windows:** the hook can fail with a PermissionError, so a warning may be missed.
- **Deleted functions:** in C++ and Kotlin, deleting a function that's still used gets LOW instead of HIGH.
- **Test files:** some C++ and Kotlin tests outside a test folder count as normal code, and every file inside one counts as a test.
- **False auth flags:** a file can get HIGH only because its name has "session".
- **Export:** resumed sessions count as new ones, and AI tokens look too low.

## 0.1.1 (2026-11-14)

- **Codex on Windows:** the hooks failed with "exit code 1", because Codex runs them in PowerShell 5.1, which rejects `||`. On Windows, `lineup init` now writes them as `cmd /c "lineup hook … || echo {}"`. Running `init` again replaces the 0.1.0 lines instead of adding a second set, and `init --remove` removes both forms. Claude Code hooks and Mac/Linux hooks are unchanged.
- **Junk files skipped:** files git ignores, plus caches and build output (`__pycache__/`, `*.pyc`, `*.pyo`, `node_modules/`, `.venv/`, `venv/`, `.pytest_cache/`, `.mypy_cache/`, `.DS_Store`) are no longer scored, shown, copied, sent to the AI or suggested for undo. `.env` and key files are still tracked even when git ignores them.
- **License:** `pyproject.toml` uses the SPDX `license = "MIT"` field.
- **Usage log:** each repo keeps `.git/lineup/log.jsonl`: sessions, active days, rules fired by type and risk, file types, rollbacks (with time after the flag), command runs, files changed per reply, AI summary time, tokens and failures, hook errors, init and remove, and agent, OS, Python and lineup versions. No file names, paths, code, branch names or commit messages. Capped at about 5 MB. Logging never slows or breaks a hook or command. It replaces `usage.json`.
- **`lineup note "..."`:** saves a tester note as typed, with secrets replaced by `[REDACTED]`. `lineup note --list` shows them.
- **`lineup report --export`:** writes `lineup-notes.md` in the repo root (summary, usage tables, notes), kept out of git and skipped by lineup. It starts with a reminder to read it before sending.
- **`lineup init --remove`:** after removing the hooks, offers to export your notes (Enter = yes), then to delete `.git/lineup/` (Enter = keep). Piped or with `--yes`, it does neither.
- **Scope:** at the end of a reply, a sensitive file (auth, config, CI or agent settings, env, database, packages, install scripts) that changed although your request never mentioned it goes straight to HIGH, with a note shown once. A go-ahead message ("yes", "ok continue") uses the request before it. Your messages are kept as words only, secrets hidden, forgotten at the next session, never logged.
- **Claims:** a sensitive file the agent changed but its last message never names goes straight to HIGH, with a note shown once. A file the agent says it changed but didn't gets a note only. The message is checked in memory and never saved. No message (Codex can send none): no check.
- **`lineup risky`** shows a Scope box and a Claims box, each only when there are hits. **`lineup dismiss <ID|file>`** says a flag was wrong: the file goes back to its rule score until it changes again. Dismissals are counted by file type in the usage log and the export.
- **Rollback messages** keep file names in their exact case (it printed "Auth.cpython-310.pyc").
- **Docs:** anything run with `!` inside the agent goes into its context, so the agent may comment on it. Use a second terminal to keep it quiet.

### Upgrading from 0.1.0

1. `pipx upgrade agent-lineup`
2. Run `lineup init` again in each repo (it replaces lineup's old hook lines).
3. Codex users: run `/hooks` in Codex to trust the changed hooks again.
