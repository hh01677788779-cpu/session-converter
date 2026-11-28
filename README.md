<div align="center">
  <img src="app_logo.png" alt="Session Converter Logo" width="72" />
  <h1>Session Converter (v2.3.0)</h1>
  <p>Cross-platform AI coding session converter, Live Sync bridge, and automatic account-switch unlocker for Windows.</p>
</div>

---

## Download & Install (Windows)

1. Download **`Session.Converter.Setup.exe`** or **`Session_Converter_v2.3_Windows.zip`** from **[Releases](https://github.com/hh01677788779-cpu/session-converter/releases/latest)**.
2. Run **`Session.Converter.Setup.exe`** *(if Windows SmartScreen prompts for an unsigned freeware app: click **More info** -> **Run anyway**)*.
3. Install with one click (creates Desktop & Start Menu shortcuts and registers standard Windows Apps & Features uninstaller).

> **Windows 10 requirement:** Older Windows 10 machines need [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) (pre-installed on Windows 11).

---

## Supported Platforms

| Platform | Scan / Read | Convert Target | Live Sync | Account Unlock |
|---|:---:|:---:|:---:|:---:|
| **Antigravity IDE** | ✓ | — *(Handoff rule)* | ✓ | — |
| **Claude Code** (`~/.claude/projects`) | ✓ | ✓ | ✓ | ✓ *(Signature strip & parentUuid rewire)* |
| **Codex CLI / Desktop** (`~/.codex/sessions`) | ✓ | ✓ | ✓ | ✓ *(Rollout JSONL/ZST & SQLite state)* |
| **ZCode (Z.ai)** (`~/.zcode`) | ✓ | ✓ | ✓ | ✓ *(SQLite parts & task host recovery)* |
| **Kilo Code** (`~/.local/share/kilo/kilo.db`) | ✓ | ✓ | ✓ | ✓ *(SQLite reasoning/encrypted parts)* |
| **GitHub Copilot Chat** (VS Code workspace) | ✓ | ✓ | ✓ | — |

---

## Key Features (v2.3.0)

- **Convert & Resume Across Tools:** Convert conversation turns into native session formats with matching folder/project metadata and one-click resume commands.
- **Non-Destructive Live Sync:** Smart-appends new turns without overwriting existing history; exports `.agents/claude_sync_context.md` for Antigravity IDE and supports running in the Windows System Tray.
- **Acc Lock Status (`🔒 Locked` / `🔓 Ready`):** Scans local session files live so you can see immediately whether a session carries old account locks (`🔒 Locked`, clickable in 1 click) or is safe to resume on any account (`🔓 Ready`).
- **Auto-Unlock on Account Switch:** Automatically detects account switches across `Claude Code`, `Codex`, `ZCode`, and `Kilo` (ignoring routine token refreshes) and clears old account locks in-place while preserving `sessionId` and active Live Sync links. Toggleable in **Settings**.
- **100% Local & Private:** Runs completely offline on your PC with Edge WebView2. Zero telemetry, zero external uploads.

---

## Documentation & Legal

- Setup & usage steps: see [QUICK_START.txt](QUICK_START.txt)
- Freeware license terms: see [LICENSE.txt](LICENSE.txt)
- Third-party open-source notices: see [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)
