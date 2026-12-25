# Your garage, from the stick to your first yes

About an hour of waiting and an hour of you, in 14 steps.
Read this page on your phone or your everyday computer. The box restarts on the way.
Good places to stop for the night: after step 5 or after step 8. Leave the box on.

**Have ready:**
- A spare computer that can stay on. We call it the box. Setup erases it, so not one you use. Copy off any old photos or files the day before: that can take hours. Our test bench had 4.5 GB of memory and a 64 GB disk. Smaller is not tested.
- A USB stick of 8 GB or more. It gets erased too.
- Wi-Fi or a network cable.
- A paid Claude account. Six officers share it.
- Your phone, with the Claude app on it, signed in to that same Claude account.
- A free Tailscale account.

**Pasting.** A line in a box is for pasting. Copy the whole line and nothing else. In Terminal, paste with Ctrl+Shift+V and press Enter. When it asks for your password, nothing shows while you type. That is normal.

**Two passwords.** In step 2 you set a disk password and a login password. Write both down on paper. Never put them in a chat. You type the disk password each time the box starts. Lose it, and nothing on the box can be opened again. You type the login password to log in, and when a pasted line asks.

**Stuck?** Write to press@rallyready.ai with the step and the last line you see. Leave the box on, unless this page tells you to turn it off.

## Build it

1. **Make an Ubuntu stick.** Copy anything you want off the stick first. This step erases it. Then unplug every other drive and memory card from this computer: whatever you pick in Etcher is erased.
   On your everyday computer, download Ubuntu 26.04 Desktop from ubuntu.com. Take the Intel/AMD one (amd64), to suit the box, even if your own computer is a Mac. Download balenaEtcher from etcher.balena.io, open it, pick the Ubuntu file, pick the stick, press Flash. Wait until it says it is complete. If Windows then asks to format the stick, say no. If a Mac says it can't read the disk, press Eject, never Initialize. The stick is fine.

2. **Install Ubuntu on the box.** This erases everything on the box, for good. Copy off any old photos or files first, to a different drive, not the Ubuntu stick. Then unplug every drive but that stick.
   Put the stick in. Power on and tap the boot menu key over and over from the first second. It is often F12, F10 or Esc. In the list, pick the USB stick. If a menu shows, pick "Try or Install Ubuntu".
   - Windows starts instead: shut down and try again.
   - No such key, or the stick won't start: search for your model and "boot from USB".

   On any screen not named here, keep the choice already marked and press Next. Join your Wi-Fi or plug in a cable. If it offers to download updates, skip that. Choose **Erase disk**, then under the advanced choices pick **LVM with encryption**. If you don't see those words, look for "Encrypt" on the disk screen, and take the one that has you set a password, not one that speaks of hardware or TPM. If a screen asks which disk, pick the box's own, by its size. Not sure? Stop and write to us. Nothing is erased yet. Set a disk password. Pick any name and a good login password. Write both passwords down.
   When it says it is done, press Restart. Take the stick out when it asks. Type the disk password and log in.
   If Ubuntu offers updates before step 5 is done, choose "Remind me later".

3. **Get the kit.** On the box, open Firefox and go to github.com/AndrewBlikken/rallyready-kit
   Click **Releases**. Under v0.29f, download these two files: `rallyready-kit-v0.29f.tar.gz` and `SHA256SUMS`. Not "Source code". They land in Downloads.
   Then go back to github.com/AndrewBlikken/rallyready-kit and click `KIT-STEPS.md` in the list of files. That is this page. Keep it open on the box: you copy every line from it.

4. **Check it and run it.** Open Terminal: press the Windows key, type "terminal", press Enter. Paste:

   ```
   cd ~/Downloads && sha256sum -c SHA256SUMS && tar -xf rallyready-kit-v0.29f.tar.gz && sudo bash rallyready-kit-v0.29f/kit-bootstrap.sh
   ```

   - **Good:** the first line is `rallyready-kit-v0.29f.tar.gz: OK` and the last line is `RESULT: PASS`.
   - **`FAILED` or `No such file`:** the download is damaged, or a second copy has (1) in its name. Delete every copy of the two files in Downloads, download both again, and paste the line again.
   - **A line starting `STOP`** says why. If it also says `Nothing was changed.`, fix that and paste the line again. A second run harms nothing.
   - **`Some steps were done`, still `STOP`, or any other ending:** don't restart. Write to us with the last line.

