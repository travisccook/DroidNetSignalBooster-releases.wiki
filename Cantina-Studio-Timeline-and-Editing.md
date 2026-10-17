# Cantina Studio: Timeline and Editing

Once an animation is generated, Cantina Studio gives you a zoomable timeline for fine editing: fixing beats, splitting sections, hand-editing frames, holding panels still and attaching WCB commands to beats. This page covers those tools and playback.

For how animations get generated in the first place, see [[Cantina-Studio-Generating-Animations]].

## The timeline

The tracks stack under one playhead, so you can see which move lands on which beat.

<!-- screenshot:studio-overview-timeline - The timeline: Beats track, waveform with the playhead, Animation track with one row per panel group and the Preview meters, the Serial lane, and the tools row underneath -->

![The beat track, waveform, animation rows and Serial lane aligned on one timeline](images/studio-overview-timeline.png)

- **Beats** (top): every detected beat. Orange marks are downbeats (beat 1 of a bar). Blue marks are regular beats, sized by their energy.
- **Waveform**: the song, with the playhead. Click it to move the playhead. Each section's label sits on it.
- **Animation**: a row for each panel group showing how its panels move over time, with a compact **Preview** meter strip on the right.
- **Serial**: the WCB commands attached to beats (see below).

The **Full Animation Overview** at the bottom of the page shows every enabled panel across the whole song, with the playhead and the section markers. It appears once an animation exists.

### Zoom and follow

When a song is loaded, a row of zoom controls appears above the timeline:

- **−**, **+** and **Fit** zoom out, zoom in and fit the whole song in view. The readout next to them (for example `0:00 - 0:30`) is the time window in view, and a badge names the section in the middle of the view.
- The **minimap** shows the whole song with the sections as coloured bands. Click or drag it to jump.
- **Follow** keeps the view scrolled to the playhead during playback.

## Playback

The play row holds the transport:

- Skip to the start, skip back 10 seconds, **Play/Pause** (`Space`), **Stop**, skip forward 10 seconds, the time, and a progress bar you can click to scrub.
- **Stop** halts playback, rewinds to the start and de-energizes the servos.
- **Live Preview** moves the real servos as the song plays, so you can check the animation on the hardware. It needs a Maestro selected in the device selector. Turn it on before Play, or while the song is playing.
- **Undo** and **Redo** (`Ctrl`+`Z` and `Ctrl`+`Shift`+`Z`) reverse beat, section, frame and lock edits.

Pressing `Esc` while the song plays stops it. Leaving Cantina Studio also stops a running Live Preview.

If you change a servo's travel or Studio Group on the Maestro tab, an animation you already generated keeps the old values. Cantina Studio pulls the current settings every time it generates, and **⚙ Setup → Refresh config from device** pulls them without generating. When you reopen a session whose servo settings have changed, a message names the channels that differ and tells you to regenerate.

## Editing beats

Click a beat in the **Beats** track to select it. Then:

| Action                           | Key                                   |
| -------------------------------- | ------------------------------------- |
| Nudge the beat earlier or later  | `←` / `→`                             |
| Larger nudge                     | `Shift` + `←` / `→`                   |
| Raise or lower the beat's energy | `↑` / `↓`                             |
| Toggle downbeat                  | `D`                                   |
| Delete the beat                  | `Delete`                              |
| Edit the beat's frame            | `E`, or click the selected beat again |
| Deselect                         | `Esc`                                 |

Under **Beats** in the tools row:

- **Detect** runs beat detection again. It warns you first if you have edited beats by hand.
- **Tap beat** (`T`) adds a beat at the playhead.
- **Clear** removes all beats.

**Align beats to BPM** (`G`) opens a dialog that snaps every beat to an even grid. It shows the current average BPM, takes a **Target BPM** from 30 to 300 and has shortcut buttons for 60, 90, 120, 128 and 140.

After beat edits, press **Regenerate** in the tools row to rebuild the animation.

## Editing sections

