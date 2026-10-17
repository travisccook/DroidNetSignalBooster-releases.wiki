# CHiRP Tab

The CHiRP tab lets you change the sounds and settings on joymonkey's CHiRP audio trigger from the Signal Booster, without opening the droid to take out its SD card.

## What it does

The CHiRP keeps its sounds on a microSD card. The tab switches the board into SD mode, so the card shows up on the Booster as a USB drive, and then lets you browse, preview, upload, rename and delete sounds, and edit the board's settings file (`CHIRP.INI`). When you eject, the board goes back to playing sounds.

The tab has these cards:

- **Board** shows whether the board is **Live** (it plays sounds) or in **SD access** (the card is mounted for editing), with the serial port, **Detect**, **Enter SD Mode** and **Eject & Return to Serial**.
- **Sound Card** is the card's folders and sounds.
- **Board Settings** (`CHIRP.INI`) holds the board's settings.
- **Waiting for the card** appears when sounds sent from the crop editor are waiting.

**Changes to the card apply only after the board is power-cycled.** The board reads the card once, at power-up, so a new sound, a rename or a changed setting is not heard until the CHiRP loses power and gets it back (for example when the droid is restarted). After you eject, the tab shows a reminder.

The CHiRP tab is **off until you switch it on** in **Config → Features → Optional Features**: switch on **CHiRP Audio Trigger**. See [[Config-Tab]].

<!-- screenshot:chirp-board-and-card - CHiRP tab in SD access mode with the Board card, a folder of made-up sounds and the player -->