5. **Restart the box.** A laptop: put it on its charger now and leave the lid open, for good. If it sleeps, the build stops. Click the top right corner of the screen, then the power sign, then Restart. Type the disk password at once: the box waits for it. Write down the time. Then the garage builds itself. It takes about half an hour. Don't walk away yet: log in and turn sleep off first, as below. Never restart the box while it builds.
   From this restart on, your login name is `driver`. The password is the same. The login screen may still show the name you picked. That is fine: click it.
   Log in as `driver`. Open Settings, then Power, and turn **Automatic Suspend** off. If it shows two switches, turn both off. A box that sleeps stops building. And later, a box that sleeps can't be reached from your phone, and can't be stopped from it.
   Screen black? Don't touch the power button. Press a key and wait a few seconds.
   Open Firefox and this page again, open Terminal, and paste:

   ```
   sudo tail -n 1 /var/log/garage-kit.log
   ```

   The line it prints shows where the build is:
   - `RESULT: PASS`: done. Go on to step 6.
   - A line with `STAGE` or `RUN START`: it is still working. Look again in 5 minutes.
   - `No such file`: it hasn't begun. It waits for the network first. Check your Wi-Fi or cable, and look again in 10 minutes.
   - `RESULT: FAIL`: it stopped. Write the line down, then start again from step 2. If it fails a second time, stop and send us both lines.

   Start again from step 2 only on `RESULT: FAIL`, if the power went out while it built, or on a `STAGE` or `RUN START` line that is still there after the box has been awake for 65 minutes. Were you away, or was the box asleep? Then don't start again yet. Check that Automatic Suspend is off, wait 65 minutes more, and paste the line again.
   Power out, and not sure it was still building? Paste the line above first. `RESULT: PASS` means it was done: go on to step 6.
   Still `No such file` 20 minutes after you typed the disk password, or a line not in this list: write to us with the line.

## Connect it

6. **Join the box to your private network.** Paste:

   ```
   sudo tailscale up
   ```

   It shows a link. Hold Ctrl and click it, then sign in. A new Tailscale account is fine.
   Then open login.tailscale.com/admin/dns and make sure **MagicDNS** and **HTTPS Certificates** are both on. A button that says "Disable" means it is on already: leave it. For HTTPS, Tailscale warns that the box's name goes on a public list. Only the name does. Say yes.
   Then open login.tailscale.com/admin/machines, open the menu beside the box and choose **Disable key expiry**. Without it the box drops off your network after about six months, and your phone can't reach your garage any more.
   On your phone, install the Tailscale app and sign in with the same account. Say yes to the VPN question and leave its switch on. Your phone needs it for every step below, and for every yes after.
   - **Good:** the Tailscale app on your phone lists the box as `garage-bay1`.
   - **Not there:** check that the phone and the box signed in the same way, with the same account. If not, sign out on the phone and sign in again.

## Make your key

7. **Start the gate.** Paste:

   ```
   sudo garage-ignition-setup
   ```

   A square code appears. A line starting `NAMED` shows your garage's address. It starts `https://garage-bay1.` and ends `.ts.net/`. Write it down, to the last letter, and put it in your phone's Notes too. You need it to stop everything.
   - **A line starting `STOP`** names a switch to turn on, most often MagicDNS or HTTPS Certificates from step 6. Turn it on and paste the line again.

8. **Scan it with your phone's camera.** Tap **Enrol with my fingerprint** and save the passkey. A passkey is a key kept on your phone, opened by your finger or your face. Your phone needs a screen lock for it: if it has none, set one first in the phone's Settings. You have 15 minutes. Show the code to no one.
   - **Good:** your phone says `Enrolled. You can close this page.` If Terminal is still busy after that, leave it and press Ctrl+Shift+N in it: a second Terminal window opens. Use that one for step 9.
   - **Too late, or the page won't open:** check that Tailscale is on, on your phone. Then paste step 7's line again. It gives a fresh code.
   - **A new phone later:** the passkey comes with you if your phone keeps passkeys in your Apple or Google account, as most do. Lost or stolen? See the end of this page first.

