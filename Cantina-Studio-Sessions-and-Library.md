# Cantina Studio: Sessions, Panels, and the Library

This page covers where your Cantina Studio work lives: the panel layout, sessions on the
device, and the three different ways to keep an animation — saving a session, saving to
the Maestro's Sequence Library, and exporting a file.

For the editing tools themselves, see [[Cantina-Studio-Timeline-and-Editing]].

## Panel configuration and groups

The **Panel Configuration** section (at the top of Cantina Studio) is a one-time setup
that decides which panels get animated and how they move together. Each panel maps
to a Maestro channel, numbered starting at **CH0**.

<!-- screenshot:studio-panel-config - The Panel Configuration section showing panels grouped with color indicators -->
![Panel Configuration showing panels assigned to groups with color indicators](images/studio-panel-config.png)

Each panel can be assigned to one of five groups: **Pie Panels**, **Dome Panels**,
**Group A**, **Group B**, or **Group C**. Each group has its own color indicator in the
panel grid.

Panels in the same group move together, which is what makes coordinated effects like
waves and chases look right.

> **Note:** You must **assign a group before enabling a panel**. If you try to enable a
> panel that has no group, Cantina Studio blocks it and shows a reminder
> ("Assign a group (Pie, Dome, or Group A/B/C) before enabling this panel"), and
> highlights the group dropdown.

Use **Select All** / **Clear All** to toggle panels in bulk (Select All only enables
panels that already have a group), and **Accept Configuration** to collapse the section.
The summary (for example "6 of 8 enabled") reflects your current selection. You can
expand the section again at any time to make changes.

The same panel groups are configured per channel on the **Maestro** tab (in the channel
configuration), so Cantina Studio and the Maestro tab share one layout for a device.

## Sessions

A **session** is your whole Cantina Studio project — the uploaded audio, detected beats,
sections, generated frames, and your edits. Sessions are stored **on the device**, and
they include the audio file, so you can reopen a project later and keep working.

<!-- screenshot:studio-sessions - The Sessions list with Load/Rename/Delete rows and the save controls -->
![The Sessions list with Load, Rename, and Delete actions and the unsaved-changes indicator](images/studio-sessions.png)

The **Sessions** section lists your saved projects, each with **Load**, **Rename**, and
**Delete**. A small indicator next to the "Sessions" heading appears when you have
unsaved changes.

The buttons below the list manage the current project:

- **New Session** — start a fresh project.
- **Save** — save the current session. (Available once a session exists.)
- **Save As** — save the current work as a new, separate session, leaving the original
  untouched. (`Ctrl`+`Shift`+`S`.)
- **Export** — download the session as a `.json` file (for backup or moving it to
  another device).
- **Import** — load a session from a `.json` file.

> **Note:** Save (`Ctrl`+`S`) updates the existing session in place. Save As creates a
> copy under a new name — use it when you want to branch off without overwriting the
> original.

### Auto-save and recovery

Cantina Studio auto-saves a session that has unsaved changes roughly every 30 seconds
(once the project has been saved at least once and has audio loaded). When you reopen
Cantina Studio it can restore your last session, so an interrupted edit is not lost.

## Three ways to keep an animation

It helps to understand that **Save to Library** and **Export** are two different
destinations:

| Action | Where it goes | Use it to... |
| --- | --- | --- |
| **Save** / **Save As** (Sessions) | Session storage on the device | Keep working on the project later (audio + edits) |
| **Save to Library** | The Maestro's Sequence Library on the device | Make the animation a sequence you can sync to the Maestro and play standalone |
| **Export** | A file downloaded to your computer | Back up, share, or import the animation elsewhere |

### Save to Library

The header's **Save to Library** button saves the generated animation as a named
sequence in the device's Sequence Library (the same library the Maestro tab uses). If a
sequence with that name already exists, Cantina Studio asks what to do:

- **Cancel** — do nothing.
- **Save as New** — keep both; save under the chosen name as a separate sequence.
- **Overwrite** — replace the existing sequence's frames.

### Export formats

The **Export** section (at the bottom) downloads the *animation* as a file. Choose a
format, then click **Download** (or **Preview** to see it first):

| Format | File | What it is |
| --- | --- | --- |
| **JSON (for Signal Booster import)** | `.json` | The animation in Signal Booster's own format — import it back into a booster |
| **Maestro Script (.txt)** | `.txt` | A Maestro script you can use directly |
| **CSV Spreadsheet** | `.csv` | One row per frame with each channel's position — for inspection or external tools |

## Syncing a sequence to the device

Once an animation is in the Sequence Library (via **Save to Library**), you sync it to
the Maestro from the **Maestro** tab's Sequence Library. Syncing writes the sequence into
the Maestro's onboard memory so it can play standalone (triggered without the web
interface).

- Mark a sequence's **sync to device** toggle to include it; the library shows the
  subroutine index each synced sequence will get on the device.
- The Signal Booster warns you that syncing **overwrites the Maestro's onboard memory**,
  and tells you how many already-synced sequences will be replaced, before it proceeds.
- After a code or library change, the synced state can fall out of date — the booster
  detects that the device no longer matches the library and prompts you to re-sync.

> **New in 2.1:** richer multi-section songs now fit on the Maestro. Songs with several
> sections, multiple panel groups, and smooth sine / breathing motion are stored on-device
> **with their curves intact**, so they play standalone the way they look in the preview. A
> song that is too large to fit on-device automatically falls back to booster-streamed
> playback — syncing is never worse than before.

### Version history

Each time a library sequence is updated, the previous version is kept. From the Sequence
Library you can open a sequence's **Version History** and **Restore** an earlier version
(each entry shows its version number, frame count, and when it was saved).

> **Note:** Saving to the library and syncing are not the same step. Saving puts the
> animation in the library; syncing pushes the library's flagged sequences into the
> Maestro's memory. A device must be connected for both.

## Related Pages

- [[Cantina-Studio]] - Overview and getting started
- [[Cantina-Studio-Generating-Animations]] - Audio, beat detection, and patterns
- [[Cantina-Studio-Timeline-and-Editing]] - The timeline, frame editor, and live preview
- [[Maestro-Tab]] - The simple frame-and-delay sequence recorder
