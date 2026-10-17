# HCR Tab

The HCR tab looks after the SD card of a Human-Cyborg Relations (HCR) Astromech Vocalizer: it backs the card up, lets you add, rename, delete and play sounds, edits the HCR's two settings files, and keeps earlier versions of the files its backup policy covers so you can put one back.

## What it does

The HCR keeps its sounds and settings on a microSD card inside the droid. Normally you would have to open the droid and pull the card. DroidNet reaches the card over the Teensy's USB cable instead.

It does this with two modes:

- **HCR mode** is normal running. The droid plays sounds. The tab shows the card as it was last seen, read-only, and plays the Booster's backed-up copies in your browser.
- **File Access mode** is a maintenance session. The Booster swaps the HCR's firmware for DroidNet's file access firmware, backs the card up, and lets you change it. **The HCR is silent while you are here.** **Switch back** puts your own HCR firmware back.

During a session:

- **The droid is silent.** The HCR plays nothing until you switch back.
- **VirtualHere stops.** The Booster stops VirtualHere for as long as a session lasts, so nobody can grab the Teensy over the network. It starts again afterwards only if it was running before. See [[USB-Devices-Tab]].
- **WCB commands for the HCR are paused.** The Booster refuses commands to the HCR (for example from the [[WCB tab|WCB-Tab]]) and Comlink's HCR volume sliders lock.
- **The Booster won't install an update or reboot.** Do both after you switch back.

A banner on every tab tells you a session is open, with an **Open HCR tab** button. While the HCR's firmware is being swapped it says **Do not power off the droid**.

DroidNet never ships HCR firmware. You give the Booster the vendor `.hex` for your droid's pitch yourself (see [Set it up](#set-it-up)); it keeps that file only to put the HCR back each time you switch back.

The HCR tab is **off until you switch it on** in **Config → Features → Optional Features**, under **HCR Vocalizer**. The first time the Booster sees an HCR on USB it switches the tab on once for you. See [[Config-Tab]].

<!-- screenshot:hcr-mode-card - HCR tab mode card in HCR mode, with the HCR and File Access mode panels side by side -->

![HCR tab mode card in HCR mode: the active HCR mode panel next to the File Access mode panel with its Switch button](images/hcr-mode-card.png)

## What you need

- A Signal Booster (see [[What-You-Need]]).
- An HCR Astromech Vocalizer V5 on a Teensy 4.1, with the Teensy's USB port plugged into the Booster. The HCR's firmware is Human-Cyborg Relations' own: [humancyborgrelations.com](https://humancyborgrelations.com/).
- The vendor `.hex` for your droid's pitch, from Human-Cyborg Relations. The tab accepts only the nine unmodified Astromech Vocalizer V5 release images DroidNet knows, for a Teensy 4.1, in pitches −4 to 4. A newer HCR release it doesn't know yet is refused.
- For **flourishes** and **HCR volume** on Comlink: the HCR also on a WCB serial port. See [[WCB-Wizard]] and [[Automating-with-WCB-Commands]]. The tab itself works without it.

![What you need for the HCR Vocalizer: Booster, WCB and HCR](images/diagram-need-hcr.png)

- **Signal Booster:** see [[What-You-Need]].
- **WCB:** see [[WCB-Tab]].
- **HCR Vocalizer:** this page.

**Already have WCBs?** The HCR tab needs only USB, so your WCBs need no change. Flourishes need the HCR on a serial port of one of your WCBs, and Comlink's HCR volume needs it on the WCB plugged into this Booster, with an always-on listener. See step 6 below and [HCR volume](#hcr-volume).

## Set it up

**1. Switch the tab on.** Open **Config → Features → Optional Features** and switch on **HCR Vocalizer** ("Back up and browse the HCR vocalizer's SD card over USB"). You can't switch it off while the HCR is in File Access mode.

**2. Plug the HCR in.** The tab's heading shows **on USB** or **not on USB**. If it says **No HCR is connected over USB**, plug the Teensy into the Booster.

**3. Identify the HCR.** Press **Identify HCR**. DroidNet restarts the HCR to read its pitch from its start-up message, and the droid goes quiet for about 15 seconds. Nothing on the HCR or its card changes. The tab then shows, for example, "Astromech V5 · Pitch −2".