## Meet your crew

9. **Sign in to Claude,** once for each of your six officers:
   - Race Review inspects the others' work. It builds nothing.
   - Navi plans with you and keeps the list of work.
   - Chief leads the build work.
   - Crew keeps the box updated and healthy.
   - Press writes your page and your words.
   - Health is a private office. Its files are closed to the other officers. On one Claude account, another officer could still write to it as if it were you.

   Before you sign in: if Google is connected to this Claude account, your officers, Health too, can read your mail, files and calendar, write drafts and change your documents without asking you. They can't send mail, send invitations or share files. Don't want that? Disconnect Google in your Claude account's settings first. Any other connector is refused until your own garage adds it.

   Do them in the order below. For each one, paste its line and then:
   1. A colour choice, or any other first page: press Enter.
   2. "Select login method": pick Claude account.
   3. It prints a long link. Select all of it, copy it with Ctrl+Shift+C, and paste it in a new Firefox tab. The first time, Firefox asks you to sign in to Claude: use the same account as on your phone. Then approve.
   4. Firefox shows a code. Copy it, paste it in Terminal, press Enter.
   5. "Do you trust this folder?": Yes.
   6. When it says "Login successful", press Enter if it asks. This can come before the trust question. When you see an empty line to type in, type `/exit` and press Enter. Then paste the next line.

   The sign-in link and the code go only into the box's browser and this Terminal. Nowhere else.

   Race Review:
   ```
   sudo runuser -u garage-race-review -- sh -c 'cd /srv/garage/offices/race-review/desk && HOME=/srv/garage/offices/race-review exec claude'
   ```
   Navi:
   ```
   sudo runuser -u garage-navi -- sh -c 'cd /srv/garage/offices/navi/desk && HOME=/srv/garage/offices/navi exec claude'
   ```
   Chief:
   ```
   sudo runuser -u garage-chief -- sh -c 'cd /srv/garage/offices/chief/desk && HOME=/srv/garage/offices/chief exec claude'
   ```
   Crew:
   ```
   sudo runuser -u garage-crew-bay1 -- sh -c 'cd /srv/garage/offices/crew-bay1/desk && HOME=/srv/garage/offices/crew-bay1 exec claude'
   ```
   Press:
   ```
   sudo runuser -u garage-press -- sh -c 'cd /srv/garage/offices/press/desk && HOME=/srv/garage/offices/press exec claude'
   ```
   Health:
   ```
   sudo runuser -u garage-health -- sh -c 'cd /srv/garage/offices/health/desk && HOME=/srv/garage/offices/health exec claude'
   ```

   - **Good:** within half a minute of each sign-in, a new session shows in the Claude app on your phone. It is not among your chats: open the app's menu and tap **Code**. The session is named for that officer, with the date and time it started. Crew's is named "Crew · Bay 1". It reports one fault and waits. That is right: don't answer it.
   - **No session after 2 minutes:** check that the Claude app on your phone uses the same account. Still none: write to us, and say which officer.
   - **"Not found" in Firefox:** the link was cut. Copy it again, all of it, to the last character.
   - One Claude account runs all six. On one account, an officer could write to your inspector as if it were you. A second account, just for Race Review, will close that. We have no steps for it yet: use the same account for all six.
   - The officers start after your first yes. Only Race Review does one job before that: step 10.

10. **Ask for the inspection.** In the Claude app, tell Race Review: "Please write your first rows." Rows are its first lines in your garage's record.
    - **Good:** it answers that its rows are written. Only then go to step 11.
    - **It says HOLD, repeats its fault, or doesn't answer in 30 minutes:** sign nothing. Write to us with its words. It compares some 60 files and writes 15 rows, so give it time: you see it working in its chat.

## Say yes

11. **Your first yes.** It approves your garage's rule files, the ones Race Review just inspected. At the box, paste:

    ```
    sudo garage-first-yes ask
    ```

    Scan the code. The box prints three lines starting `CHECK`: the act, the Ledger row, and the last 8 characters of the file's code. The page on your phone must show the same three, as "Act", "Race Review row" and "Hash ends". Read all three on both. The page lasts 60 minutes.
    - **All three the same:** sign with your finger or face, once. Your phone then says `Ignition:`, the same 8 characters, and `approved.` Then tell Race Review: "I signed."
    - **One is different:** do not sign. Close the page. Nothing has happened. Write to us.
    - **No code appears:** write to us with the line you see.

