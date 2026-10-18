# Cantina Studio: Generating Animations

This page covers how Cantina Studio turns a song into a servo animation: loading the song, detecting beats, and shaping the result with sections, patterns, moods and Re-roll.

For an overview of Cantina Studio and how to open it, see [[Cantina-Studio]].

## Loading a song

Click **Load song ▾** in the song strip. It offers two sources:

- **From this computer…** opens your file picker. You can also drop a file on the timeline. Cantina Studio takes **MP3, WAV and OGG** files.
- **From HCR or CHiRP…** opens **Load from HCR / CHiRP**, described below.

If a song is already loaded, Cantina Studio asks **Replace Audio?** first. **Cancel** keeps the song, **Save as New Session** starts a new session for the new song, and **Replace Audio** clears the beats, sections and animation of the current one. If the new file can't be decoded, your current work is left as it was.

As soon as the song loads, Cantina Studio builds the animation without you pressing anything:

1. It detects the beats.
2. It chooses the sections and a pattern for each. A song **under 60 seconds** gets one section for the whole song, with a pattern chosen from the song's energy. A song of **60 seconds or longer** is split into sections automatically.
3. It generates the animation.

If no panel is enabled yet, it opens **⚙ Setup** instead so you can enable some (see [[Cantina-Studio-Sessions-and-Library]]).

The song strip then shows the song's length, **BPM**, time signature, **beats** and **frames**. The **ⓘ** button next to them lists **Confidence**, **Beats found by**, **Energy measured by** and **Animation length**. **Energy measured by** reads **librosa** or **client** (basic in-browser detection). It reads **uniform** when every beat measured the same energy, for example a silent, constant or very short song. Cantina Studio then warns "Every beat has the same energy (a silent or very short song), so energy won't vary the animation."

### Load from HCR / CHiRP

This lets you use a sound that is already on your droid as the song. It lists every Booster in the droid and, for each, the HCR's card files (with their earlier versions), any sounds staged for the HCR, and the CHiRP's card. Pick a source on the left and a file on the right.

- Use the filter box and the **Sort** menu to find a file, and the play button on a row to hear it first.
- A card that is closed shows a **closed** note and an **Open card** button. Opening a card has side effects (for example the HCR goes silent while its card is open), so Cantina Studio asks you to confirm first. It only closes cards it opened itself, and it offers **Close card** for those.
- **Look for other Boosters** searches your network for Boosters that are not listed yet.
- **Load into Cantina** loads the chosen file exactly as if you had picked it from your computer.

See [[HCR-Tab]] and [[CHiRP-Tab]] for the cards themselves.

### Cropping the song

Once the session is saved, **✂ Crop** appears in the song strip, beside **Load song**. It opens the crop editor, where you can trim the start and end, fade, change the volume or split the song. See [[Media-Editor]]. The editor can also send the cropped sound to the HCR or CHiRP.

A crop leaves the beats and sections as they were for the old song. Cantina Studio shows **The song was cropped. Beats and sections are from the old song.** with a **Re-analyze** button. Nothing is shifted for you, and **Save to Library** warns you before it saves out-of-date beats.

## Beat detection

Detection runs automatically when a song loads. To run it again, press **Detect** under **Beats** in the tools row. If you have edited the beats by hand, Cantina Studio warns you first, because re-detecting replaces your edits.

Choose how beats are detected in **⚙ Setup → Beat detection**. Your choice is remembered in the browser.

| Engine             | Where it runs                   | Notes                                                                                                 |
| ------------------ | ------------------------------- | ----------------------------------------------------------------------------------------------------- |
| **On-Device**      | In your browser                 | No Booster processing needed. If it fails, Cantina Studio falls back to a basic in-browser detection. |
| **Signal Booster** | On the Booster                  | Uses the Booster's audio analysis. If it fails, Cantina Studio falls back to the basic detection.     |
| **Auto** (default) | Browser first, then the Booster | Tries On-Device, then the Signal Booster, then the basic detection.                                   |

On a device that looks short of memory, such as a phone, a long song is risky to analyse in the browser. **Auto** then uses the Booster instead when it can, and **On-Device** warns you and tries anyway.

### When the tempo is wrong

- **Tap** in the song strip: tap in time with the music three or more times. The tempo applies when you stop tapping.
- **Set** in the song strip: type an exact BPM from 30 to 300.
- Either one re-times the beats you already have to the new tempo.
- **Align beats to BPM** (the `G` key) snaps every beat to an even grid. See [[Cantina-Studio-Timeline-and-Editing]].