Section tools are under **Sections** in the tools row: **Add section at playhead**, **Detect** and **One pattern for whole song**. Drag a section's boundary on the waveform to move it, and click a section's label to change its pattern, mood, speed and range, re-roll or lock it, or delete it. All of these are covered in [[Cantina-Studio-Generating-Animations]].

## Editing a frame

Each beat has a frame: the position of every enabled panel at that moment. Select a beat and press `E`, or click the selected beat again, to open **Edit Frame**.

<!-- screenshot:studio-frame-editor - The Edit Frame dialog showing the time, duration and beat, the four presets, a slider and lock button for each channel grouped by panel group, and Reset to Auto-Generated -->

![The Edit Frame dialog with the frame's time, four presets, a slider and lock per channel by panel group, and Reset to Auto-Generated](images/studio-frame-editor.png)

In the dialog you can:

- Drag a slider for each channel (CH0, CH1, …) to set that panel's position. The value is in microseconds, and the little bars at the bottom preview the frame as you drag.
- Apply a preset to every channel: **All Open**, **All Closed**, **Alternate** or **Center (50%)**.
- Click **Reset to Auto-Generated** to restore the generated positions. It appears once a frame has been edited.
- Click **Save**, or **Cancel** to discard.

Edited frames are remembered. When you regenerate, Cantina Studio stops with **Edited Frames Detected** and lets you **Preserve Edits**, **Discard Edits** or **Cancel**.

### Channel locks

Each channel row has a lock button. **Lock** holds that channel at its current value from this frame to the end of the animation, so the pattern no longer moves it. **Unlock** at a later frame releases it, and the generated motion resumes from there. Unlocking at the frame where the lock began removes it entirely. While a channel is locked, its slider is disabled.

Lock a channel at one frame and unlock it at another to hold a panel open for just part of the song.

## Serial commands on beats

The **Serial** lane under the Animation track attaches WCB commands to beats, so a song can trigger anything a WCB command controls. It is separate from the servo animation.

<!-- screenshot:studio-serial-lane - The Serial lane with command chips on three beats, the Send to WCB live control with its WCB picker, and the Timer readout with Copy WCB Timer String -->

![The Serial lane with three command chips, Send to WCB live with its WCB picker, and the timer string with Copy WCB Timer String](images/studio-serial-lane.png)

**Add a command:**

1. Click a beat in the Serial lane, or press **+ Command at playhead** to use the beat nearest the playhead. (It needs a loaded song with beats.)
2. In **Add command**, build the command with the command builder. To type it yourself instead, fill in **Raw command** (for example `<CA0010>` or `;A5`). If that field has text, it is saved instead of the builder's command.
3. Click **Save**.

Each command shows as a chip on its beat, with a dashed line down to the beat. Click a chip to edit it, or its **×** to delete it. Several commands on one beat stack. A chip marked **!** holds a `;M` Maestro command that could stop the animation while it plays, if it reaches the Maestro that is playing it. Hover over the chip to read the warning.

**Use the commands:**

- **Send to WCB live** sends each command to a WCB as the playhead passes its beat. Pick the WCB in the box beside it. If there is only one, it is picked for you, and **No WCB detected** shows when there are none. Timing is best-effort, so for an exact run at a show use the timer string instead.
- The **Timer** readout shows every command as one WCB timer string: each group of commands is preceded by `;t` and the milliseconds since the previous group, and the parts are joined with `^`.
- **Copy WCB Timer String** copies it. You can paste it into a stored command on a WCB, and the WCB then plays the commands at the right times without the Booster. Cantina Studio warns you if a gap is longer than the WCB's 30-minute timer limit, or the string is longer than a WCB stored command can hold.

See [[WCB-Tab]] for stored commands and [[Automating-with-WCB-Commands]] for the commands themselves.

## Related pages

- [[Cantina-Studio]]: overview and getting started
- [[Cantina-Studio-Generating-Animations]]: loading a song, beat detection, sections, patterns and Re-roll
- [[Cantina-Studio-Sessions-and-Library]]: Setup, sessions, saving and syncing
- [[Maestro-Tab]]: the simple frame-and-delay sequence recorder
