# Display Tab

The Display tab manages video and image playback on an HDMI-connected screen — useful for
droid eyes, event signage, or visual effects.

<!-- screenshot:display-overview - Display tab showing Display Status card and Video Library -->
![Display tab showing Display Status card, Video Library, and Image Library](images/display-overview.png)

---

## What you need

- A Signal Booster (see [[What-You-Need]]). The Display tab appears on every supported Pi model (Pi 3, Pi Zero 2 W and Pi 4).
- A screen with an HDMI input, connected by HDMI. A Pi Zero 2 W has a mini-HDMI port, so it needs a mini-HDMI cable or adapter.
- Videos play without sound: the Booster sends the picture only.

![What you need for the Display tab: Booster and an HDMI screen](images/diagram-need-display.png)

- **Signal Booster:** see [[What-You-Need]].
- **Screen:** this page.

**Already have WCBs?** Showing videos needs no WCB. A WCB that carries serial commands can start a video; see [[Automating-with-WCB-Commands]].

## Availability

> **Note:** The Display tab button is **hidden** until two conditions are both met:
>
> 1. The Signal Booster is running on a **supported Pi model** (Pi Zero 2 W, Pi 3, or Pi 4).
> 2. The page has loaded and confirmed hardware support via the `/api/display/status` check.
>
> If you do not see a Display tab, your device is not running a supported model. The original
> Pi Zero W is **not supported** in Signal Booster 2.0.

**Supported models:**

| Pi Model | Display Support |
|----------|----------------|
| Pi Zero 2 W | Supported |
| Pi 3 | Supported |
| Pi 4 | Supported |
| Pi Zero W | Not supported (v1.4 only) |

Unlike most optional features, Display has **no enable/disable toggle** in Feature Management.
The tab appears automatically when a supported Pi model is detected.

---

## Display Status

The status card at the top of the tab shows:

| Field | Description |
|-------|-------------|
| **Pi Model** | Raspberry Pi model detected on this device |
| **Video Player** | Whether a compatible video player (ffmpeg) is available |
| **HDMI Power** | Current HDMI output state (`on` or `off`) |
| **Videos** | Count of videos in the library |
| **Images** | Count of images in the library |
| **Current Display** | Name of any image currently shown on screen (`None` if idle) |

---

## How Playback Works

Understanding the playback model avoids surprises:

- **Video plays once, then HDMI powers off.** When a video ends (or is stopped), the HDMI
  output is turned off automatically. There is no loop mode. If you want the video to play
  again, press **Play** a second time.

- **Images stay on screen until hidden.** When you show an image it stays on screen
  indefinitely — across reboots of the web interface — until you click **Hide** for that
  image.

- **Video and image display are mutually exclusive.** Showing an image stops any currently
  playing video; playing a video stops any currently displayed image. Only one piece of
  content can be on screen at a time.

- **Play resumes a paused video.** Clicking **Play** on a video that is already paused
  resumes it from the paused position rather than restarting from the beginning.

---

## Video Management

### Uploading Videos

1. Click **Choose File** under the **Upload Video** card.
2. Select a video file from your computer.
3. Click **Upload Video**.
4. A progress bar tracks the upload. Large files take longer over Wi-Fi.

**Recommended format:** 720p H.264 MP4 (`.mp4`). The player writes directly to the
framebuffer at the display's native resolution (typically 720×576).

**Accepted formats:** `.mp4`, `.mkv`, `.avi`, `.mov`, `.webm`

### Video Library

Each uploaded video appears in the **Video Library** with its file size and upload date.
Available actions per video:

| Button | Action |
|--------|--------|
| **Play** | Start playback (or resume if paused) |
| **Pause** | Pause playback mid-video |
| **Stop** | Stop playback and turn HDMI off |
| **Delete** | Remove the video from the library |

Click **Refresh** to reload the library list.

---

## Image Management

### Uploading Images

1. Click **Choose File** under the **Upload Image** card.
2. Select an image file from your computer.
3. Click **Upload Image**.

**Recommended size:** 720×576 pixels (matches the default framebuffer resolution for a
clean, full-screen result).

