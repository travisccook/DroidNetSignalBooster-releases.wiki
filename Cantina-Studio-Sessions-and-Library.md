# Cantina Studio: Sessions, Setup and the Library

This page covers where your Cantina Studio work lives: the panel setup, sessions on the Booster, and the ways to keep an animation: saving the session, saving to the Maestro's Sequence Library, or exporting a file.

For the editing tools themselves, see [[Cantina-Studio-Timeline-and-Editing]].

## Setup

**⚙ Setup** in the top bar holds the settings you change rarely. It opens by itself the first time, until you click **Accept Configuration**.

<!-- screenshot:studio-panel-config - The Setup dialog: the Panel Configuration list grouped by panel group with the 6 of 8 enabled summary and Accept Configuration, the Beat detection engine, and Refresh config from device -->

![The Setup dialog with the panel list, beat detection engine and Refresh config button](images/studio-panel-config.png)

**Panel Configuration** lists the panels Cantina Studio can animate, grouped by panel group, with an "enabled" count such as "6 of 8 enabled". Each panel is a Maestro channel, numbered from CH0. Each group has **All** and **None** buttons, and **Select All** and **Clear All** below the list work on every panel (Select All only ticks panels that have a group).

- The groups are **Pie Panels**, **Dome Panels**, **Group A**, **Group B** and **Group C**. Panels in the same group move together, which is what makes waves and chases look right.
- A panel needs a group before you can enable it. If you try without one, Cantina Studio reminds you to assign a group and highlights the group menu.
- A channel set to Output or Input on the Maestro tab is marked **non-servo** and is skipped.
- **Accept Configuration** closes the dialog and remembers that you have set up. It checks that at least one panel is enabled and that every enabled panel has a group.

Cantina Studio takes the panel list, each channel's servo travel and its group from the Maestro, and re-reads them every time it generates an animation. Make lasting changes on the Maestro tab: set a channel's **Studio Group** to **Not a panel** to leave it out. A change you make to a panel in Setup lasts only until Cantina Studio next re-reads the Maestro.

**Beat detection** picks the engine: **On-Device**, **Signal Booster** or **Auto**. See [[Cantina-Studio-Generating-Animations]].

**Refresh config from device** pulls the Maestro's current servo travel and groups straight away and reports what changed.

## Sessions

A **session** is a whole Cantina Studio project: the song, the detected beats, the sections, the generated frames and your edits. Sessions are stored on the Booster, song included, so you can reopen one later and keep working. Cantina Studio also reopens the session you were last in when you come back.

<!-- screenshot:studio-sessions - The session menu open under the session name in the top bar, with New session, Open…, Save as… and Rename… -->

![The session name in the top bar with its menu](images/studio-sessions.png)

The session controls sit at the top of the page:

- **The session name** (or **Untitled**) opens a menu: **New session**, **Open…**, **Save as…** and **Rename…**.
- A dot beside it shows you have unsaved changes.
- **Save** saves the session (`Ctrl`+`S`). It is greyed out until a song is loaded, and again once there is nothing new to save.

The first **Save** of a new session asks for a name, with the song's file name suggested, and stores a copy of the song with it. After that, **Save** updates the session in place. When a song was added to a session that opened without one, or swapped with **Replace Audio**, **Save** puts the song into the same session, with the same name and no "(copy)". While the song uploads, the button reads **Saving…**. If the upload fails (for example the card is full), Cantina Studio shows "Failed to save:" followed by the reason (for example "Upload incomplete" if the upload was cut off, or an error from a full card), the session keeps its old song and work on the Booster, and the new song stays marked unsaved so you can press **Save** again. **Save as…** (`Ctrl`+`Shift`+`S`) saves a new, separate session and leaves the original alone. For a session that already has a name it suggests that name with "(copy)" added. If the name is taken it asks before overwriting.

Cantina Studio also saves an already-saved session by itself about every 30 seconds while it has unsaved changes. It does not auto-save while a newly added or replaced song is waiting for **Save**: the unsaved dot stays on, its tooltip reads "Unsaved: the song is not on the Booster yet. Save to store it with the session.", and leaving or reloading the page asks first.

**New session** starts an empty project, and asks first if you have unsaved changes.

### Open a session

**Open…** shows your saved sessions. Each row gives the name, the length, the BPM, the number of sections and when it was saved. The session you are in carries an **Open now** badge.

- Type in the filter box to narrow the list by name.
- Click a row to select it, then **Open**, **Rename** or **Delete**. Double-click a row, or press `Enter`, to open it. **Delete** asks you to confirm, then permanently removes the session, its saved song and that song's revert copy. There is no undo.

If the Maestro's servo settings have changed since the song was generated, opening a session tells you which channels differ and suggests regenerating.

## Keeping an animation

