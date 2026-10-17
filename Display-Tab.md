# Display Tab

## What it does

The Display tab shows videos and photos on a screen connected to your Booster's HDMI port: droid eyes, event signage, or
visual effects. You upload files, play or show them from the tab, crop videos to fit the screen, and give each file a
serial trigger so a WCB can start it.

<!-- screenshot:display-overview - Display tab showing Display Status card and Video Library -->

![Display tab showing Display Status card, Video Library, and Image Library](images/display-overview.png)

## What you need

- A Signal Booster (see [[What-You-Need]]). The Display tab appears on every supported Pi model (Pi 3, Pi Zero 2 W and Pi 4).
- A screen with an HDMI input, connected by HDMI. A Pi Zero 2 W has a mini-HDMI port, so it needs a mini-HDMI cable or adapter.
- Videos play without sound: the Booster sends the picture only.

![What you need for the Display tab: Booster and an HDMI screen](images/diagram-need-display.png)

- **Signal Booster:** see [[What-You-Need]].
- **Screen:** this page.

**Already have WCBs?** Showing videos needs no WCB. A WCB that carries serial commands can start a video; see [[Automating-with-WCB-Commands]].

## Set it up

1. Connect the screen to the Booster's HDMI port. The Display tab appears by itself when the Booster is a supported Pi
   model. There is no switch for it in Config.
2. Open the **Display** tab and check the **Display Status** card:

   | Field               | What it shows                                                   |
   | ------------------- | --------------------------------------------------------------- |
   | **Pi Model**        | The Pi model of this Booster                                    |
   | **Video Player**    | **Available** or **Not Available** (the video player is ffmpeg) |
   | **HDMI Power**      | Whether the HDMI output is on or off                            |
   | **Videos**          | How many videos are in the library                              |
   | **Images**          | How many images are in the library                              |
   | **Current Display** | The image on screen, or **None**                                |

3. Upload a video or an image (see below), then press **Play** or **Show**.

### Upload a video

Click **Choose video…** on the **Upload Video** card, or drag a video onto the card. Drop one video at a time. A progress
bar tracks the upload.

- **Formats:** `.mp4`, `.mkv`, `.avi`, `.mov`, `.webm`.
- **Best results:** encode to 720×576 H.264. Larger videos play slowly.
- **Size limit:** 200 MB, or 64 MB on a Pi Zero 2 W. A file over the limit is refused with a message that names the
  limit.

### Upload an image

Click **Choose image…** on the **Upload Image** card, or drag an image onto the card.

- **Formats:** `.jpg`, `.png`, `.gif`, `.bmp`, `.webp`.
- **Size:** 720×576 fills the screen.
- **Size limit:** the same as for videos.

## Everyday use

### How playback works

- A video plays once and the HDMI output then switches off. There is no loop. Press **Play** again to repeat it.
- An image stays on screen until you hide it.
- Only one thing is on screen at a time. Playing a video replaces an image, and showing an image replaces a video.
- **Play** always starts the video from the beginning.

### The libraries

The **Video Library** and **Image Library** list each file with its size and date. **Refresh** reloads a list.

| Library       | Buttons                        |
| ------------- | ------------------------------ |
| Video Library | **Play**, **Crop**, **Delete** |
| Image Library | **Show**, **Delete**           |

Each row also has a **Trigger** and a **Time limit** field, covered under WCB commands below.

### Now showing

The **Display Status** card has a **Now showing** line with the video or image last started from this page (or by a
serial trigger), and buttons for it:

- **Pause**, which becomes **Resume** while the video is paused
- **Stop video**
- **Hide image**

The Booster cannot ask the player what it is showing, so the line is what was last started, not a live reading.

### Crop a video

**Crop** opens the shared crop editor, where you can trim a video and frame it to fill the screen. See
[[Media-Editor]] for everything it does. You cannot replace the video that is on screen right now: stop it first, or
save the result as a new video.

## WCB commands

A WCB can show a file for you. Every file can carry a trigger, and a few fixed commands stop, pause and resume what is
on screen. The prefix defaults to `@D`.

The **Serial Triggers** card has the **WCB commands** settings:

- **Enable serial triggers** is the master switch.
- **Prefix** defaults to `@D`.
- A status line says which ports have an always-on listener, or links to the setup (**Set up always-on**) when none is
  running. Triggers only fire while a listener is reading the WCB's USB stream.

In each library row:

- **Trigger:** the name that fires the file. Letters and digits only. **use name** fills it from the file name.
- **Time limit:** seconds to show the file when a trigger starts it. For a video the field says **full** (it plays to
  the end), for an image **none** (it stays up until stopped).

Edits save as soon as you leave the field.

| Command      | What it does                                                            |
| ------------ | ----------------------------------------------------------------------- |
| `@DIntro`    | Show the file whose trigger is `Intro`                                  |
| `@DIntro,30` | Show it, then stop after 30 seconds (`,0` removes the file's own limit) |
| `@Dstop`     | Stop whatever is showing                                                |
| `@Dpause`    | Pause the video; a running time limit waits too                         |
| `@Dplay`     | Carry on (`@Dresume` does the same)                                     |

A video started by a command skips ahead to keep time with a song started by the same command. The full setup, rules
and the path from a WCB to the Booster are in [[Automating-with-WCB-Commands]].

<!-- screenshot:display-serial-triggers - Display tab Serial Triggers card and a Video Library row with its Trigger and Time limit fields -->

![Serial Triggers card above the Video Library, each video with its Trigger and Time limit fields](images/display-serial-triggers.png)

## Diagnostics

The **System Diagnostics** card at the bottom of the tab has three buttons: **Check video**, **Check images** and
**Clear**. Each prints a report of what the Booster found: the video player, the HDMI state, the media folders and free
disk space. Read it when a video or image does not appear.

## Troubleshooting

### The Display tab is missing

- The tab shows on a Pi 3, Pi Zero 2 W or Pi 4. On any other Pi model the Booster hides it.
- You may have hidden it. Open **Settings** (the gear in the header) and check the tab's switch.
- Hard-refresh the page (Ctrl+Shift+R / Cmd+Shift+R) so it checks again.

### No picture on the screen

- Check that the HDMI cable is seated at both ends and the screen is on the right input.
- **HDMI Power** shows **off** when nothing is playing. Press **Play** or **Show** to switch it on.
- A Pi Zero 2 W needs a mini-HDMI cable or adapter.

### A video won't play

- **Video Player** must show **Available**. If it shows **Not Available**, run **Check video**.
- Encode the video to H.264 at 720×576. Larger videos play slowly.

### An image does not show

- Check the format (`.jpg`, `.png`, `.gif`, `.bmp`, `.webp`) and run **Check images**.
- Check **HDMI Power** in the status card: it shows whether the HDMI output is on.

### The screen goes dark after a video

That is expected: the HDMI output switches off when a video ends or you press **Stop video**, and when you hide an image.

### A serial trigger does nothing

- Check the status line in the **Serial Triggers** card. Without an always-on listener, triggers cannot fire.
- Check that **Enable serial triggers** is on and the file has a trigger. A trigger cannot be `stop`, `pause`,
  `resume` or `play`.
- Make sure the command arrives as a whole line. Setup is in [[Automating-with-WCB-Commands]].

## Related pages

- [[Automating-with-WCB-Commands]]: start a video or photo from a WCB command
- [[Media-Editor]]: crop and frame Display videos
- [[Config-Tab]]: the always-on listener setup and Storage
- [[Dashboard-Tab]]: the Display (HDMI) service indicator
- [[Troubleshooting]]: general troubleshooting