## Sections

A song is always made of sections that cover it from the first beat to the last. A short song starts with one. In the tools row, under **Sections**:

- **Add section at playhead** splits the section under the playhead in two. Move the playhead past a section's first beat first.
- **Detect** finds verse and chorus sections in the music and rebuilds the animation. It needs at least 8 beats.
- **One pattern for whole song** replaces every section with a single section for the whole song.

You can also drag a section's boundary on the waveform. The three buttons above rebuild the animation straight away. Edits made in the section editor, boundary drags and beat edits instead make **Regenerate** appear in the tools row: press it to rebuild the animation for the sections you edited.

### The section editor

Click a section's label on the waveform to open its editor.

| Field                               | What it does                                                                                                                                                                                                                                                                                                                                         |
| ----------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Name, Beats                         | The section's name and the first and last beat it covers. The beat range of a single whole-song section is fixed.                                                                                                                                                                                                                                    |
| **🎲 Re-roll section**              | Picks a new pattern, mood and settings for each group in this section that isn't locked. The groups can end up different, and the editor then shows **Mixed**.                                                                                                                                                                                       |
| **🔓 Lock section** / **🔒 Locked** | Keeps the section's pattern, mood and settings when you re-roll.                                                                                                                                                                                                                                                                                     |
| **Delete section**                  | Removes the section by giving its beats to the section before it, or after it for the first section. A song needs at least one section, so the last one can't be deleted.                                                                                                                                                                            |
| **Pattern**, **Mood**               | Choose from the lists below. They show what the section's groups play, or **Mixed** when the groups differ (with Mixed, no list item is selected). Choosing one applies it to every group that isn't locked, replacing any pattern or mood you gave a single group. Choosing a pattern also resets those groups' settings to the pattern's defaults. |
| **Speed**                           | Five steps from slowest to fastest, labelled against the pattern's own default (Default, Faster, Slower, Much slower, Very slow, Slowest). When the groups play the same Speed it shows that. When they differ it reads **Mixed**, the slider rests on the section's own Speed, and the steps are labelled against the pattern the groups play (the section's own pattern when the groups play different patterns). A change applies to every group that isn't locked.                                                                                                       |
| **Range**                           | How far the panels open, 20% to 100%. When the groups play the same Range it shows that. When they differ it reads **Mixed** and the slider rests on the section's own Range. A change applies to every group that isn't locked.                                                                                                                                                                                                            |

A group that is locked keeps its own pattern, mood, Speed and Range when you change the section. A section whose groups differ appears on the waveform and minimap as a grey striped block with a not-equal icon.

<!-- screenshot:studio-section-editor - The section editor opened from a section label on the waveform, showing Name, Beats, Re-roll section, Lock section, Delete section, Pattern, Mood, Speed and Range -->

![The section editor with Name, Beats, Re-roll section, Lock section, Delete section, Pattern, Mood, Speed and Range](images/studio-section-editor.png)

### Per-group settings

The Animation track has one row per panel group your droid's panels use (a group with no enabled panel is not listed, in the track or in the group editor), with the group's name at the start of each section. Click a group's label to give that group its own pattern in that section. The label also has a dice button, which re-rolls just that group, and a lock button, which keeps it. A later change to the section's Pattern, Mood, Speed or Range in the section editor replaces the group's own choice unless the group is locked.

The group editor has **Pattern**, **Mood**, **Speed** and **Range**, plus:

- **Follow beat energy.** On by default: the group's panels open further on strong beats. Turn it off to hold the group at a fixed **Energy** from 0% to 100%, starting from the section's average.
- The pattern's own options, where it has any (see the table below).
- **Coordination**, when another group in the section runs the same pattern: **Unified** (all groups animate together as one), **Sequential** (groups animate one after another), **Parallel** (each group runs its own cycle) or **Counter** (alternating groups have opposite phase).

**Apply & Regenerate** rebuilds the section with your group settings.

<!-- screenshot:studio-group-editor - The group editor for the Pie Panels group, showing Pattern, Mood, Speed, Range, Follow beat energy and Coordination -->

![The group editor for the Pie Panels group with Pattern, Mood, Speed, Range, Follow beat energy and Coordination](images/studio-group-editor.png)

## Patterns

The **Pattern** list in the section and group editors has 19 choices: **None**, which keeps the panels closed, and 18 movement patterns. Each choice shows a small preview of its motion. Every pattern makes one position change per beat, so the moves stay possible on real servos. Automatic selection never picks None.

<!-- screenshot:studio-pattern-catalog - The Pattern list open on a section, showing a preview, name and description for None and the first patterns (the list scrolls to the rest) -->

![The Pattern list with the preview, name and description of its first patterns](images/studio-pattern-catalog.png)

| Pattern           | What it does                                                               |
| ----------------- | -------------------------------------------------------------------------- |
| None              | Panels stay closed                                                         |
| Buildup           | One panel opens, then two, then three, until all are open, then they close |
| Cascade           | Like Buildup, but closes one at a time too                                 |
| Burst             | All pop open at once, hold, then close (see Close Pattern below)           |
| Alternating       | Half open, half closed, then they swap                                     |
| Chase             | Panels chase around, 1 to 4 at a time                                      |
| Flutter           | Rapid small jitters (about 30% open) on all panels                         |
| Heartbeat         | Pulse, pulse, rest (a "lub-dub" rhythm)                                    |
| Random Walk       | Random positions each beat, all panels                                     |
| Breathe           | A smooth sine wave: all panels rise and fall together                      |
| Staggered Breathe | The same sine wave with staggered timing per panel                         |
| Wave              | Continuous smooth oscillation, all panels up and down in sync              |
| Staggered Wave    | A rolling wave: smooth oscillation with a per-panel offset                 |
| Crest Wave        | A smooth peak that chases around the dome                                  |
| Bounce            | Elastic snap: open, overshoot, rebound, settle                             |
| Swell             | A slow build over several beats, then a snap closed                        |
| Scatter           | Chaotic: each panel on its own rhythm                                      |
| Twitch            | Nervous jitters: quick, small movements                                    |
| Focus             | A random spotlight: one panel pops, then another random one                |

Some patterns add options to the group editor:

| Pattern        | Options                                                                                |
| -------------- | -------------------------------------------------------------------------------------- |
| Buildup        | **Direction**: Clockwise, Counter-clockwise, Inward or Outward                         |
| Cascade        | **Direction**: Down, Up, Left or Right                                                 |
| Burst          | **Hold Time** (100 to 5000 ms) and **Close Pattern** (Simultaneous, Reverse or Random) |
| Chase          | **Panels Open** (1 to 4) and **Reverse**                                               |
| Heartbeat      | **Double Beat**                                                                        |
| Staggered Wave | **Wave Size** (1 to 3)                                                                 |
| Crest Wave     | **Crests** (1 to 4)                                                                    |

## Moods

A mood changes how far the panels open on top of the pattern.

| Mood     | Effect                               |
| -------- | ------------------------------------ |
| None     | The pattern plays as designed        |
| Excited  | Panels open wider                    |
| Calm     | Panels open less, for subtler motion |
| Dramatic | Panels open the widest               |

## Re-roll

**🎲 Re-roll…** in the song strip opens **Re-roll options** and generates a fresh take on the whole song.

<!-- screenshot:studio-reroll-dialog - The Re-roll options dialog with the Variety Level slider, the Patterns, Moods and Parameters checkboxes, and Skip locked sections -->

![The Re-roll options dialog with the Variety Level slider, the Patterns, Moods and Parameters boxes and Skip locked sections](images/studio-reroll-dialog.png)

- **Variety Level:** a slider from **Minimal** (predictable, energy-driven) through **Balanced** (natural variation) and **High** (lots of variety) to **Chaotic** (maximum randomness).
- **Regenerate:** tick **Patterns**, **Moods** and **Parameters** to choose what is re-rolled.
- **Skip locked sections:** on by default. Sections you locked are left as they are, and the dialog says how many are locked.

Click **🎲 Re-roll** to go. Cantina Studio remembers your choices in the browser.

If you have hand-edited any frames, Cantina Studio stops with **Edited Frames Detected** before it rebuilds the animation. **Preserve Edits** puts them back on the same beats, **Discard Edits** throws them away, and **Cancel** stops.

## Start over

The **⋯** menu next to Re-roll has **Start over**. It clears the song, beats, sections and animation and detaches from the session, but keeps your panel setup. If you have unsaved changes it asks first.

Next, fine-tune the result on the timeline: see [[Cantina-Studio-Timeline-and-Editing]].

## Related pages

- [[Cantina-Studio]]: overview and getting started
- [[Cantina-Studio-Timeline-and-Editing]]: editing beats, sections, frames and serial commands
- [[Cantina-Studio-Sessions-and-Library]]: Setup, sessions, saving, syncing and exporting
- [[Media-Editor]]: cropping a song
- [[Maestro-Tab]]: the simple frame-and-delay sequence recorder
