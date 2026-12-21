# Multi-Claude Switcher

**English** · [Türkçe](README.tr.md) &nbsp; / &nbsp; [Releases](https://github.com/kaanduzbastilar/multi-claude-switcher-releases/releases) · [Report a bug or suggest a feature](https://github.com/kaanduzbastilar/multi-claude-switcher-releases/issues/new/choose)

Keep Claude Desktop accounts in separate profiles on Windows and macOS. Sync local Code conversations between the profiles you choose.

**[Download the latest release](https://github.com/kaanduzbastilar/multi-claude-switcher-releases/releases/latest)** · [Windows x64 installer · 0.16.0](https://github.com/kaanduzbastilar/multi-claude-switcher-releases/releases/download/v0.16.0/Multi-Claude-Switcher_0.16.0_windows_setup.exe) · [Universal macOS ZIP · 0.16.0](https://github.com/kaanduzbastilar/multi-claude-switcher-releases/releases/download/v0.16.0/Multi-Claude-Switcher_0.16.0_macos.zip)

<img src="assets/profiles.png" width="396" alt="App preview using sample accounts" />

## Install

Install [Claude Desktop](https://claude.com/download) and sign in first.

| Platform | File to choose under Releases |
|---|---|
| Windows x64 | Run the `_windows_setup.exe` installer. WebView2 is required. |
| macOS · Apple Silicon and Intel | Extract `_macos.zip` and move the app to Applications. |

The Windows installer is unsigned. The Mac app is ad hoc signed and has no Apple notarization.

## Updates

From 0.16.0 on, updates require no GitHub account. Windows checks at startup and every six hours and installs verified updates automatically. macOS checks on the same schedule and notifies you. Choose **Settings → Check for updates** to install an available update on either system. The Mac app needs a writable parent folder.

Coming from a private build? On Windows the old button needs GitHub CLI signed in with access to the private repository. Otherwise run the installer once over the old version. On Mac, quit Switcher and replace the old app once.

## Profiles and Code sync

1. Open Switcher from the system tray or menu bar. Choose English or Turkish under **Settings → Language**.
2. Select **Add another account** to sign in. Save your work before switching. Switcher closes Claude and reopens it with the chosen profile.
3. Verify profiles and enable **Auto Sync** only if these accounts may share project data. Sync covers local Code history on the same computer. Chat and Cowork are outside its scope.

## Move Code chats to another computer · 0.16.0

Windows setup offers English and Turkish. On both computers, open the project in Code, get a reply and verify the profile in Switcher. Open **Code → Shared Conversation Library**.

- Use **Export file** to select chats from a project. Choose a passphrase of at least 12 characters and a location for the encrypted `.age` file. Claude can stay open. Shared copies appear once. Versions with different saved replies appear separately.
- For direct delivery on a trusted local network, open **Receive** on the destination, select the accounts and projects to offer and create a code. The code reveals the device name and offered destinations and allows one upload within ten minutes. Keep the QR and any screenshots private.
- On the sender, open **Send to PC**. Scan the QR with your camera, choose an image or paste the code. Camera frames stay on the device and are never saved. A dot marks the account active when the code was created. Select a destination and chats, encrypt and send. Share the passphrase separately.
- On the receiver, select **Check for delivery**. Files arrive under `.multi-claude-switcher/inbox` in your home folder. Close Claude Desktop and Code on the receiver before importing.

You initiate each transfer. Sign-ins, project files, waiting queues and unfinished replies stay on the source computer. Saved messages may contain sensitive text and tool output.

## Privacy and message delivery

With sync enabled, conversations, tool output and queued messages can move to other verified profiles. Switching accounts can send a continuation request for an interrupted task and release queued messages. This can consume usage on the destination account. On macOS, delivery requires Accessibility access. Check the destination conversation before resending anything. Leave sync off for projects that must remain separate.

## Verify your download

Compare the SHA-256 of your download with the matching line in `SHA256SUMS.txt` on the release. Replace the sample filename with your download in `Get-FileHash .\file.zip -Algorithm SHA256` on Windows or `shasum -a 256 file.zip` on macOS.

Independent software, unaffiliated with Anthropic. This repository hosts downloads and support. Keep account details, conversations and raw logs out of public issues.
