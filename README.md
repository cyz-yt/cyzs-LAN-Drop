# cyz's LAN Drop

Sends files and folders to another computer on the same network - you type a 4-digit code and that's it.

No USB stick, no cloud, no shared folders and no fiddling with network settings. Both computers just need LAN Drop and the same Wi-Fi or cable. One clicks **Send** and gets a code, the other clicks **Receive** and types it in. Everything goes encrypted, straight from one computer to the other, and your files never go through the internet.

![cyz's LAN Drop](screenshots/progress.png)

**[Download the latest version](https://github.com/cyz-yt/cyzs-LAN-Drop/releases/latest)** · [Website](https://cyzs-retroweb.rf.gd/landrop.php)

Current version: **1.0.1**

## What it does

- **A 4-digit code instead of IP addresses.** Pick files, click Send, read the code to the other person. After the fourth digit the other computer finds the sender by itself.
- **Any number of files and folders.** Folders go with everything inside, big files too. Drop them onto the window, add them with buttons, or use **Send to** in File Explorer.
- **Safe.** The code is never sent over the network. Both computers prove they know it (SPAKE2) and get a key nobody else has, then everything goes encrypted (AES-256 with HMAC-SHA256). After 5 wrong codes the sender picks a new one, and after 15 it stops sending.
- **Nothing gets overwritten.** Received files land in `Downloads\LAN Drop` (or a folder you pick). A file with the same name gets a number, and the folder opens when everything has arrived.
- **You see what's going on:** progress with speed and time left, also on the taskbar button. The computer does not go to sleep during a transfer.
- **Plain messages when something goes wrong** - a full disk, a dropped connection, a file open in another program - instead of error codes.
- **Light or dark**, the same as Windows at first. English and Polish, Windows language by default.
- **Your files stay off the internet.** No accounts, no servers and no reports - only the two computers talk to each other.
- **Updates.** At start it reads a small version file on the website. A new version comes only from this GitHub page, only runs when its SHA-256 matches, installs quietly in the background and starts LAN Drop again. Turn the check off in Settings > Updates.

## How it works

1. On the computer with the files: click **Send**, drop the files and folders onto the window and click **Send** again. You get a 4-digit code.
2. On the other computer: click **Receive** and type the code.
3. Wait for the green tick. The folder with the files opens by itself.

## Screenshots

| | |
|---|---|
| ![Start](screenshots/start.png) | ![Files to send](screenshots/files.png) |
| Start - send or receive | Files and folders to send |
| ![Your code](screenshots/code.png) | ![Type the code](screenshots/receive.png) |
| The code to type on the other computer | Typing the code on the other computer |
| ![Receiving](screenshots/progress.png) | ![Done](screenshots/done.png) |
| Receiving - speed, time left, which file | Done - one click opens the folder |
| ![Settings](screenshots/settings.png) | ![Transfers](screenshots/settings-transfers.png) |
| Settings: language and theme | Settings: the name others see and where files go |
| ![Updates](screenshots/settings-updates.png) | ![A new version](screenshots/update.png) |
| Settings: updates | A new version - what changed, one click to install |

## Installing

Download `LanDrop-1.0.1-setup.exe` from [Releases](https://github.com/cyz-yt/cyzs-LAN-Drop/releases/latest) and run it on both computers. Setup needs admin rights once, to let LAN Drop through Windows Firewall (the rule is removed when you uninstall). It can also add LAN Drop to the **Send to** menu, and install OrkaPlayer, OrkaNote, OrkaPaint and cyz's ISO Creator for you.

Windows may say "Windows protected your PC" because the installer is not code-signed - click **More info**, then **Run anyway**.

Needs Windows 7 SP1 or newer with .NET Framework 4.7.2 (already there on Windows 10 and 11), and both computers on the same network.

## Privacy

cyz's LAN Drop has no account, no ads and no tracking, and your files never go through the internet. What it does on the network and how to turn the update check off is in [PRIVACY.md](PRIVACY.md).

## More from the same author

- [OrkaPlayer](https://github.com/cyz-yt/OrkaPlayer): a media player with lyrics that sing along, karaoke, radio, TV and podcasts.
- [OrkaNote](https://github.com/cyz-yt/OrkaNote): a Notepad for Windows with tabs that come back, colours for code, Run (F9) for scripts and a dark theme.
- [OrkaPaint](https://github.com/cyz-yt/OrkaPaint): a drawing program for Windows - a bit more than plain Paint, with layers, selections and effects.
- [cyz's ISO Creator](https://github.com/cyz-yt/cyzs-ISO-Creator): makes an ISO file from a folder - a plain disc or a bootable one - and burns it to a CD, DVD or Blu-ray.
- [OrkaLinux](https://github.com/cyz-yt/OrkaLinux): a Linux distribution built on Debian 13 with KDE Plasma 6.