**Accepted formats:** `.jpg` / `.jpeg`, `.png`, `.gif` (static), `.bmp`, `.webp`

### Image Library

Each uploaded image appears in the **Image Library**.
Available actions per image:

| Button | Action |
|--------|--------|
| **Show** | Display the image on HDMI output |
| **Hide** | Remove the image from the screen |
| **Delete** | Remove the image from the library |

Click **Refresh** to reload the library list.

---

## Diagnostics

The **System Diagnostics** card at the bottom of the tab provides raw diagnostic output to
help troubleshoot display issues.

| Button | Output |
|--------|--------|
| **Video Diag** | Raw JSON: mpv/omxplayer/vcgencmd availability, HDMI state, supported Pi model flag, video directory paths, recent log entries |
| **Image Diag** | Formatted report: Pi model, ffmpeg availability, HDMI state, image library path, script availability, free disk space |
| **Clear** | Clear the diagnostics output area |

> **Note:** Video Diag and Image Diag each produce different output formats. Video Diag
> returns raw JSON; Image Diag returns a human-readable formatted report.

---

## Use Cases

### Droid Eyes

Display animated eye visuals on a screen inside the dome:

1. Upload eye animation videos or expression images.
2. Use **Play** to run the eyes during a scene.
3. Switch images (Show/Hide) for different expressions.
4. Note: video plays once — re-click Play to loop manually, or use images for a held look.

### Event Signage

1. Upload an information or welcome image.
2. Click **Show** — it stays on screen until you click **Hide**.
3. Update content remotely from any device on the same network.

### Visual Effects

1. Upload an effects video (fire, sparks, patterns).
2. Trigger playback from the web interface.
3. Combine with [[Comlink-Tab]] for remote triggering from control software.

---

## Performance Notes

- **Pi Zero 2 W:** Video performance is limited; best for short clips, low-resolution videos,
  and static images. Use 720p or lower; reduce frame rate if playback stutters.
- **Pi 3 / Pi 4:** Good video performance; supports standard HD content.
- Playback uses ffmpeg writing directly to the framebuffer — no desktop environment required.
- Large files take longer to upload over Wi-Fi.

---

## Troubleshooting

### Display Tab Not Visible

The tab is hidden until the device confirms hardware support. If you do not see it:

- Confirm you are on a Pi Zero 2 W, Pi 3, or Pi 4. The original Pi Zero W is unsupported.
- Hard-refresh the page (Ctrl+Shift+R / Cmd+Shift+R) to force a status re-check.
- Check the Dashboard → Service Status for the **Display (HDMI)** service indicator.

### No Display Output

- Verify the HDMI cable is seated at both ends.
- Confirm the monitor or TV is set to the correct HDMI input.
- Check **Display Status** → HDMI Power — if it shows `off`, click Play on a video or Show
  on an image to power the display back on.

### Video Won't Play

- Re-encode to H.264 MP4 at 720p or below.
- Run **Image Diag** and look for `ffmpeg_available: false` — ffmpeg must be installed on
  the device for both video and image display to work. (Video Diag shows `mpv_installed`
  and `omxplayer_installed` fields; Image Diag is where `ffmpeg_available` appears.)
- Smaller resolution and shorter duration videos perform better on Pi Zero 2 W.

### Image Not Displaying

- Confirm the format is supported (`.jpg`, `.png`, `.gif`, `.bmp`, `.webp`).
- Run **Image Diag** and check `image_display_script_exists` and `image_dir_writable`.
- Try a video first to verify the HDMI output itself is working.

### HDMI Powers Off Unexpectedly

This is expected behavior: HDMI is powered off automatically when a video finishes or is
stopped. It also powers off when you click **Hide** on an image. To keep the display on, keep
an image shown or replay the video.

---

## Related Pages

- [[Config-Tab]] — Feature Management and device settings
- [[Dashboard-Tab]] — Service status including the Display (HDMI) indicator
- [[Comlink-Tab]] — Remote-trigger display playback from control software
- [[Troubleshooting]] — General troubleshooting guidance
