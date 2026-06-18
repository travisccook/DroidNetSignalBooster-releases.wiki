# Cantina Studio: Timeline and Editing

Once an animation is generated, Cantina Studio gives you a zoomable timeline for fine
editing — tweaking individual beats, dragging section boundaries, locking channels,
and hand-editing the position of every panel. This page covers those editing tools and
the live playback.

For how animations get generated in the first place, see
[[Cantina-Studio-Generating-Animations]].

## The Waveform & Beats area

The **Waveform & Beats** section stacks three aligned tracks so you can see the music
and the animation together:

<!-- screenshot:studio-overview-timeline - The Waveform & Beats area showing the beat track, waveform, and animation sparklines -->
![The waveform, beat track, and animation sparklines aligned on one timeline](images/studio-overview-timeline.png)

- **Beats** (top) — every detected beat. Orange marks are downbeats (beat 1 of a bar);
  blue marks are regular beats, sized by their energy.
- **Waveform** (middle) — the audio itself, with beat markers and a playhead.
- **Animation** (bottom) — a per-channel sparkline for each enabled panel showing how
  that channel moves over time, plus a compact live **Preview** meter strip on the
  right.

A playhead runs across all three tracks during playback so you can see exactly which
move lands on which beat.

## Zooming and navigating

When audio is loaded, a row of zoom controls appears:

- **−** / **+** — zoom out and in.
- **Fit** — fit the whole song in view.
- The **minimap** below the buttons shows the whole song; click or drag it to jump to a
  spot. Colored bands on the minimap mark sections (in Multi-Section mode).
- **Follow** — toggle whether the view auto-scrolls to keep the playhead in view during
  playback.

The zoom info readout (for example `0:00 - 0:30`) shows the time window currently in
view.

## Editing beats

Click a beat in the **Beats** track to select it, then adjust it with the keyboard:

| Action | Key |
| --- | --- |
| Nudge the beat earlier / later | `←` / `→` |
| Large nudge | `Shift` + `←` / `→` |
| Raise / lower the beat's energy | `↑` / `↓` |
| Toggle downbeat on/off | `D` |
| Delete the beat | `Delete` |
| Deselect | `Esc` |

You can also add a beat by tapping along with **Tap Beat** (or the `T` key), align all
beats to the detected BPM with `G`, and clear all beats with **Clear Beats**. Every edit
can be undone.

## Editing sections (Multi-Section mode)

In Multi-Section mode you can drag a section boundary directly on the timeline to change
where one section ends and the next begins. The colored bands on the minimap and the
current-section badge in the zoom row keep you oriented. After editing sections, use the
**Regenerate** button to rebuild only the animation for the edited sections.

## Editing a frame

Each beat has a frame — the set of servo positions at that moment. To edit one, select a
beat and press `E` (or click the beat after an animation is generated) to open the
**Edit Frame** dialog.

In the frame editor you can:

- **Drag a slider** per channel to set that panel's position. A live preview updates as
  you drag.
- Apply a quick **preset** to all channels: **All Open**, **All Closed**, **Alternate**,
  or **Center (50%)**.
- **Reset to Auto-Generated** to throw away your edits to that frame and restore the
  values Cantina Studio originally generated.
- **Save** your changes, or **Cancel** to discard them.

Frames you have hand-edited are marked so a later regeneration can warn you before
overwriting them (you can choose to keep or discard your edits).

## Channel locks

A channel lock pins one panel to a fixed position from a chosen frame onward, so the
auto-generated motion does not move it. This is useful when you want one panel to hold
steady (for example, held open) while the rest keep dancing.

In the frame editor, each channel row has a lock button:

- **Lock** (open padlock → closed) — holds the channel's current value through all
  future frames from this point on.
- **Unlock** (closed padlock → open) — releases the channel so the animation resumes
  from this frame. The original generated motion is restored for the now-unlocked range.

While a channel is locked, its slider is disabled and its row is highlighted as locked.
You can lock or unlock at different frames to create a hold that starts and stops where
you want it. To clear a lock entirely and let the pattern drive a panel again, unlock it
at the frame where the lock began; you can also use **Reset to Auto-Generated** on a
frame to restore the generated positions.

> **Note:** When you regenerate, you can choose to respect locks so your locked panels
> are preserved. See [[Cantina-Studio-Generating-Animations]].

## Live Preview and playback

The playback controls under the waveform let you hear the song and watch the animation:

- **Play / Pause** (or `Space`), skip to start, and skip back / forward 10 seconds.
- A time readout (`0:00 / 0:00`) and a clickable progress bar for scrubbing.

Two buttons connect playback to a real device:

- **🔊 Live Preview** — plays the animation on the connected servos in time with the music
  so you can preview it on the real hardware. This requires a device connection and is
  disabled until one is selected.
- **↻ Refresh Config** — pulls the latest servo configuration (min/max travel and panel
  groups) from the device. If the device's servo settings changed since you generated
  the animation, Cantina Studio warns you so you can refresh and regenerate against the
  current configuration.

## Undo and redo

Most edits — beat changes, frame edits, channel locks, and more — can be reversed:

- **Undo** — the `↶` button or `Ctrl`+`Z`.
- **Redo** — the `↷` button or `Ctrl`+`Shift`+`Z`.

## Related Pages

- [[Cantina-Studio]] - Overview and getting started
- [[Cantina-Studio-Generating-Animations]] - Audio, beat detection, and patterns
- [[Cantina-Studio-Sessions-and-Library]] - Sessions, panel groups, saving, and syncing
- [[Maestro-Tab]] - The simple frame-and-delay sequence recorder
