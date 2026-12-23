# RallyReady kit

A garage for your AI: a crew of AI officers, each with one job, on a spare computer you own, in accounts that are yours. A separate AI reviewer checks their work. Anything that installs, runs as root or touches a key waits for your yes.

The kit is free. Your Claude account is your own, paid to Anthropic. What you say to Claude goes to Anthropic under that account; the box also uses Tailscale for your private network.

## This release: v0.29e

So far this release has been installed only on a test bench, a virtual machine. Its first install on a real, brand-new box is set for December 24.

Two files, on the Releases page: https://github.com/AndrewBlikken/rallyready-kit/releases

- `rallyready-kit-v0.29e.tar.gz`: the kit.
- `SHA256SUMS`: its checksum, a code that proves the kit arrived whole.

The kit's code (SHA-256) is:

`41be7d53dabf596fdd17bcf0a0b87bb690213e77fefa101cf9ad2170a93f1591`

## What you need

A spare computer that can stay on, called the box here (setup erases it, so not one you use), a USB stick of 8 GB or more, Wi-Fi or a network cable, your phone, a paid Claude account and a free Tailscale account.
It takes about an hour of waiting and an hour of you.

## Start

1. **Make an Ubuntu stick.** On your everyday computer, download Ubuntu 26.04 Desktop from ubuntu.com. Download balenaEtcher from etcher.balena.io, open it, pick the Ubuntu file, pick the stick, press Flash.
2. **Install Ubuntu on the spare computer.** Start it from the stick (power on and press its boot menu key, often F12, F10 or Esc). Join your Wi-Fi or plug in a cable. Choose **Erase disk**, then under the advanced choices pick **LVM with encryption**. Set a disk password and write it down. Then pick any name and a good login password.
3. **Get the kit.** On the box, open this page in the browser and download both files from the Releases page above. They land in Downloads.
4. **Check it and run it.** Open the Terminal app. Copy this line from this page, click in Terminal, press Ctrl+Shift+V to paste and press Enter:

   `cd ~/Downloads && sha256sum -c SHA256SUMS && tar -xf rallyready-kit-v0.29e.tar.gz && sudo bash rallyready-kit-v0.29e/kit-bootstrap.sh`

   - Type your login password when it asks. Nothing shows while you type; that is normal.
   - **Good:** the first line is `rallyready-kit-v0.29e.tar.gz: OK` and the last line is `RESULT: PASS`.
   - **Not good:** `FAILED` means the download is damaged: download it again. A line starting `STOP` says why.
   - **`No such file`:** a second download gets (1) in its name. Delete every copy of the two files in Downloads, download both again, and paste the line again.

The rest, from restarting the box to your first yes, is in the kit's own steps: open the `rallyready-kit-v0.29e` folder in Downloads and double-click `KIT-STEPS.md`. Go on from step 5.

Step 9 (signing your crew in to Claude) does not yet show the line to paste. When you reach it, write to press@rallyready.ai and we will give you the line.

## Help

Write to press@rallyready.ai.
