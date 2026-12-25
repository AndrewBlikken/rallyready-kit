# RallyReady kit

A garage for your AI: a crew of AI officers, each with one job, on a spare computer you own, in accounts that are yours. A separate AI reviewer checks their work. Anything that installs, runs as root or touches a key waits for your yes.

The kit is free. Your Claude account is your own, paid to Anthropic. What you say to Claude goes to Anthropic under that account; the box also uses Tailscale for your private network.

## This release: v0.29f

On December 24, 2026 the version just before this one was installed on a real, freshly wiped computer, from step 3 to step 14, with our help at each step. Its build stopped near the end because Firefox was open, and we finished it by hand. Then its own inspector stopped, rightly, because a line was missing from the kit's file list; we added it. This release mends both.

The kit built itself on a test bench, a virtual machine: 28 of 28 stages passed, and 8 of 8 checks after a restart. After that run we mended one line, the one that makes the kit's file list.

You download two files in step 3, on the box, from the newest release's own page: https://github.com/AndrewBlikken/rallyready-kit/releases/latest

Take the two files under Assets there, and no others.

- `rallyready-kit-v0.29f.tar.gz`: the kit.
- `SHA256SUMS`: its checksum, a code that proves the kit arrived whole.

Step 4 checks the download against `SHA256SUMS` by itself.

## Known limit

1. **One Claude account for all six.** An officer can see the names of your Claude Code sessions, and could write to any of them, your reviewer too, as if it were you. It can't sign a yes: that takes your phone. A second account, just for the reviewer, closes that for the reviewer; we have no steps for it yet. The next version shuts the list.
2. **Google, if it is connected to that account.** Your officers can read your mail, write drafts and change your documents without asking you. They can't send mail or invitations or use Google's share button, and the kit refuses the delete tools of Gmail, Drive and Calendar. Don't want that? Disconnect Google before you sign in at step 9.
3. **Three things stay open in Google.** An edit can empty a document or a sheet. A mail can be moved to Spam or Trash; Gmail deletes what is in Trash for good after 30 days. A file put in a folder you already share can be seen by the people you share it with.
4. **No yes before deletes on the box, and no backup.** Keep your own copy of anything you can't lose.
5. **The kit's rule file, root.yaml, names more than this kit has.** Besides line 4, not built yet: a recovery line for each office, one command to take all your data, a filled key list and the final check. The rules say what a garage works toward. It also says officers never open private photos or videos; nothing in this kit enforces that yet, so keep them off the box and out of the Google account you connect.
6. **Your Claude account's own settings.** The kit doesn't change them. The rule file says any setting that lets a company train on your data is off: check that one yourself, in your Claude account's settings, under Privacy.
7. **The steps bring your officers back by your phone only.** After a stop you open the /restore page on your enrolled phone and sign. There are no steps without that phone yet: write to us. Somebody who knows the box's login password could start them at its keyboard.
8. **The stop ends the officers the garage started.** One you started yourself in Terminal, as in step 9, goes on until you close that window or turn the box off.

## What you need

- A spare PC, desktop or laptop, that can stay on. We call it the box. Setup erases it, and afterwards it works only for your garage: not one you use. A desktop needs its own screen, keyboard and mouse, for good.
- A separate drive for its old files, big enough for them. Copy them off the day before, and open a few of the copies before you erase.
- Its chip: an Intel Core of the 4th generation or later, or an AMD Ryzen. On older chips, and on many called Celeron, Pentium or Atom, Claude's program may not start, and you would find out only after the erase. In Windows, look under Settings, System, About: in i5-8350U the 8 means 8th generation.
- Its memory and disk: we suggest 8 GB of memory and a 64 GB disk, or more. Our test bench had 4.5 GB and 64 GB. That was enough to build it. Six officers at work on it is not tested. Smaller is not tested.
- Its Wi-Fi: try it before the erase. Start the box from the stick as in step 2, choose to try Ubuntu, not to install it, join your Wi-Fi and open a web page. That erases nothing. No Wi-Fi there? Use a network cable.
- A USB stick of 8 GB or more. It gets erased too.
- A Windows or Mac computer to make the stick on. The spare itself will do, before it is erased. Ubuntu is a download of several GB: on slow internet, start it the night before.
- Wi-Fi or a network cable, and your phone.
- A paid Claude plan: Pro, Max, Ultra, Team or Enterprise. The free plan and an API key won't work. On Team or Enterprise the owner must first switch Remote Control on. Six officers share your plan's usage. We have not measured how much they use, so a small plan may run out.
- A free Tailscale account. For Claude and for Tailscale, use accounts of your own, not your employer's.

It takes about an hour of waiting and an hour of you.

## Start

All 14 steps, from the stick to your first yes, are on one page: [KIT-STEPS.md](KIT-STEPS.md)

Open it on your phone or your everyday computer and read it to the end before you erase anything. The box restarts on the way, so the steps must be in front of you somewhere else.

## Help

Stuck? Look at https://rallyready.ai/stuck.html first.

Write to press@rallyready.ai. Say which step, and copy the last line you see. A person answers this mail, and we can't promise how fast. Leave the box on while you wait, unless the steps say to turn it off. Never send a password, a sign-in link or code, or the square code.