![CHiRP tab in SD access mode with the Board card, the R2D2 folder's sounds and the player](images/chirp-board-and-card.png)

## What you need

- A Signal Booster (see [[What-You-Need]]).
- joymonkey's CHiRP audio trigger, a Pi Pico 2 board, with a microSD card and its USB connector plugged into the Booster. Its firmware is joymonkey's own: [joymonkey/CHIRP](https://github.com/joymonkey/CHIRP). DroidNet doesn't change it.
- Optional: a WCB, if you want the droid to play CHiRP sounds from commands. The WCB's serial port goes to the CHiRP's serial input. See [[WCB-Tab]].

![What you need for CHiRP: Booster, CHiRP and an optional WCB](images/diagram-need-chirp.png)

- **Signal Booster:** see [[What-You-Need]].
- **CHiRP:** this page.
- **WCB:** optional; see [[WCB-Tab]].

**Already have WCBs?** The CHiRP tab needs only USB, so your WCBs need no change. A WCB comes in only if you want commands to play CHiRP sounds: wire one of its serial ports to the CHiRP's serial input.

## Set it up

1. Open **Config → Features → Optional Features** and switch on **CHiRP Audio Trigger**. The **CHiRP** tab appears.
2. Plug the CHiRP into the Booster with USB.
3. Open the **CHiRP** tab and press **Detect**. The Booster tries the free serial ports that belong to a Pico board and asks each for its manifest; the one that answers is selected and remembered. If it finds nothing, the board says **No CHiRP found**: check the cable, then press **Detect** again or choose the port yourself in **Serial port**.

The port list starts on **Choose the CHiRP's port** and never picks a port for you. Choose carefully: **Enter SD Mode** sends its switch command to whichever port is selected, and it must not be your WCB's.

## Everyday use

**Edit the card.**

1. Press **Enter SD Mode**. The board switches to USB drive mode and the Booster mounts the card, which can take several seconds. The Board card says the droid's audio is paused while you edit, and a **CHiRP card mounted** badge appears in the header on every tab.
2. Browse the **Sound Card**. Folders are named by bank: for example `1A_R2D2` is Bank 1, Page A. Click a sound to preview it.
3. Add sounds with **Choose files…** or by dropping them on the card. WAV, MP3, AAC, M4A and OGG files are accepted. Name files `name_01.wav`, `name_02.wav` to make a set of variants, and the board picks one at random each time.
4. Use **New folder** to make a folder, for example `1B_Vocals`, and the **Rename** and **Delete** buttons on a row to tidy up. Deleting can't be undone: the Booster keeps no copy, and it asks first (for a folder, every sound in it is deleted).
5. Press **Eject & Return to Serial**. The Booster flushes your edits to the card and unmounts it before the board returns to normal. Always eject before you unplug or power off.
6. Power-cycle the CHiRP so it reads the card.

**Crop and fix sounds.** In SD mode each sound has a **Crop** button, and each folder has **Match loudness** and **Convert to WAV**. The [[crop editor|Media-Editor]] can also fade, change volume and split a sound. A sound you send to the CHiRP while the card is in the droid waits in a **Waiting for the card** list on this tab. The **Put them on the card** button stays greyed out until the board is in SD mode; press it then to copy them across. The trash button on a row removes a waiting sound for good without writing it. Power-cycle the CHiRP afterwards like any other card change.

**Load a song into Cantina Studio.** In [[Cantina-Studio]], **Load song ▾ → From HCR or CHiRP…** lists the CHiRP's sounds; if the card is closed, use **Open card** there. Pick a sound to load it as a song.

### Board settings

In SD mode the **Board Settings** card shows the board's settings. Change them and press **Save settings**; they apply at the board's next power-up.

| Setting | What it does |
| --- | --- |
| **Bank 1 page** | Which page of droid vocals the board starts on |
| **Simultaneous sounds** | How many sounds can overlap, from 1 to 10 |
| **Stream buffer** | **SMALL**, **MEDIUM** or **LARGE**: larger buffers ride out busy moments, smaller ones start faster |
| **One sound at a time** | Each new sound cuts off the last |
| **Baud rate** | The speed of the board's serial input. Set it to match the WCB serial port that sends the commands |
| **Cache Bank 1 to flash** | Copies the droid vocals to the board's own flash for a faster response |

The card also shows the board's firmware version. Settings the tab doesn't show are left as they were.

## WCB commands

The CHiRP plays sounds from text commands sent into its serial input. The [[WCB tab|WCB-Tab]]'s **Builder** has a CHiRP library, so you can pick a command and fill in its fields. Send the command out of the WCB serial port the CHiRP is wired to, written as `;S<port>` followed by the command (see [[Automating-with-WCB-Commands]] for the form). The WCB port's baud rate must match the CHiRP's **Baud rate** setting. The library is marked as community-contributed.

| Command | What it does | Example |
| --- | --- | --- |
| `PLAY:{index}` | Play sound number `index` | `PLAY:5` |
| `PLAY:{index},{bank},{page},{volume}` | Play a sound from a bank (1 to 6) and page (A to Z) at a volume (0 to 99) | `PLAY:5,2,A,80` |
| `STOP` | Stop all sounds | `STOP` |
| `STOP:{stream}` | Stop one stream (0 to 9), or all with `*` | `STOP:1` |
| `VOL:{volume}` | Set the volume (0 to 99) | `VOL:75` |
| `VOL:{stream},{volume}` | Set one stream's volume | `VOL:1,60` |
| `STAT:{stream}` | Ask what a stream is doing | `STAT:0` |
| `LIST` | List the tracks | `LIST` |
| `GMAN` | Get the manifest | `GMAN` |
| `GNME:{bank},{page},{index}` | Get a sound's file name | `GNME:1,A,3` |
| `BAUD:{rate}` | Set the serial speed (2400, 9600, 19200, 38400, 57600 or 115200) | `BAUD:115200` |
| `BPAGE:{page}` | Set the Bank 1 page | `BPAGE:A` |
| `CCRC` | Clear the flash CRC | `CCRC` |
| `MUSB:{on}` | Switch SD mode on (1) or off (0) | `MUSB:1` |
| `PVOICE:{filename}` | Speak a debug phrase | `PVOICE:HELLO` |
| `CHRP:{startHz},{endHz},{durationMs}` | Play a generated sweep | `CHRP:200,2000,500` |

## Troubleshooting

| What you see | What to do |
| --- | --- |
| No CHiRP found. Connect it over USB and press Detect, or choose its port. | Check the USB cable, then press **Detect**. Ports another feature is using, such as a WCB with an always-on listener, are skipped |
| Choose the CHiRP's port first (or press Detect). | Pick the port in **Serial port** before **Enter SD Mode** |
| The card takes a while to appear | The card can take 4 to 5 seconds to show up after the switch; the Booster waits up to 15 seconds |
| The board did not switch modes | Read the message under the board, then try again. If it keeps failing, power-cycle the CHiRP |
| CHiRP is still in Mass-Storage mode … a GPIO 7 jumper may be holding it | A jumper on the board's GPIO 7 pin holds it in SD mode. Remove the jumper |
| umount failed (card may be busy) | Something is still using the card. Wait a moment and press **Eject & Return to Serial** again |
| The board's USB stops answering after a switch | Power-cycle the CHiRP. A hub-port reset did not bring it back on the bench, a power cycle did. Avoid switching in and out of SD mode more often than you need |
| New sounds don't play | The board reads the card at power-up: power-cycle it |

## Related pages

- [[Config-Tab]]
- [[WCB-Tab]]
- [[Automating-with-WCB-Commands]]
- [[Cantina-Studio]]
- [[Media-Editor]]
- [[What-You-Need]]
