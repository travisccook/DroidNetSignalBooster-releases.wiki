# Media Editor

## What it does

The Media Editor crops and edits videos and sounds right on the Signal Booster, so you do not have to take a file to a
computer. It is not a tab. It opens as an overlay from a **Crop** button in four places, and the Pi does the work with
ffmpeg, so it works from a phone as well as a laptop.

With it you can:

- Trim the start and end of a Display video, a Cantina Studio song, a CHiRP sound or a backed-up HCR sound.
- Frame a video so the part you want fills the droid's display.
- Fade, change the volume of, or change the format of a sound, and hear the result before you save.
- Split one file into several pieces.
- Save the result to several places at once, including the HCR and the CHiRP card.
- Change a whole CHiRP folder in one go.
- Keep a revert copy of every original you replace.

### Where the Crop button is

| Where | The button |
| --- | --- |
| [[Display-Tab]] | **Crop** on every video in the library, next to **Play** and **Delete**. |
| [[Cantina-Studio]] | **Crop** (with a scissors icon) in the song strip. It appears once the session is saved and its song is on the Booster. |
| [[CHiRP-Tab]] | **Crop** on each sound on the card, shown while the card is in SD Mode. |
| [[HCR-Tab]] | **Crop** on each backed-up WAV sound in the SD card table (on a phone it sits in the **⋯** menu), and on an earlier version when **Show earlier versions** is on. It opens the Pi's backup copy read-only. |

If **Crop** says the device needs a software update, install the latest update from **Config → System → System
Update** and try again.

## Set it up

Nothing needs setting up. Two things are worth knowing:

- Sending a sound to the HCR or CHiRP needs that hardware in the droid. See [[HCR-Tab]] and [[CHiRP-Tab]].
- The **Storage** card in [[Config-Tab]] (under **System**) is where you review and delete revert copies. See
  [Revert copies and storage](#revert-copies-and-storage).

## Everyday use

### Trim

The editor opens with the whole file selected.

<!-- screenshot:media-editor-crop - The Media Editor open on a Display video, with the start and end handles, the thumbnail strip and the Frame for the display box -->

![The Media Editor on a Display video with the start and end handles on the thumbnail strip and Frame for the display on](images/media-editor-crop.png)

1. **Drag the start and end handles.** A sound shows two waveforms: a tall detail view zoomed in on about ten seconds
   around the start, and a thin overview of the whole sound. Drag handles in either one. A video shows the picture
   with a strip of thumbnails underneath.
2. **Zoom** a sound with **−**, **+** and **Fit** in the corner of the detail view, Ctrl-scroll (⌘-scroll on a Mac) or
   a two-finger pinch.
3. **Listen.** **Play selection** plays just the part you are keeping, with your fades and volume change applied.
   **Play from playhead** starts at the red playhead, and **Loop** repeats it. Click a waveform to move the playhead.
4. **Set exact points.** Under **Trim & split**, **To playhead** sets the start or end at the playhead, **−** and **+**
   nudge by a tenth of a second (one frame for videos), or type a time such as `0:12.5`.

While a sound loads you see **Loading sound…** and then **Drawing waveform…**. If it cannot be loaded or your browser
cannot play it, you can still trim by typing times.

Keyboard: Space plays or pauses, `[` and `]` set the start and end at the playhead, and the arrow keys move a focused
handle (hold Shift for bigger steps).

### Frame a video

The droid's display is 5:4 (720×576 by default). Normally the middle of the picture fills it. Turn on **Frame for the display**
and drag the box over the part you want to keep. **Center** puts it back in the middle. The **Zoom** slider (1.00× to
4.00×) shrinks the box to show a smaller part of the picture. A small source looks softer at high zoom.

A framed or trimmed video is always saved as an MP4 at the display's size.

**Quick cut** copies the video instead of re-encoding it, which is almost instant even for long files. The start can
only land on a keyframe, so it may begin a little earlier than you chose, and it cannot frame or fade. Use it when a
video is too long to re-encode; the editor tells you when that is.

### Edit a sound

<!-- screenshot:media-editor-sound - The Media Editor open on a sound, with the waveforms, the Sound column (fades and volume) and the first Save to card -->

![The Media Editor on a Cantina song with both waveforms, the Sound column and the first Save to card](images/media-editor-sound.png)

The column next to **Trim & split** holds the sound edits. You hear them when you press play.

- **Fade in** and **Fade out**, in seconds. You can also drag the orange dots at the top of the detail view.
- **Volume**: **No change**, **Adjust** (a slider from −20 to +20 dB), **Normalize peaks** (the loudest point goes to
  −1 dB) or **Match loudness** (about −16 LUFS). The loudness preview is an estimate, so the saved file can sound very
  slightly different.
- **Soften cut edges (stops clicks)** adds a tiny fade at each cut of a WAV file. It is on by default.

Format is chosen per place, not here: see **Save to** below.

WAV songs are trimmed to the exact sample. MP3 and other compressed sounds are trimmed without re-encoding when you
change nothing else, so they lose no quality. Any fade, volume or format change re-encodes the sound.

For a video, **Fade from black** and **Fade to black** are previewed on the picture while you play. They need **Quick
cut** off.

### Split into pieces

**Split at playhead** marks the playhead as a split point. Each point appears as a chip you can remove with ×. Every
split cuts the selection into another piece, and the save button then counts them (for example **Save 3 pieces**).
Each piece is saved as its own file:

- Display copies are named `<name>-1`, `<name>-2` and so on.
- CHiRP copies take the next free variant numbers.
- Pieces sent to the HCR keep one description and take the next free numbers.

Pieces are always new files, so **Replace** and **A new Cantina session** are off while there are split points. A
Cantina session holds one song, so Cantina has no split points. You can make up to 50 pieces.

### Save to one or more places

<!-- screenshot:media-editor-batch - The Save to section with several places ticked and the "When you press Save" summary -->

![Save to with this session, HCR Sounds and the CHiRP card ticked, and When you press Save listing all three](images/media-editor-batch.png)

**Save to** lists every place the result can go, one card each. Tick as many as you like: one Save can replace a
Cantina song, add it to the HCR and put it on the CHiRP card. Each ticked card opens its own settings and says exactly
what it changes. **When you press Save** lists what will happen, and the button names the one place (**Replace**,
**Add to HCR Sounds**, **Send to CHiRP**, **Start the session**) or counts them (**Save to 3 places**).

| Opened from | The file itself | HCR | CHiRP | A new Cantina session |
| --- | --- | --- | --- | --- |
| Cantina song | Replace the song, or a new session | yes | yes | not offered |
| CHiRP sound | Replace, or the next variant | yes | itself | yes |
| HCR backup | read-only | yes | yes | yes |
| Display video | Replace, or a new video | not offered | not offered | not offered |

The editor remembers, in your browser, which places you ticked the last time you saved the same kind of file and ticks
them again (**Ticked like last time**). Names are never remembered.

- **Format.** When the file is a sound (not a video), its own card has a **Format** row: keep the format, or save as
  **WAV**, **MP3** or **HCR WAV** (16-bit, 44.1 kHz, the only WAV the HCR plays). The CHiRP card has its own **Format**
  row with **Keep the format**, **WAV** and **MP3**. The HCR card has no choice: it always saves HCR WAV, and the new
  Cantina session card keeps the sound's format. When a destination needs one format, the editor says which.
- **The file itself.**
  - **Replace** swaps the file in place. A Cantina song becomes the cropped song and needs **Re-analyze** afterwards. A
    Display video keeps its serial trigger. You cannot replace the video that is on the display right now; stop it
    first.
  - **Save as a new…** keeps the original. A Cantina copy is a new session called "… (cropped)" with the same panels,
    patterns and serial commands but no beats. A CHiRP copy is the next variant: cropping `chat_03.wav` saves
    `chat_04.wav`, and a sound that is not part of a variant set gets `-crop` added (`hello-crop.wav`). A Display copy
    gets a new name and no serial trigger.
- **HCR Sounds.** Always saves an HCR WAV and adds it to the HCR tab's **Sounds** list. Write it to the card from the
  [[HCR-Tab]] in File Access mode, like any sound you add there. The HCR plays a sound by the four-digit
  number its name starts with, so you choose how to name it:
  - **New sound, next number** is the default. The number is fixed and shown; you edit only the description after it.
    (Opened from an HCR backup whose card file can be replaced, the editor starts on **Replace a card file** instead.)
  - **Replace a card file** picks a sound already on the card, sorted by number (`0015 · Jedi.wav`). The old file is
    copied to the Pi first. The list is missing when there is no card list: the HCR is not in File Access mode and has no backup.
  - **Custom name** takes a full name you type, like `0042Beep.wav`. It must start with four digits; `.wav` is added
    if you leave it off.

  With split points only **New sound, next number** is offered. **HCR Sounds** always saves on the Booster the HCR is
  plugged into, even when you crop on another Booster in the droid. If no Booster has the HCR, or it is not answering,
  **HCR Sounds** is unavailable and the editor says why. See [[Multi-Booster-Droids]].
- **The CHiRP card.** Takes a folder and a name. In SD Mode the file goes on the card straight away. Otherwise it
  is not written yet: it waits on the Pi and the [[CHiRP tab|CHiRP-Tab]] lists it under **Waiting for the card**. Enter SD Mode and
  press **Put them on the card** (greyed out until the board is in SD Mode). MP3, WAV, AAC, M4A and OGG stay as they are; anything else is sent as WAV.
- **A new Cantina session.** Starts a session on this Booster with the sound as its song. Open it in
  [[Cantina-Studio]] and press **Re-analyze** to find the beats.

**Keep a revert copy** is on by default with **Replace**. The editor shows how big the copy is and warns when the Pi
would run low on space, but lets you decide.

When every place is saved the editor closes. If one fails (the CHiRP card left SD Mode, say), the others are still
saved: the editor stays open with a list of what worked, and **Try that place again** redoes only the one that
failed. **Cancel**, ✕ and Esc ask before throwing away changes. A crop keeps running if you close the editor; open
**Crop** on the same file again to see its progress.

After you crop a Cantina song, [[Cantina-Studio]] shows **The song was cropped** with a **Re-analyze** button. Nothing
is shifted for you, and **Save to Library** warns you first but never stops you.

### Change a whole CHiRP folder

In SD Mode each CHiRP folder with sounds has two buttons. Both change only the sounds in the folder on screen (not its
subfolders), ask first, and keep a revert copy of every original. The question tells you how much space the copies
take.

<!-- screenshot:media-editor-folder-job - The progress window for a CHiRP folder Match loudness job -->

![Match loudness progress window for a CHiRP folder, part way through, with Cancel](images/media-editor-folder-job.png)

- **Match loudness** brings every sound to about the same loudness.
- **Convert to WAV** converts the sounds that are not WAV already. It only appears when the folder has a sound that is
  not WAV. WAV files are larger on the card.

A progress window shows how far along it is and lists any sound that could not be changed, and why. The others are
still done.

### Fix silent files (HCR)

The HCR plays only 16-bit 44.1 kHz WAV files; others are silent. When backed-up sounds in the HCR tab's SD card table
are marked silent, a **Silent sounds** card names them and offers **Fix silent files**. It converts each one and adds
it to **Sounds** under the same name, set to replace the silent file on the card. Write them in File Access
mode.

### Revert copies and storage

- **Revert to original** appears in the editor when a revert copy exists. It puts the original back, including its old
  name and serial trigger for a Display video.
- **Config → System → Storage** shows what is using the Pi's space and lists every revert copy with **Revert** and
  **Delete**, plus **Delete all revert copies**. A copy whose file was later deleted is marked "file deleted" and can
  still be restored.
- Sounds waiting for a card (sent to CHiRP outside SD Mode, and the HCR tab's **Sounds** list) are listed on the same
  card under **Waiting for a card**, with their size and **Delete**.

<!-- screenshot:config-storage - The Storage card in Config with the space bar, revert copies and Waiting for a card -->

![Storage card in Config with the space bar, two revert copies and one sound waiting for a card](images/config-storage.png)

DroidNet never deletes a revert copy by itself, except for a Cantina Studio song: deleting the session, or saving it
with a different song, removes the revert copy of the old song. Replacing the same file again keeps the first original,
so it costs no extra space.

## Troubleshooting

- **"Couldn't load the sound."** The Pi did not finish sending it, usually because of a weak WiFi link. Press **Try
  again**, or trim by typing times.
- **"This browser can't preview this video."** Some browsers cannot play some formats, such as HEVC phone videos in
  Chrome. The thumbnails and typed times still work, so you can crop without the preview.
- **"This device can re-encode up to … of video."** The part you kept is too long to re-encode on this Pi. Keep less,
  or use **Quick cut**.
- **"Another crop is still running."** The Pi does one crop at a time, and a folder job counts as one. Wait for it to
  finish.
- **A sound from an HCR backup will not save over itself.** HCR backups are read-only. Choose **HCR Sounds** or
  **CHiRP** under **Save to**.
- **The HCR file name is refused.** The HCR needs a name that starts with its four-digit number, like `0042.wav`.
  **New sound, next number** picks the number for you.

## Related pages

- [[Display-Tab]]
- [[Cantina-Studio]]
- [[CHiRP-Tab]]
- [[HCR-Tab]]
- [[Config-Tab]]
- [[What-You-Need]]
