# Multi-Claude Switcher

**English** · [Türkçe](README.tr.md) &nbsp; / &nbsp; [Releases](https://github.com/kaanduzbastilar/multi-claude-switcher-releases/releases) · [Report a bug or suggest a feature](https://github.com/kaanduzbastilar/multi-claude-switcher-releases/issues/new/choose)

Keep Claude Desktop accounts in separate profiles on Windows and macOS. Sync local Code conversations between the profiles you choose.

**[Download the latest release](https://github.com/kaanduzbastilar/multi-claude-switcher-releases/releases/latest)** · [Windows x64 installer · 0.19.12](https://github.com/kaanduzbastilar/multi-claude-switcher-releases/releases/download/v0.19.12/Multi-Claude-Switcher_0.19.12_windows_setup.exe) · [Universal macOS ZIP · 0.19.11](https://github.com/kaanduzbastilar/multi-claude-switcher-releases/releases/download/v0.19.11/Multi-Claude-Switcher_0.19.11_macos.zip)

**Account list** · Search by name from four accounts onward. Add account, Rescan and Settings stay in reach as you scroll.

<img src="assets/profiles.png" width="396" alt="App preview using sample accounts" />

## Install

Install [Claude Desktop](https://claude.com/download) and sign in first.

| Platform | File to choose under Releases |
|---|---|
| Windows x64 | Run the `_windows_setup.exe` installer. WebView2 is required. |
| macOS · Apple Silicon and Intel | Extract `_macos.zip` and move the app to Applications. |

The Windows installer is unsigned. The Mac app is ad hoc signed and has no Apple notarization.

On Windows, use the Start menu or desktop shortcut to open the panel, including when Switcher is already running.

### WebView2 on Windows

At launch the app skips setup if Microsoft Edge WebView2 Runtime is available. If missing, it asks for permission, downloads Microsoft’s small bootstrapper, verifies the digital signature and runs it silently. Startup continues after the runtime is detected. No WinGet dependency for WebView2.

For an offline PC, get the [Microsoft x64 standalone installer](https://go.microsoft.com/fwlink/?linkid=2124701) on another computer, transfer and run it, then reopen the app.

Only the separate Claude Desktop setup uses WinGet. The macOS app does not use WebView2.

On Windows, after the panel has been hidden for 90 seconds, Switcher asks WebView2 to use less memory. Reopening the panel restores the same window to normal mode. Savings vary by system.

## Project names and last import

New imports use readable folder names. A second Ventra project gets its own folder, `Ventra (2)`. Use **Trusted devices → Local project names** to change the display name for an automatic import. Existing Claude paths and chat links stay intact. For a single project, select an existing destination folder during setup. Transfers do not copy source files.

The receiver shows the last successful import time. After pairing, select chats on the sender and configure automatic receiving on the destination.

## Updates

From 0.16.0 on, updates require no GitHub account. Windows checks at startup and every six hours and installs verified updates automatically. macOS checks on the same schedule and notifies you. Choose **Settings → Check for updates** to install an available update on either system. The Mac app needs a writable parent folder.

Coming from a private build? On Windows the old button needs GitHub CLI signed in with access to the private repository. Otherwise run the installer once over the old version. On Mac, quit Switcher and replace the old app once.

## Profiles and Code sync

**0.19.12 · Windows** — Continue in the same Code chat after switching accounts. If the histories diverge, Switcher saves the previous destination version. Restore it from the Shared Conversation Library with Claude and Code closed.

**0.19.11** · With Claude and Code closed, sync rechecks copies stalled at a usage limit. It fills in missing history when the message identity, content and reply chain confirm that a pending message was already answered. Repair never sends prompts.

**0.19.10** · With Claude and Code closed, sync backs up and repairs missing folder paths when linked copies share a verified history and agree on a single existing local project folder. Your project files stay in place.

**0.19.9** · Turn on **Auto Sync** and **Live Code sync** in Settings. With one profile open, Switcher can copy completed Code replies and new conversations to verified inactive profiles on this computer. Pending input stays in place. Full checks still run on switch and exit.

**0.19.8** · Profiles left on an interrupted tool call can catch up once the same turn is completed elsewhere on this computer. Local title and prompt markers no longer block completed replies. Check **Last local sync** in the expanded comparison card if differences remain.

**0.19.7** · Search **Code → Shared Conversation Library → Compare Code conversations** to see saved and missing messages, selected reply times and queued counts per verified account on this computer. The active view checks every 30 seconds. With Auto Sync enabled, fully quit Claude and Code and choose **Sync all profiles** to fill safe gaps without sending messages. Tool records and retained branches count too. A question mark means the count could not be verified.

**0.19.6** · With Auto Sync enabled, every switch and Claude exit checks verified local histories, including replies from a third profile. Switcher rechecks updated copies without resending queued messages.

**0.19.5** · Automatic delivery now recognizes the message count in both expanded and collapsed Code queues. Check the conversation before retrying messages held in 0.19.4.

**0.19.4** · Enable **Switch on Code usage limit** in Settings with Auto Sync. A verified quota stop can move the open task and its queue to another currently verified account. This may spend quota and change project files. Remaining quota is unknown. macOS requires Accessibility.

**0.19.3** · One unanswered text request can stay on its original account while the completed history syncs. View outcomes in Code → Shared Conversation Library.

**If one account falls behind** · Finish your work, fully quit Claude and Code, and keep Switcher open with auto sync enabled. Wait for sync to finish before reopening. Version 0.19.2 waits for background workers during switches and retries failed sync after exit. Windows setup offers optional launch at sign-in.

1. Open Switcher from the system tray or menu bar. Choose English or Turkish under **Settings → Language**.
2. Select **Add another account** to sign in. Save your work before switching. Switcher closes Claude and reopens it with the chosen profile.
3. Verify profiles and enable **Auto Sync** only if these accounts may share project data. Sync covers local Code history on the same computer. Chat and Cowork are outside its scope.

## Trusted devices and automatic sync

### Sync across different networks

1. Install 0.19.1 or later on both computers. Connect both to the same private VPN. With [Tailscale](https://tailscale.com/docs/concepts/tailscale-ip-addresses), select each computer’s own VPN address. Keep router ports closed to the internet.
2. Go to **Code → Shared Conversation Library → Devices & sync**. Disable the previous network if active. Select the VPN address on each computer, then **Enable nearby devices → Pair device**.
3. Choose **Pair by invitation → Copy invitation**. Share it privately and paste it on the other computer within ten minutes. Click **Review device**, match the device IDs, choose the chats, send the request and approve it on the receiver.
4. Set up two-way sharing to work on the same chats from both computers. Close Claude and Code on the receiving computer to finish importing. Keep Switcher and the VPN running. Project files and sign-ins stay on their original devices.

The private network must allow TCP 41718 between the devices. Invitations work without multicast discovery. Without a VPN, you can share an encrypted export privately.

### On the same local network

For the checks below, install 0.19.0 or later on both computers. Join the same trusted local network. Open **Code → Shared Conversation Library → Devices & sync** on both. Choose the IPv4 address on that network, select **Enable nearby devices** and then **Pair device**.

### Transfer Code chats from Mac to Windows

Use 0.19.0 or later on both computers. Choose **Share projects from this computer** on the Mac and **Receive on this computer** on Windows. Quit Claude Desktop and Code on Windows for the import to finish. Move project files separately.

When the same paired device sends an older reply to the same account and project, Switcher compares it with the previous import. It skips an exact earlier portion of the saved conversation. Separate branches and existing copies are kept. One-time archive imports can create separate copies.

### First transfer to an empty account

Sign in to Claude Desktop on the new computer. No Code chat or message is required. Choose a transfer mode before confirming the pairing.

1. On the old computer, choose **Share projects from this computer**. Open a project and select individual chats. New pairings start with no chats selected. Future saved replies in selected chats sync automatically. To include every chat in the project, enable **All chats, including future chats**.
2. On the new computer, review **Receive on this computer** and the suggested account for the first import. Use **Switcher Projects** in your home folder or **Choose parent folder…**. Allow folder creation.
3. Compare the device IDs and approve pairing. Downloads start automatically. Keep the sender and both Switcher apps running. Encrypted batches wait while Claude Desktop or Code is open on the receiver. Quit both on the receiver to import and reopen Claude after the import finishes.
4. If already paired, open **Trusted devices → Set up project transfer**. Save sharing on the source first. On the receiver you can select one shared project and choose **Use an existing folder for one project…** to map it directly. Select **Apply transfer mode**.

**Which account receives the chats?** Switcher keeps the saved destination. For a new transfer it suggests the single active verified account, or the last active account when Claude is closed. Choose a destination if the match is ambiguous. Pairing alone does not share chats.

**For your other accounts**, enable local Auto Sync on the receiver. Keep Switcher running and quit both Claude Desktop and Code. After import, Switcher updates the other verified profiles enrolled in local Auto Sync, even if a previous sync finished earlier. Reopen Claude once the account list reports matching replies. Device selection limits what crosses the network. Local Auto Sync covers the Code history of enrolled profiles.

**To add chats later**, check more conversations on the same screen and select **Apply transfer mode**. Existing whole-project shares stay active after upgrading. Use **Clear selection** before choosing individual chats to replace them. **Stop project transfer** stops future transfers. Previously downloaded files and chats remain on the receiving computer. Manual sends and two-way project sync work separately.

This mode sends existing and future saved replies in selected chats from the source to the receiver. Project files stay on the original computer. New folders for projects with matching names use numbers such as (2) and (3). **Pair only** keeps sharing off. If the account or organization cannot be identified, reopen Claude with the correct account. For file imports into an empty account, use **Import file → Choose local folder…**.

### Pairing and two-way sync for a single project

1. Select the other computer in the list and enter its **six-digit code** on one computer. Pairing lasts ten minutes. Start a new pairing after five failed attempts.
2. To **pair by phone**, scan the first computer’s QR with the phone camera. On the local page, select **Take QR photo** and photograph the second computer’s QR. Select **Send pairing request** on the first computer. The phone sends the QR photo to the first computer for processing. Neither computer needs a camera.
3. Compare the displayed IDs before selecting **Trust this device** on the receiver. Trusted computers and their online status are listed here. Pairing persists across restarts.
4. On each computer, select the local account and project you want to share with this device. For two-way sync, choose one project per computer. Enable **Sync every chat in this project both ways** on both sides and select **Save sharing**. Existing saved chats are included. For manual delivery only, leave auto sync off and use **Send selected chats**.
5. While Switcher is running, it checks for saved replies about once a minute. While Claude is open on the receiver, one encrypted batch waits for Claude Desktop and Code to close before import. Both computers must be reachable for further deliveries. Deletions, pending messages, sign-ins and project files do not sync.

#### Compare histories and review local copies · 0.19.0

Update both devices. In **Code → Shared Conversation Library → Devices & sync**, enable two-way sharing on each end for the corresponding local project. This shares all current and future chats in the project. Use one-way sharing for selected chats only. Pairing alone leaves sharing off.

Switcher retries when connectivity returns. A chat started on Mac and continued on Windows advances the original on its return if the saved message chain matches. Independent continuations are preserved separately. Quit Claude Desktop and Code on the receiving device for import.

- **Compare messages** takes a snapshot of saved user and assistant messages. Two-way sharing shows the count missing from each device. One-way receiving shows only the count missing here. Comparison uses message fingerprints and excludes archived chats. Tool interactions can make the count differ from visible chat bubbles. Check the comparison time and run again for a fresh snapshot.
- **Review local duplicates → Scan this computer** checks each account and project separately. Review which copy will be kept and which identical or earlier history will be archived. Quit Claude and confirm one copy at a time. The transcript stays on disk. Switcher backs up the old session record under `.multi-claude-switcher/pc-transfer/archived-copy-*` in your home directory. Queued input and divergent histories prevent archiving.

**Network and privacy** · Off by default. Only enable on trusted networks. Discovery uses UDP 41717 and device connections use TCP 41718. Your device name and ID appear during pairing. The phone page uses temporary local HTTP. Keep QR codes private. Devices verify each other’s keys over TLS. Automatic archives are encrypted to the recipient’s age key. Keep `.multi-claude-switcher/devices` private because it holds device settings and private keys. Uncheck and save to pause sync. **Forget device** removes the pairing and pending automatic batch. It leaves imported chats in place. If your local address changes, turn nearby devices off and back on with the new address. Use encrypted file transfer if guest Wi-Fi or firewall rules prevent communication.

## One-time chat transfer

Open **Code → Shared Conversation Library**. Use **Choose local folder…** to add an empty destination.

- Use **Export file** to select chats from a project. Choose a passphrase of at least 12 characters and a location for the encrypted `.age` file. Claude can stay open. Shared copies appear once. Versions with different saved replies appear separately.
- For direct delivery on a trusted local network, open **Receive** on the destination, select the accounts and projects to offer and create a code. The code reveals the device name and offered destinations and allows one upload within ten minutes. Keep the QR and any screenshots private.
- On the sender, open **Send to PC**. Scan the QR with your camera, choose an image or paste the code. Camera frames stay on the device and are never saved. A dot marks the account active when the code was created. Select a destination and chats, encrypt and send. Share the passphrase separately.
- On the receiver, select **Check for delivery**. Files arrive under `.multi-claude-switcher/inbox` in your home folder. Close Claude Desktop and Code on the receiver before importing.

You initiate each one-time transfer. Sign-ins, project files, waiting queues and unfinished replies stay on the source computer. Saved messages may contain sensitive text and tool output.

## Privacy and message delivery

With sync enabled, conversations, tool output and queued messages can move to other verified profiles. Switching accounts can send a continuation request for an interrupted task and release queued messages. This can consume usage on the destination account. On macOS, delivery requires Accessibility access. Check the destination conversation before resending anything. Leave sync off for projects that must remain separate.

## Verify your download

Compare the SHA-256 of your download with the matching line in `SHA256SUMS.txt` on the release. Replace the sample filename with your download in `Get-FileHash .\file.zip -Algorithm SHA256` on Windows or `shasum -a 256 file.zip` on macOS.

Independent software, unaffiliated with Anthropic. This repository hosts downloads and support. Keep account details, conversations and raw logs out of public issues.
