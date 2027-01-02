# cyz's LAN Drop

Sends files, folders and text to another computer on the same network - you type a 4-digit code and that's it. Or to a phone: scan a QR code and download.

No USB stick, no cloud, no shared folders and no fiddling with network settings. Both computers just need LAN Drop and the same Wi-Fi or cable. One clicks **Send** and gets a code, the other clicks **Receive** and types it in. Everything goes encrypted, straight from one computer to the other, and your files never go through the internet. A phone does not need LAN Drop at all, just its browser.

![cyz's LAN Drop](screenshots/progress.png)

**[Download the latest version](https://github.com/cyz-yt/cyzs-LAN-Drop/releases/latest)** · [Website](https://cyzs-retroweb.rf.gd/landrop.php)

Current version: **1.1**

## What it does

- **A 4-digit code instead of IP addresses.** Pick files, click Send, read the code to the other person. After the fourth digit the other computer finds the sender by itself.
- **Any number of files and folders.** Folders go with everything inside, big files too. Drop them onto the window, add them with buttons, or use **Send to** in File Explorer.
- **To a phone.** Click **To a Phone** and scan the QR code with the camera. The files download in the phone's browser, one by one or all at once as a ZIP. The browser gets them without encryption, so use it on your own network, not on public Wi-Fi.
- **Text too.** Send a link or a piece of text. It shows up on the other computer in a window, ready to copy, and nothing is saved to disk.
- **Picks up where it stopped.** When the connection breaks, both computers wait for each other and go on from the same place.
- **Safe between computers.** The code is never sent over the network. Both computers prove they know it (SPAKE2) and get a key nobody else has, then everything goes encrypted (AES-256 with HMAC-SHA256). After 5 wrong codes the sender picks a new one, and after 15 it stops sending.
- **Nothing gets overwritten.** Received files land in `Downloads\LAN Drop` (or a folder you pick). A file with the same name gets a number, and the folder opens when everything has arrived.
- **You see what's going on:** progress with speed and time left, also on the taskbar button. The computer does not go to sleep during a transfer.
- **Plain messages when something goes wrong** - a full disk, a dropped connection, a file open in another program - instead of error codes. When something blocks the phone, LAN Drop names the firewall.
- **Light or dark**, the same as Windows at first. English and Polish, Windows language by default.
- **Your files stay off the internet.** No accounts, no servers and no reports - only your own devices talk to each other.
- **Updates.** At start it reads a small version file on the website. A new version comes only from this GitHub page, only runs when its SHA-256 matches, installs quietly in the background and starts LAN Drop again. Turn the check off in Settings > Updates.

## How it works

1. On the computer with the files: click **Send**, drop the files and folders onto the window and click **Send** again. You get a 4-digit code.
2. On the other computer: click **Receive** and type the code.
3. Wait for the green tick. The folder with the files opens by itself.

**To a phone:** pick the files, click **To a Phone** and scan the QR code. The phone has to be on the same Wi-Fi. If the page does not open, click **Page Won't Open?** - usually it is a firewall.

## Screenshots

| | |
|---|---|
| ![To a phone](screenshots/phone.png) | ![Text to send](screenshots/text.png) |
| To a phone: scan and download - new in 1.1 | Sending text - new in 1.1 |
| ![Text received](screenshots/text-received.png) | ![Waiting for the connection](screenshots/reconnecting.png) |
| The text on the other computer | The connection broke - it goes on by itself when it is back |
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

1. Download `LanDrop-1.1-setup.exe` from [Releases](https://github.com/cyz-yt/cyzs-LAN-Drop/releases/latest).
2. Run it. Windows may show "Windows protected your PC", because the installer is not code-signed. Click **More info**, then **Run anyway**.
3. Do the same on the other computer (a phone needs nothing). Setup needs admin rights once, to let LAN Drop through Windows Firewall (the rule is removed when you uninstall). It can also add LAN Drop to the **Send to** menu and install my other programs for you.

**Requirements:** Windows 7 SP1 or newer and .NET Framework 4.7.2 or newer. Windows 10 and 11 already have it. Both computers (or the computer and the phone) have to be on the same network.

## What goes online

- **Update check:** each time LAN Drop starts, it reads a small version file from the website in the background. A new version is downloaded only from this GitHub page, only after you say yes, and only runs when its SHA-256 matches. *Settings > Updates*

Your files, text and codes never go online, and there are no problem reports.

## Changes in 1.1

- To a Phone: scan a QR code and the files download in the phone's browser.
- Send Text: a link or a piece of text, ready to copy on the other side.
- A broken connection goes on from the same place instead of starting again (both computers need 1.1).
- LAN Drop names the firewall that may be blocking the phone, and shows which program to let through.

## Changes in 1.0.1

- Update everything: one window lists the new versions of all my programs on the computer.
- Quiet updates are a choice now, in Settings > Updates.

Older versions are on the [Releases](https://github.com/cyz-yt/cyzs-LAN-Drop/releases) page.

## Privacy

cyz's LAN Drop has no account, no ads and no tracking, and your files never go through the internet. What it does on the network and how to turn the update check off is in [PRIVACY.md](PRIVACY.md).

## Built with

- VB.NET and Windows Forms on .NET Framework 4.7.2
- No libraries from outside .NET - the encryption, the QR code and the phone page are done in LAN Drop itself.

## More from the same author

- [OrkaPlayer](https://github.com/cyz-yt/OrkaPlayer): a media player with lyrics that sing along, karaoke, radio, TV and podcasts.
- [OrkaNote](https://github.com/cyz-yt/OrkaNote): a Notepad for Windows with tabs that come back, colours for code, Run (F9) for scripts and a dark theme.
- [OrkaPaint](https://github.com/cyz-yt/OrkaPaint): a drawing program for Windows - a bit more than plain Paint, with layers, selections and effects.
- [OrkaLinux](https://github.com/cyz-yt/OrkaLinux): a Linux distribution built on Debian 13 with KDE Plasma 6.
- [cyz's ISO Creator](https://github.com/cyz-yt/cyzs-ISO-Creator): makes an ISO file from a folder - a plain disc or a bootable one - and burns it to a CD, DVD or Blu-ray.
