# FileBot Media Automation — repo map

Windows PowerShell watcher that runs FileBot on new media files and files them into a library. Public repository: keep paths, names and settings generic.

## Where things are

| Path | What |
|---|---|
| `MediaWatcher.ps1` | The watcher (`-Once`, `-DryRun` for safe tests) |
| `config.json` | Folders and options |
| `preset.groovy` | FileBot naming preset |
| `Install-StartupTask.ps1` / `Uninstall-StartupTask.ps1` | Scheduled Task at logon |

## Test

`powershell -NoProfile -ExecutionPolicy Bypass -File .\MediaWatcher.ps1 -Once -DryRun` first; then without `-DryRun`. See README sections 2 and 3.

## Rules

- Public repo: no personal paths, account names, licence keys or secrets.
- Always test with `-DryRun` before changing file moves.
- Workflow: branch from `main`, pull request.