**Save**, **Save to Library** and **Export** go to three different places.

| Action                  | Where it goes                      | Use it to                                                                             |
| ----------------------- | ---------------------------------- | ------------------------------------------------------------------------------------- |
| **Save** / **Save as…** | Session storage on the Booster     | Keep working on the project later (song and edits)                                    |
| **Save to Library**     | The Maestro tab's Sequence Library | Make the animation a sequence you can run, trigger from a WCB, or sync to the Maestro |
| **Export ▾**            | A file downloaded to your computer | Back up, share or move it                                                             |

### Save to Library

**Save to Library** in the top bar appears once a Maestro is selected. It asks for a **Sequence Name** (the session's name is suggested) and saves the animation as a sequence in the Sequence Library. Cantina Studio keeps the session's song and beats with it. If a sequence with that name already exists, it asks:

- **Cancel**: do nothing.
- **Save as New**: save it as a separate sequence.
- **Overwrite**: replace the existing sequence's frames.

If the song was cropped and the beats are out of date, it warns you first but doesn't stop you.

Find the sequence on the Maestro tab, where you can run it, give it a **Trigger** name for the WCB, tick **Sync** and press **Sync to Device** to put it on the Maestro for standalone playback, or open its version history to restore an earlier version. Syncing overwrites the Maestro's onboard memory with the library's synced sequences. All of that is covered in [[Maestro-Tab]]. The sequence's **Studio** button there opens it back in Cantina Studio.

> **In DroidNet 3.0.0, deleting the sequence on the Maestro tab also deletes this session with its song.** Use **Export session file…** first if you want to keep it. The next version keeps the song. <!-- wiki-lint: ok -->

Saving to the library and syncing are separate steps, and a Maestro must be connected for both.

### Export

The **Export ▾** menu has two groups of items.

**The animation as a file** (greyed out until an animation exists):

| Item                                          | File                     | What it is                                                                    |
| --------------------------------------------- | ------------------------ | ----------------------------------------------------------------------------- |
| **Download JSON (for Signal Booster import)** | `maestro-animation.json` | The animation in the Booster's own format                                     |
| **Download Maestro script**                   | `maestro-animation.txt`  | A Maestro script                                                              |
| **Download CSV**                              | `maestro-animation.csv`  | One row per frame with each channel's position, for inspection or other tools |
| **View Maestro script**                       |                          | Shows the script in a window you can copy from (once a Maestro is selected)   |

**The whole session as a file:**

- **Export session file…** downloads the session, song included, as a `.json` file for backup or to move it to another Booster.
- **Import session file…** loads such a file as a new session named after the original with "(imported)" added. Find it under **Open…**.

## Sounds from the droid

**Load song ▾ → From HCR or CHiRP…** loads a sound that is already on your droid's HCR or CHiRP as the song. See [[Cantina-Studio-Generating-Animations]].

Going the other way, **✂ Crop** opens the crop editor, which can send a cropped song to the HCR's sound list or to the CHiRP's card as well as save it back. See [[Media-Editor]].

## Troubleshooting

**Save is greyed out.** It needs a loaded song, and it stays greyed while there is nothing new to save.

**Crop is missing.** It appears only for a saved session whose song is on the Booster. Save first.

**"Audio file missing" when opening a session.** The session opens without its song, and its beats and animation are kept but can't play. Load the song (**Load song ▾**, then **From this computer…** or **From HCR or CHiRP…**, or drop it on the timeline).

- If it is the same length as the saved song (within half a second), the session keeps its beats, sections, animation and channel locks, and Cantina Studio says "Song added. The session keeps its beats and animation; save to store the song with it."
- If the length differs, or the session didn't record one, a **Keep This Session's Work?** dialog names both lengths and offers **Keep Work** (the default), **Replace Work** (new beats and animation for this song) or **Cancel** (nothing changes).
- Then press **Save** (or **Save to Library**): the song goes back into the same session, with the same name. Until then auto-save waits, and **Crop** stays hidden until the save.
- Adding a song to a library sequence opened as frames only asks the same question; **Keep Work** keeps its frames with the song.

**Opening a session warns that servo settings changed.** The animation still holds the old travel and groups. Press **🎲 Re-roll…** or use a section tool to rebuild it with the Maestro's current settings.

**Save to Library says the sequence exists.** Choose **Save as New** to keep both, or **Overwrite** to replace the old one.

## Related pages

- [[Cantina-Studio]]: overview and getting started
- [[Cantina-Studio-Generating-Animations]]: loading a song, beat detection, sections, patterns and Re-roll
- [[Cantina-Studio-Timeline-and-Editing]]: the timeline, frame editor and serial commands
- [[Maestro-Tab]]: the Sequence Library, Sync and Triggers
- [[Media-Editor]]: cropping a song