**4. Upload your `.hex`.** Press **Upload the Pitch N image…** and choose the `.hex` you downloaded from Human-Cyborg Relations for that pitch. DroidNet checks it against the nine V5 images it knows and refuses anything else, including a modified file ("upload an unmodified vendor HCR Astromech Vocalizer V5 .hex file"), a newer release it doesn't know, or one for another board. Files over 32 MB are refused. The tab then lists the image under **HCR firmware image** as **Matches this droid**; **Delete** removes it.

> The Booster needs this image to put your HCR firmware back each time you switch back to HCR mode. Don't delete it.

<!-- screenshot:hcr-setup-card - HCR Setup card with the identified pitch, the stored firmware image and the backup settings -->

![HCR Setup card with Astromech V5 Pitch −2, the stored Pitch −2 image that matches this droid and the open Backup settings](images/hcr-setup-card.png)

**5. Set the backup policy (optional).** Under **Setup → Storage and backups**, open **Backup settings**, change what you want and press **Save backup settings**:

| Setting                               | Default               | What it does                                                                                                                                                     |
| ------------------------------------- | --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Back up WAV files**                 | **WAVs up to a size** | **All WAVs**, **WAVs up to a size** or **No WAVs**                                                                                                               |
| **Largest WAV to back up (MB)**       | 100                   | Used by **WAVs up to a size**                                                                                                                                    |
| **Keep this much Pi space free (MB)** | 1024                  | The floor, for every copy: below it files are not backed up, and a copy taken before a replace or delete can't be kept (see **This can't be undone**). It can't go below 50 |

`Config.txt` and `AstromechVocalizer.txt` are always backed up. A storage bar shows what the Pi uses, what the backups use and what is free. If the Pi has less than 50 MB free, File Access mode won't start: delete old backups first.

**6. For flourishes and volume, put the HCR on a WCB serial port.** In the [[WCB-Wizard]], under **Audio**, tick **HCR Vocalizer** on the WCB the HCR is wired to, choose **Local**, then the **HCR Port**, the **Baud Rate** and the **Status Poll**. Prefer a hardware port (S1 or S2): the ports S3 to S5 are limited to 57,600 baud. For volume, the Booster also needs an always-on listener on that WCB's port: see [[Adding-DroidNet-to-Your-Droid]]. The HCR side is its `Config.txt`: **Connection** (default `Serial1`) and **BaudRate** (default 9600). Both ends need the same baud rate. See [HCR settings files](#hcr-settings-files).

## Everyday use

### Switching modes

In HCR mode the tab shows two panels. Press **Switch** on the **File Access mode** panel. A confirmation shows an estimate and warns that the droid goes silent. **Do not power off the droid while the HCR is being flashed.**

The tab then follows four stages:

1. **Check the HCR is quiet**: it waits for the droid to be quiet, then loads the file access firmware.
2. **Check the card for changes**: only new or changed files are copied. A progress bar shows the files checked and the file being copied.
3. **File Access mode**: you work on the card.
4. **Back to HCR mode**: press **Switch back** (about 50 seconds). DroidNet flashes your HCR firmware back and checks the HCR answers.

