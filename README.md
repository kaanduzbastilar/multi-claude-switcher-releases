# Multi-Claude Switcher

**English** · [Türkçe](README.tr.md) &nbsp; / &nbsp; [Releases](https://github.com/kaanduzbastilar/multi-claude-switcher-releases/releases) · [Report a bug or suggest a feature](https://github.com/kaanduzbastilar/multi-claude-switcher-releases/issues/new/choose)

Keep Claude Desktop accounts in separate profiles on Windows and macOS. Sync local Code conversations between the profiles you choose.

**Availability** · The first public build is in preparation. To get notified, select **Watch → Custom → Releases** on GitHub.

<img src="assets/profiles.png" width="396" alt="App preview using sample accounts" />

## Install

Install [Claude Desktop](https://claude.com/download) and sign in first.

| Platform | File to choose under Releases |
|---|---|
| Windows x64 | Run the `_windows_setup.exe` installer. WebView2 is required. |
| macOS · Apple Silicon and Intel | Extract `_macos.zip` and move the app to Applications. |

## Profiles and Code sync

1. Open Switcher from the system tray or menu bar. Choose English or Turkish under **Settings → Language**.
2. Select **Add another account** to sign in. Save your work before switching. Switcher closes Claude and reopens it with the chosen profile.
3. Verify profiles and enable **Auto Sync** only if these accounts may share project data. Sync covers local Code history on the same computer. Chat and Cowork are outside its scope.

## Privacy and message delivery

With sync enabled, conversations, tool output and queued messages can move to other verified profiles. Switching accounts can send a continuation request for an interrupted task and release queued messages. This can consume usage on the destination account. On macOS, delivery requires Accessibility access. Check the destination conversation before resending anything. Leave sync off for projects that must remain separate.

## Verify your download

Compare the SHA-256 of your download with the matching line in `SHA256SUMS.txt` on the release. Replace the sample filename with your download in `Get-FileHash .\file.zip -Algorithm SHA256` on Windows or `shasum -a 256 file.zip` on macOS.

Independent software, unaffiliated with Anthropic. This repository hosts downloads and support. Keep account details, conversations and raw logs out of public issues.
