# Cantina Studio: Generating Animations

This page covers how Cantina Studio turns a song into a servo animation: loading audio,
detecting beats, choosing the engine, and shaping the result with patterns, moods,
energy, and variety.

For an overview of Cantina Studio and how to open it, see [[Cantina-Studio]].

## Loading audio

In the **Audio File** section, click **Choose audio file** (or drop a file onto the
waveform area). Cantina Studio accepts **MP3, WAV, and OGG** files.

As soon as the audio finishes loading, Cantina Studio runs the full pipeline
automatically:

1. Detects the beats.
2. Picks a starting pattern (or sections, for longer songs).
3. Generates a complete animation.

You do not need to press anything to get a first result — this is the "auto-magic" load
behavior. Once it finishes, the **Regenerate** and **Start Over** buttons appear so you
can re-roll or reset.

The info bar above the waveform reports what was detected:

- **Duration** of the clip
- **Beats** — the number of detected beats
- **BPM** — the detected tempo
- **Time Sig** — the detected time signature
- **Confidence** — how sure the detector is
- **Beats** (detection source) and **Energy** (energy analysis method)

## Beat detection engine

Cantina Studio can detect beats two different ways, selected from the **Engine**
dropdown in the Audio info bar. Your choice is saved and reused the next time you open
Cantina Studio.

<!-- screenshot:studio-overview - The Audio info bar showing the Engine selector with On-Device, Signal Booster, and Auto -->
![The audio info bar with the beat-detection engine selector](images/studio-overview.png)

| Engine | Where it runs | Notes |
| --- | --- | --- |
| **On-Device** | In your browser | Full-quality analysis, no server needed. Best when the Signal Booster is busy or you are working offline. |
| **Signal Booster** | On the Pi | Uses the Signal Booster's audio analysis. |
| **Auto** (default) | Browser first, then Pi | Tries On-Device first; if that fails it falls back to the Signal Booster, and finally to a basic in-browser detection. |

> **Note:** The detection gracefully degrades — if your chosen engine cannot run, Cantina
> Studio falls back to another method rather than failing. On a memory-constrained device
> (such as a phone connected to the droid AP), *Auto* will prefer the Signal Booster to
> avoid overloading the browser tab.

### Tap tempo and manual BPM

If the automatic tempo is wrong, you can set it by hand:

- **Tap** — tap the button in time with the music (a few taps) to set the BPM.
- **Set** — type an exact BPM.

You can also re-run detection at any time with the **Detect Beats** button, add a beat
manually with **Tap Beat** (or the `T` key), or remove all detected beats with **Clear
Beats**.

## Single Pattern vs. Multi-Section

The **Animation Mode** toggle controls how the animation is structured:

- **Single Pattern** — one pattern plays for the whole song.
- **Multi-Section** — the song is split into sections (for example Intro / Verse /
  Chorus), each with its own pattern.

When audio loads, Cantina Studio chooses automatically:

- Songs **under 60 seconds** use **Single Pattern** with an intelligently chosen
  pattern.
- Songs **60 seconds or longer** switch to **Multi-Section** and auto-detect sections.

You can switch modes at any time. In Multi-Section mode, use **Add Section**, **Detect
Sections**, and **Clear** to manage the section list, then **Generate Animation from
Sections**. Each section has its own pattern and mood.

## Choosing a pattern

Open the **Animation Pattern** dropdown to pick from the 18 built-in patterns. Each
option shows a tiny preview animation so you can see roughly how it moves before
committing.

<!-- screenshot:studio-pattern-catalog - The Animation Pattern dropdown gallery with all 18 patterns -->
![The pattern picker showing preview animations for each pattern](images/studio-pattern-catalog.png)

| Pattern | What it does |
| --- | --- |
| Buildup | One panel opens, then two, then three... until all are open, then close |
| Cascade | Like Buildup, but closes one panel at a time too |
| Burst | All panels pop open at once, hold, then all close at once |
| Alternating | Half open, half closed — then they swap |
| Chase | Panels chase in sequence (1–4 at a time) |
| Flutter | Rapid small jitters (about 30% open) across all panels |
| Heartbeat | Pulse-pulse-rest, pulse-pulse-rest (a "lub-dub" rhythm) |
| Random Walk | Random positions each beat, all panels |
| Breathe | Smooth sine wave — all panels rise and fall together |
| Staggered Breathe | The same breathe, with staggered timing per panel |
| Wave | Continuous oscillation — all panels smoothly up and down in sync |
| Staggered Wave | A rolling wave — smooth oscillation with a per-panel offset |
| Crest Wave | A smooth peak that travels across the panels |
| Bounce | Elastic snap — open, overshoot, rebound, settle |
| Swell | A slow build over several beats, then a snap closed |
| Scatter | Chaotic — each panel runs on its own rhythm |
| Twitch | Nervous jitters — quick, small movements |
| Focus | A random spotlight — one panel pops, then another at random |

Some patterns expose extra options below the dropdown (for example **Direction** for
Buildup, **Panels Open** for Chase, or **Wave Size** for Staggered Wave).

## Mood modifier

The **Mood Modifier** dropdown layers a feeling on top of the chosen pattern:

| Mood | Effect |
| --- | --- |
| None | The pattern plays as designed |
| Excited | Faster movement and wider panel openings |
| Calm | Slower, more subtle panel motion |
| Dramatic | Panels snap to full open/close |
| Playful | Irregular panel timing |

## Energy modulation

The **Apply energy modulation from beat intensity** checkbox (on by default) ties
movement size to how loud each beat is — louder beats open the panels further, quieter
beats less. Uncheck it for uniform movement regardless of the music's dynamics.

## Regenerate (re-rolling for variety)

After an animation is generated, click **🎲 Regenerate** to open the **Regenerate
Options** dialog and produce a fresh take.

- **Variety Level** — a slider from **Minimal** through **Balanced**, **High**, to
  **Chaotic**. Higher levels produce more dramatic differences between runs.
- Checkboxes let you choose what gets re-rolled: **patterns**, **moods**, and
  **parameters**.
- There is also an option to respect channel locks, so any panels you have locked are
  left untouched when you regenerate.

Use **Start Over** to clear the generated animation and begin again from the loaded
audio.

## Generating the animation

When you have your pattern, mood, and options set, click **Generate Animation** (or
**Generate Animation from Sections** in Multi-Section mode). The **Frames** and
**Duration** badges update to reflect the generated animation, and the waveform,
beats, and per-channel sparklines fill in.

Next, fine-tune the result on the timeline — see [[Cantina-Studio-Timeline-and-Editing]].

## Related Pages

- [[Cantina-Studio]] - Overview and getting started
- [[Cantina-Studio-Timeline-and-Editing]] - Editing beats, sections, frames, and channels
- [[Cantina-Studio-Sessions-and-Library]] - Saving, syncing, and exporting your work
- [[Maestro-Tab]] - The simple frame-and-delay sequence recorder