While the backup runs you can switch back at once: `Config.txt` and `AstromechVocalizer.txt` always finish first. When you leave, a result card says how it went and can be dismissed. If the session ended by itself (for example no SD card in the HCR, the backup made no progress, DroidNet could not save its progress on the Pi, or the file access firmware isn't the version this DroidNet expects), it says why. Switching back with unsaved settings edits asks first; unsaved edits are not written to the card.

If something fails the tab shows **The HCR needs attention** (see [Troubleshooting](#troubleshooting)).

### The SD card list

The **SD card** card lists the card's files: number, name, length, format, size and backup state. Filter by name, sort by #, Name, Length or Size, and **Show system files** reveals the clutter a computer leaves behind (names starting with a dot, and hidden or system entries).

- **Play** plays a file in your browser from the Booster's backup copy when there is one, and from the live card only for a file with no copy. Outside File Access mode a file with no copy can't be played.
- **Download** saves a copy.
- **Rename** and **Delete** work in File Access mode. Names starting with `~DN` and the HCR's settings files can't be renamed or deleted. Delete first copies the file to the Booster, so you can put it back.
- **Crop** (its own button on each backed-up WAV's row on a computer, in the ⋯ menu on a phone) opens the crop editor on the backup copy: see [[Media-Editor]]. An earlier WAV version has **Download** and **Crop** too.
- **Backup** says whether each file is **Saved**, or why not (**Too big**, **Never**, **WAVs off**, **No space**). Its menu lets you choose **As the policy says**, **Always** or **Never** for that file, and **Back up now** in File Access mode.

The HCR plays a sound by the number its name starts with: the first four characters, such as `0042`. A file that plays shows no label. A label beside the name says what is wrong: **Won't play: format**, **Won't play: busy channel**, **Won't play: bad header**, **Cut short**, **Numbered, not a WAV**, **Not numbered** (the name doesn't start with a sound number) or **Duplicate number**.

<!-- screenshot:hcr-sd-card - SD card list with a few sounds, play buttons, badges and backup states -->

![SD card list with the settings files and numbered sounds, play buttons, Won't play and Duplicate number badges and Saved backups](images/hcr-sd-card.png)

### Sounds

The **Sounds** card holds sounds waiting for the card. Add them any time; writing them needs File Access mode.

1. Drop audio files on the card or press **Choose files…** (or **+ Add sounds** in the SD card list). Files up to 200 MB are accepted.
2. DroidNet converts each to the one format the HCR plays: 16-bit, 44.1 kHz WAV, mono or stereo. A file longer than 60 minutes fails. Each row shows **Waiting to convert**, **Converting…** and then **Ready to write**, or **Failed** with the reason (**Retry** tries again).
3. Each sound gets a **Card name** like `0017Theme.wav`: the next free number above the highest on the card, then the name from the file. You can type a different name; it must start with four digits, end in `.wav` and be a name the card can hold.
4. Under **Conversion options**, tick **Even out loudness**, **Mix down to mono** or **Trim silence**.
5. Press the **▶** button to preview, **Remove** to take it off the Booster (nothing on the card changes), and untick any ready sound you don't want to write (ready sounds start ticked).
6. Press **Write N sounds to the card**. A confirmation lists what changes and about how long it takes.

**Renumber uploads automatically** controls numbers. Off: a file already numbered, like `0017Theme.wav`, keeps its number when it is free. On: every upload gets the next free number.

When a number is already on the card, you choose per sound:

- **Replace** removes every file with that number. A copy of each goes to the Booster first.
- **Add as a duplicate**: the HCR picks one of the files with that number at random.

A sound named like a card file asks you to overwrite it or add it under a new number.

If the Pi is too close to your space floor to keep a copy of what a change removes, DroidNet says **This can't be undone** and asks before going ahead without one.

<!-- screenshot:hcr-sounds - Sounds card with a converting sound, a ready sound and the Write button -->

![Sounds card with one sound ready to write, one still converting, and the Write button](images/hcr-sounds.png)

### Checking your commands before you renumber

Replacing, deleting or renaming a numbered file can change which file a command plays. Before any such change DroidNet checks the commands on this Booster: the newest backup of each WCB's stored commands, plus the WCB presets, the SHADOW button map and Comlink's commands. It lists, for example, "would play nothing" or "would pick at random from…". It only warns; it never blocks a change. A source it can't read is named as not checked.

### HCR settings files

The **HCR settings files** card edits `Config.txt` and `AstromechVocalizer.txt`. In File Access mode it reads the card live; otherwise it shows the last backup's copy, read-only. Choose the file, then **Form** or **Raw text**. After an edit a **Save Config.txt** or **Save AstromechVocalizer.txt** button appears.

- **Form**: grouped settings: **Volume and connection**, **Personality**, **Voice**, **Effects**, **Vocabulary** and **Memory**. Each setting has a short description and an **HCR docs** chip. **Reset all to Normal** resets the vocabulary.
- **Raw text** shows the file's text, with DroidNet's checks listed below it. A line the form can't handle is fixed here.
- A list shows **What the HCR changes at its next boot**.

Press the save button to write the file, or **Discard changes**. Saved changes take effect when you switch back to HCR mode. A save with warnings asks you to confirm, and one with errors is refused.

Changing **Connection** asks first: a wrong value leaves the HCR on USB only and cuts the WCB link. The HCR accepts only `Serial1`, `Serial3`, `Serial4`, `Serial7`, `I2C`, `I2C1` and `I2C2` (not `Serial2`, whatever the HCR's own docs say).

<!-- screenshot:hcr-config-editor - HCR settings files card in Form view with the Volume and connection group open -->

![HCR settings files card showing Config.txt in Form view with the Volume and connection group open](images/hcr-config-editor.png)

### Earlier versions and backups

DroidNet keeps a copy of each file its backup policy covers. Whenever you replace or delete a file from this tab it copies that file first, whatever the policy says (unless you confirm **This can't be undone**). A file the policy skips (a WAV over the size limit, **No WAVs**, **Never**, or no space under the floor) has no copy until you replace or delete it here, so a file that goes missing any other way can't be put back. A file whose content the backup never reached keeps all its earlier versions, and they have no **Delete copy**.

- Turn on **Show earlier versions** in the SD card toolbar. Each file lists its earlier versions, and a **Removed from the card** group lists files that are no longer there.
- **Put back** restores a version in File Access mode; the card's own copy of that file goes to the Pi first. In File Access mode each version has a tick box, and **Tick all** in **Removed from the card** ticks the newest version of every removed file. **Put back N files** in the SD card toolbar restores the ticked ones. **Delete copy** frees one copy's space.
- The **Backup storage** card shows the copies' size and the Pi's free space. **Download .zip** saves `hcr-card.zip`: the card as last seen, with each file the Booster has a copy of in a `card` folder, plus a `MANIFEST.txt` that lists them and any files left out, with the reason (not earlier versions, and not files no longer on the card). "As last seen" changes during a File Access session, as soon as its **Check the card for changes** stage finishes or is stopped. So once a session has checked a different card in the HCR, or the same card after it was wiped or reformatted, the zip is that new, empty or changed card and the old files are no longer in it. To keep a zip of the old card, download it before you switch to File Access mode with the new card in. The Booster's copies of the old files stay on the Pi either way: under **Removed from the card**, or as earlier versions where the new card has a file of the same name.
- **Delete all earlier versions…** deletes every earlier version (except those kept for a file the backup never reached) **and the copies of files no longer on the card**; only the copies of the files now on the card stay. Its confirmation says only that current files are kept, so put back anything you want from **Removed from the card** first.
- **Put everything back…** (File Access mode only) compares the card with the last known files, including the files DroidNet knew of on the card before this session checked it, and writes back what differs: files to add and files to replace. An old file whose name the card now uses for another file is not put back this way; put it back from that file's earlier versions. It never deletes, and only changes the settings files if you tick **Include Config.txt and AstromechVocalizer.txt when putting everything back**. Use it for a new or wiped card, but do it **before you switch back**: once you leave File Access mode, the last known card is the new card, and **Put everything back…** no longer includes the old files. After that, refill the card from **Show earlier versions**: **Tick all** in **Removed from the card**, tick the earlier version of any old file whose name the new card reuses, then **Put back N files**.

Nothing is deleted unless you ask. When a put-back includes `Config.txt`, the confirmation shows the card's `Connection` line, because a different saved value applies when the HCR next boots.

<!-- screenshot:hcr-earlier-versions - SD card list with Show earlier versions on, one file with two earlier versions and a Removed from the card group -->

![SD card list with Show earlier versions on: two earlier versions of 0002.wav, and 0003.wav under Removed from the card](images/hcr-earlier-versions.png)

### Silent sounds

The HCR plays only 16-bit 44.1 kHz WAV files; others are silent. When backed-up sounds are marked silent, a **Silent sounds** card names them. **Fix silent files** converts each one and adds it to **Sounds** under the same name, set to replace the silent file when you write. In the [[Media-Editor]], saving to **HCR Sounds** (**Add to HCR Sounds**) adds a sound to **Sounds**, on whichever Booster the HCR is plugged into. Cantina Studio's **Load song ▾ → From HCR or CHiRP…** reads the HCR's sounds: see [[Cantina-Studio]].

### HCR volume

Comlink View's **HCR Volume** card shows and sets the Vocalizer, WAV A and WAV B levels. It needs: (a) the HCR wired to this Booster's own WCB (**Local** in the [[WCB-Wizard]]); a WCB that only routes `;H` to another board gives **Control only: this Signal Booster cannot read the volume**; and (b) an always-on listener on that WCB's port ([[Adding-DroidNet-to-Your-Droid]]); without it the **HCR Volume** card doesn't appear in Comlink View, and setting the volume is refused. The Booster reads the levels every few seconds. During a session the card says **HCR in File Access mode: volume changes wait until it finishes**.

## WCB commands

The HCR is on a WCB serial port, so the WCB's `;H` commands reach it:

| Command                           | What it does                                      |
| --------------------------------- | ------------------------------------------------- |
| `;H,VOL,<V\|A\|B>,<n>`            | Set the Vocalizer, WAV A or WAV B volume, 0 to 99 |
| `;H,VOL,<n>`                      | Set all three                                     |
| `;H,PLAY,A,<n>` / `;H,PLAY,B,<n>` | Play sound number `n` on WAV channel A or B       |

Put a flourish token ahead of an HCR sound in a stored command so the dome and pie panels move with it: see [[Automating-with-WCB-Commands]]. Renumbering sounds can change what these commands play: see [the check above](#checking-your-commands-before-you-renumber). Commands to the HCR are refused during a File Access session.

## Troubleshooting

| What you see                                                                  | What to do                                                                                             |
| ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| **No HCR is connected over USB**                                              | Plug the HCR's Teensy into the Booster and wait a moment                                               |
| No Switch button; "Step 1" or "Step 2" shows                                  | Identify the HCR, then upload the `.hex` for its pitch                                                 |
| Upload refused: not a known HCR firmware image                                | Use the V5 release image DroidNet knows (one of the nine, Pitch −4 to 4), unmodified, for a Teensy 4.1 |
| **The Pi has less than 50 MB free**                                           | Delete old backups (**Backup storage**), then switch again                                             |
| **File Access mode could not start: there is no SD card in the HCR**          | Put the card in the HCR and try again                                                                  |
| **The file access firmware is not the version this DroidNet expects**         | Install the latest update from the [[Updating]] page                                                   |
| Banner: **Do not power off the droid**                                        | Wait. DroidNet is flashing or restarting the HCR, or writing to the card                               |
| **The HCR needs attention**                                                   | Read **What happened**, then use the buttons below                                                     |
| A sound won't write: "Switch to File Access mode to write sounds to the card" | Press **Switch** first                                                                                 |
| "Number … is already on the card"                                             | On that sound choose **Replace** or **Add as a duplicate**, then write again                           |
| A WCB or Comlink command to the HCR is refused: "HCR maintenance is running"  | Switch back to HCR mode                                                                                |
| An update or reboot is refused                                                | Switch back to HCR mode first                                                                          |

**The HCR needs attention** appears when a session stops part way. Keep the droid powered and use the buttons offered:

- **Try recovery again** boots or restores the HCR.
- **Boot what is on the Teensy** only restarts it. Use it when the HCR firmware was never erased.
- **Restore the stored HCR image** flashes your uploaded `.hex` back.
- **The HCR is working again** checks the HCR answers and ends the session.
- **Abandon this session**: only after you put the firmware back yourself. DroidNet stops watching the HCR.
- **What USB shows now** and **Technical details** help when asking for support.

If recovery keeps failing, **If recovery keeps failing: the Program button** gives the steps: leave the droid powered, press the Teensy's Program button once and let go (the red LED glows dim), then recover. **Do not hold the button for 13 to 17 seconds:** that erases the whole Teensy.

## Related pages

- [[What-You-Need]]
- [[Config-Tab]]
- [[WCB-Wizard]]
- [[WCB-Tab]]
- [[Automating-with-WCB-Commands]]
- [[USB-Devices-Tab]]
- [[Comlink-Tab]]
- [[Cantina-Studio]]
- [[Media-Editor]]
- [[Adding-DroidNet-to-Your-Droid]]
