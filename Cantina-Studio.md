# Cantina Studio

Cantina Studio is an offline, music-synced servo animation studio. Load a song, let
it detect the beat, and Cantina Studio automatically builds a panel animation that
moves your servos in time with the music. You can then fine-tune the animation, save it
on the device, and sync it to your Maestro for standalone playback.

Everything runs locally on your Signal Booster (or fully in your browser) — no internet
and no cloud service are required.

<!-- screenshot:studio-overview - Cantina Studio editor with audio loaded, beats detected, and an animation generated -->
![Cantina Studio with an audio file loaded, beats detected, and an animation generated](images/studio-overview.png)

## What you need

- A Signal Booster (see [[What-You-Need]]).
- A Pololu Maestro with your servos on it: Micro Maestro 6, or Mini Maestro 12, 18 or 24. Plug it into the Booster with USB, in USB Dual Port mode. See [[Maestro-Tab]].
- A phone or computer with a browser on the Booster's network. Cantina Studio opens there, and the song plays in the browser.

![What you need for Cantina Studio: Booster, Maestro and a phone or computer](images/diagram-need-cantina.png)

- **Signal Booster:** see [[What-You-Need]].
- **Pololu Maestro:** see [[Maestro-Tab]].
- **Phone or computer:** opens Cantina Studio; this page.

**Already have WCBs?** Cantina Studio doesn't use them. It talks to the Maestro over USB.

## Cantina Studio vs. the Maestro tab

The Signal Booster has two places to build servo animations, and they are meant for
different jobs:

| | Maestro tab | Cantina Studio |
| --- | --- | --- |
| Best for | Simple, hand-built sequences | Full beat-aligned animations set to music |
| How you build | Pose the servos and capture frames, set a delay between each | Upload audio; patterns are generated to the beat |
| Timing | You set the delay (in milliseconds) per frame | Frames land on detected beats |
| Audio | None | Drives the whole animation |

Use the **Maestro tab** when you just want a few frames with delays between them. Use
**Cantina Studio** when you want an animation that dances to a track. See
[[Maestro-Tab]] for the simple frame recorder.

> **Note:** Cantina Studio works fully standalone. You can build and export an entire
> animation without ever connecting a device — connect one only when you want Live
> Preview or want to sync a sequence to the Maestro.

## Opening Cantina Studio

1. Open the **Maestro** tab in the web interface.
2. In the **Maestro Device** card, click the **Studio** button.

This opens Cantina Studio at `http://[device].local/studio`. A **← Back to Signal
Booster** link in the header returns you to the main interface.

## Selecting a device

The header has a device selector next to the title. Pick the Signal Booster / Maestro
you want to work with. The status dot turns green when a device is connected.

You do not have to choose a device to design an animation — Cantina Studio loads your
panel layout and works offline. A device connection is only needed for:

- **Live Preview** — watch the animation play on your connected servos as the song plays.
- **Save to Library** and **Refresh Config** — read and write sequences and servo
  settings on the device.

## The workflow at a glance

1. **Configure Panels** (one-time) — choose which panels to animate and which
   group each belongs to. See [[Cantina-Studio-Sessions-and-Library]].
2. **Load Audio** — drop in an MP3, WAV, or OGG file.
3. **Auto-Generate** — beats are detected and an animation is generated automatically
   the moment audio loads. See [[Cantina-Studio-Generating-Animations]].
4. **Edit** — tune beats, drag sections, lock channels, and hand-edit frames on the
   zoomable timeline. See [[Cantina-Studio-Timeline-and-Editing]].
5. **Save / Sync / Export** — save the project as a session on the device, save the
   animation to the Maestro's Sequence Library, or export a file. See
   [[Cantina-Studio-Sessions-and-Library]].

## The 18 animation patterns

Cantina Studio ships with 18 movement patterns. Each one is a beat-aligned recipe — one
position change per beat — so the moves stay physically achievable on real servos. Pick
one from the **Animation Pattern** dropdown; a small preview animation is shown next to
each name.

<!-- screenshot:studio-pattern-catalog - Animation Pattern dropdown showing the icon, name, and description for all 18 patterns -->
![The Animation Pattern picker showing all 18 patterns with previews](images/studio-pattern-catalog.png)

A sample of the available patterns:

| Pattern | What it does |
| --- | --- |
| Buildup | One panel opens, then two, then three... until all are open, then close |
| Burst | All panels pop open at once, hold, then all close at once |
| Chase | Panels chase in sequence (1–4 at a time) |
| Breathe | Smooth sine wave — all panels rise and fall together |
| Wave | Continuous oscillation — all panels smoothly up and down in sync |
| Scatter | Chaotic — each panel runs on its own rhythm |

See [[Cantina-Studio-Generating-Animations]] for the full 18-pattern catalog with descriptions.

> **Note:** Channels are numbered starting at **CH0** (CH0, CH1, ... CH7), matching the
> Maestro's physical channel numbers. Cantina Studio never renumbers them.

## Mood, energy, and variety

Beyond the base pattern, three controls shape the feel of the animation:

- **Mood Modifier** — *None*, *Excited* (faster, wider openings), *Calm* (slower,
  subtler), *Dramatic* (snaps to full open/close), or *Playful* (irregular timing).
- **Apply energy modulation from beat intensity** — when checked (the default), louder
  beats produce larger movements and quieter beats produce smaller ones.
- **Regenerate** — re-roll the patterns, moods, and parameters with an adjustable
  **Variety Level** (Minimal, Balanced, High, Chaotic).

These are covered in detail in [[Cantina-Studio-Generating-Animations]].

## Light and dark theme

Use the sun/moon button in the header to toggle between light and dark mode. Cantina
Studio follows your system preference the first time you open it and remembers your
choice afterward.

## Getting help

- **Help** opens a short *Welcome to Cantina Studio* guide with the four basic steps.
- **Shortcuts** (or pressing `?`) opens the keyboard shortcut reference.

## Related Pages

- [[Cantina-Studio-Generating-Animations]] - Audio upload, beat detection, and patterns
- [[Cantina-Studio-Timeline-and-Editing]] - The timeline, frame editor, and live preview
- [[Cantina-Studio-Sessions-and-Library]] - Sessions, panel groups, saving, and syncing
- [[Maestro-Tab]] - The simple frame-and-delay sequence recorder
