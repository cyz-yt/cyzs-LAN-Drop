# cyz's LAN Drop privacy policy

Last updated: 24 December 2026

cyz's LAN Drop sends files between two computers on the same network. It is made by one person, cyz-yt. It has no account, no ads and no tracking. **Your files and your code never go through the internet** - they go straight from one computer to the other. The only thing that ever goes online is the update check.

## What stays on your computer

LAN Drop keeps its settings in the Windows registry, under `HKEY_CURRENT_USER\Software\cyz\LanDrop`: the language, theme, the name of this computer, where received files go, whether that folder opens by itself, and whether to check for updates.

Received files are saved to `Downloads\LAN Drop` unless you pick another folder. They are never overwritten - a file that is already there gets " (2)" added to the new one's name.

Uninstalling LAN Drop removes its settings and the firewall rule. Received files stay where they are.

## What goes over your network

**Finding the other computer.** When you type a code, LAN Drop asks the local network who is sending. Every computer that is sending at that moment answers with its name, so the name of this computer (Settings > Transfers > **Name of this computer** - your Windows computer name unless you change it) can be seen by other LAN Drop users on the same network while you send. The code itself is never sent.

**The transfer.** The two computers check the 4-digit code with a method called SPAKE2, which proves both sides know it without ever sending it. After that everything - the file list and the files - goes encrypted (AES-256 with HMAC-SHA256) straight from one computer to the other. After five wrong codes the sending computer makes a new one, and after fifteen it stops sending altogether.

**Windows Firewall.** Setup adds one rule that lets `LanDrop.exe` receive connections, so the other computer can find it. It only applies to LAN Drop, and it is removed when LAN Drop is uninstalled.

## What goes online, and why

**Update checks.** When LAN Drop starts, it reads a small version file from my website (cyzs-retroweb.rf.gd) to see if there is a new version. If you choose to update, the installer is downloaded from this GitHub page and checked against its SHA-256 sum. Nothing about you is sent, apart from what any web request carries (your IP address and the program's name and version). Turn it off: Settings > Updates > **Check for updates when LAN Drop starts**.

That's all. LAN Drop does not send problem reports.

## Other services

My website host and GitHub have their own privacy policies, and what they do with a request is up to them.

## Children

LAN Drop does not ask for anyone's age, name, e-mail or any other personal details.

## Changes

If LAN Drop starts sending anything new, this page gets updated before that version is released, and the date at the top changes.

## Questions

Open an issue in this repository, or use the contact on my website: [cyzs-retroweb.rf.gd](https://cyzs-retroweb.rf.gd/).