12. **Check it.** Paste:

    ```
    garage-first-yes check root
    ```

    - **Good:** `RESULT: PASS`. Within a couple of minutes each officer's session in your Claude app ends and a fresh one starts. That is your crew waking up. From now on, write only in the fresh ones: the newest by the time in the name.
    - **Not good:** the first `FAIL` line says what is missing. If you only just signed, wait 2 minutes and paste it again. Don't sign twice. Still `FAIL`: write to us with that line.

13. **Approve your inspector's own files.** Navi checks Race Review's own files and tells you in its chat in the Claude app. Nothing yet? Ask Navi: "Are Race Review's files ready to sign?"
    Then, at the box, paste:

    ```
    sudo garage-first-yes ask seat
    ```

    Scan the code. The page says `review.own`, which means Race Review's own files, and names Navi's row. Match the three `CHECK` lines as in step 11, and sign, once. Your phone says `approved`, as in step 11. Then tell Race Review: "I signed the second one."
    - **The line refuses:** Navi's row isn't there yet. Wait, ask Navi, and paste it again.
    - **Navi says the files are not right, or the line still refuses after 15 minutes:** sign nothing, and write to us.

14. **Take it for a drive.** In the Claude app, tell the Chief: "Run the first yes." The Chief answers in its chat with a link and three `CHECK` lines. Before you tap, look at the link: it must start with your garage's address from step 7. Tap it. The page must show the same three as the Chief's lines. Two of them you can check against this page: the Act says it "prints one line and changes nothing", and Hash ends is `efdb7ab9`.
    - **No link after a few minutes:** ask the Chief: "Send me the link." Still none: write to us.
    - **All of it right:** sign, once. Your phone says `approved`. It runs one harmless line, start to finish.
    - **Anything else, or the link starts with another address:** do not sign. Close the page. Nothing has happened. Write to us.

    Then, at the box, paste:

    ```
    garage-first-yes check
    ```

    - **Good:** `RESULT: PASS`.
    - **A `FAIL` line:** if you only just signed, wait 2 minutes and paste it again. Still `FAIL`: write to us with that line. Don't sign twice.

Deletes don't wait for your yes yet, and there is no backup yet. Keep your own copy of anything you can't lose.

You're done. Your garage is running. Tell Navi one thing you want done.

## If you need to stop everything

- **Phone lost or stolen?** Don't use the stop lines below: whoever has your phone may be able to undo them. In this order: lock the phone from another device (icloud.com/find or google.com/android/find). Remove it at login.tailscale.com/admin/machines. Then hold the box's power button down for a slow count of 15, until its lights are off, even if the first two didn't work. Keep the box off, and write to us.
- **On your phone,** with Tailscale on: take the address you wrote down in step 7, put `/kill` after `.ts.net`, open it and sign. It looks like `https://garage-bay1.example.ts.net/kill`, with your own name in place of `example`.
  You see: the page says `KILL: done`. Every officer stops but Race Review, your inspector. They stay stopped until you bring them back.
  Anything else, or the page won't open: check that Tailscale is on, on your phone. Still not: stop it at the box.
- **At the box instead.** In real danger, do it. But only your enrolled phone can bring the officers back. Without it, they stay stopped until we help you. Paste:

  ```
  sudo garage-kill-switch
  ```

  You see: the last line says `DOORS SHUT`. The same officers have stopped. Any other last line: hold the box's power button down for a slow count of 15, even if the screen is dark already. Let go only when its lights are off. Here, don't leave the box on. Nothing runs while it is off, and nothing starts until someone types the disk password. Keep it off, and write to us with the line.
- **To bring them back,** after either stop: the same address with `/restore` after `.ts.net` in place of `/kill`, and sign. You see: `RESTORE: done`. Anything else, or an officer doesn't come back: write to us.
- **No phone?** Bringing a garage back without it is not in this kit yet. Write to us.

## Help

Write to press@rallyready.ai. Say which step, and copy the last line you see. Leave the box on, unless this page tells you to turn it off.
Never send a password, a sign-in link or code, or the square code.
