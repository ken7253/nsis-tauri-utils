---
"nsis_process": patch
"nsis_tauri_utils": patch
---

Fix `RunAsUser` starting nothing when the installer runs elevated in session 0, for example from a scheduled task set to run whether the user is logged on or not. It now starts the program with the installer's own token there.
