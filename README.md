<h1 align="center">Termius - SSH Client and Server Fleet Manager for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-0a7ea4?style=flat&labelColor=555" alt="Version 2026.1"></p>

<p align="center"><i>Termius - SSH client, host vaults, session sync, port forwarding</i></p>

<p align="center"><img src="./assets/cover.png" alt="Termius on Windows, reference page banner" width="100%"></p>

<h2 align="center">✅ Open Install Guide</h2>

<p align="center">
  <a href="https://forgeblack07.github.io/termius/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Termius

Termius is a cross-platform SSH and SFTP client developed by Termius Corporation. It organizes remote hosts into encrypted vaults, keeps credentials and sessions synchronized across Windows, macOS, Linux, and mobile, and adds team sharing on paid plans.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 version 1809 | Windows 11 23H2 |
| CPU | 1.6 GHz dual-core | 2.5 GHz quad-core |
| RAM | 4 GB | 8 GB |
| Network | Broadband connection for sync | Low-latency wired or Wi-Fi 6 |
| Storage | 300 MB free | 1 GB free (SSD) |
| Account | Termius account for vault sync | Termius Pro or Team for SFTP and sharing |

## Recipes

### Recipe 1: Import an existing SSH config into a vault

Pull hosts you already defined in OpenSSH into a Termius vault instead of retyping them.

1. Open **Termius** and click **Settings > Import** in the left rail.
2. Choose **SSH Config** and browse to `%USERPROFILE%\.ssh\config`.
3. Review the parsed host list, tick the entries to keep, and pick a target vault.
4. Click **Import** and confirm the hosts appear under **Hosts**.

**Gotcha:** Hosts using `Match` blocks or `ProxyJump` chains may import without their jump host, so reattach the proxy in each host's **Connection** tab.

### Recipe 2: Set up key-based login with a passphrase-protected key

Store an SSH key in Termius so logins skip password prompts while the key stays encrypted.

1. Go to **Keychain > Keys** and click **New Key**.
2. Paste your public key or generate a new Ed25519 pair inside Termius, then set a passphrase.
3. Open the target host, go to **Connection**, and select the key under **Authentication**.
4. Save the host, connect once, and enter the passphrase when prompted.

**Gotcha:** Generated keys stay in the vault and are not written to `%USERPROFILE%\.ssh`, so copy the public key out before adding it to `authorized_keys` on the server.

### Recipe 3: Group a mixed fleet into folders and apply a shared snippet

Keep Windows, Linux, and network hosts separated and run the same command across a group.

1. In **Hosts**, click **New Folder** and create folders such as `Linux-Prod` and `Win-Bastion`.
2. Drag existing hosts into the folders, or set the folder while creating each host.
3. Open **Snippets**, click **New Snippet**, and paste your command with `{{VAR}}` placeholders.
4. Right-click a folder, choose **Run Snippet**, pick the snippet, and confirm the target list.

**Gotcha:** Snippet runs against a folder include every host inside, including hosts currently offline, so deselect unreachable entries before confirming.

### Recipe 4: Copy files with SFTP between local Windows and a remote host
​
Move a config file or log off a server without leaving the terminal.

1. Open a saved host and click the **SFTP** tab in the session toolbar.
2. Navigate the right pane to the remote directory and the left pane to your Windows path.
3. Drag the file across, or right-click and choose **Upload** or **Download**.
4. Watch the transfer queue at the bottom until the item shows **Completed**.

**Gotcha:** SFTP browsing needs a paid Termius plan, and older servers must have the SFTP subsystem enabled in `sshd_config`, otherwise the tab stays empty.

### Recipe 5: Create a local port forward to reach an internal database

Tunnel a remote-only service to a local port through a saved host.

1. Right-click the jump host and choose **Edit Host**.
2. Open **Port Forwarding** and click **Add Rule**.
3. Set **Type** to Local, **Local port** to `5433`, and **Destination** to `db-internal:5432`.
4. Save, connect to the host, then point your local client at `127.0.0.1:5433`.

**Gotcha:** The tunnel lives only while that session is open, and closing the tab drops the forward even if other sessions to the same host stay connected.

### Recipe 6: Sync vaults across Windows and a second device

Keep the same host list and keys on a laptop and desktop.

1. Sign in to the same Termius account on both devices.
2. On Windows, open **Settings > Sync** and enable **Vault sync**.
3. Wait for the status to show **Up to date**, then open Termius on the other device.
4. Change one host on either side and confirm the edit appears on the other after a refresh.

**Gotcha:** Sync covers vault data only, not open terminal tabs or scrollback, and edits made offline merge on reconnect with the newest write winning per field.

## FAQ

### Can I use Termius without signing in to an account?

Yes. You can create hosts and connect locally without an account, but vault sync, team sharing, and cross-device key storage require signing in.

### Does Termius store my private keys on its servers?

Keys are encrypted before upload when sync is on, and the passphrase is never sent, so a key is only usable on a device where you enter it.
​
### Can Termius connect to serial consoles or Telnet hosts?
​
Termius supports SSH, SFTP, Mosh, and Telnet sessions. Serial console access is not available in the Windows build.

### How do I move my Termius vault to another Windows machine?

Sign in on the new machine with the same account and let sync finish, or export hosts from **Settings > Export** and import the file on the target device.

## Notes
​
Termius is a product of Termius Corporation. Windows, OpenSSH, and other names mentioned are trademarks of their respective owners. Feature availability, plan limits, and interface labels follow the current Termius release and may change between versions.

<!-- m:681993aae9 -->

