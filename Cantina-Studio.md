# Cantina Studio

## What it does

Cantina Studio builds music-synced servo animations for your Maestro. Load a song and it finds the beats, splits the song into sections, picks a movement pattern for each and generates an animation that opens and closes your panels in time with the music. You can then fine-tune it, play it on the real servos, save it to the Maestro's Sequence Library, or export it as a file. It can also fire WCB commands on chosen beats.

Cantina Studio runs from your Signal Booster, so it needs no internet connection. The song plays in your browser.

<!-- screenshot:studio-overview - Cantina Studio with a song loaded, beats detected and an animation generated: top bar, song strip, timeline with the Beats, waveform, Animation and Serial lanes, and the Full Animation Overview -->

![Cantina Studio with a song loaded, beats detected and an animation generated](images/studio-overview.png)

## What you need

- A Signal Booster (see [[What-You-Need]]).
- A Pololu Maestro with your servos on it: Micro Maestro 6, or Mini Maestro 12, 18 or 24. Plug it into the Booster with USB, in USB Dual Port mode. See [[Maestro-Tab]].
- A phone or computer with a browser on the Booster's network. Cantina Studio opens there, and the song plays in the browser.

![What you need for Cantina Studio: Booster, Maestro and a phone or computer](images/diagram-need-cantina.png)

- **Signal Booster:** see [[What-You-Need]].
- **Pololu Maestro:** see [[Maestro-Tab]].
- **Phone or computer:** opens Cantina Studio; this page.

**Already have WCBs?** Cantina Studio doesn't need them. It talks to the Maestro over USB. WCBs only come in if you attach WCB commands to beats (see [WCB commands](#wcb-commands)).

## Set it up

1. Connect the Maestro to the Booster and open the [[Maestro-Tab]]. If the tab is missing, turn it on in Config → Features → Optional Features.
2. In the Maestro tab's channel settings, set each panel servo's **Studio Group**: **Pie Panels**, **Dome Panels**, **Group A**, **Group B** or **Group C**. Channels in the same group move together. A channel left on **Not a panel** is never animated. Cantina Studio reads its panel list, servo travel and groups from the Maestro, so this is where you set them. Channels are numbered from CH0.
3. Click **Open Studio** at the top of the Maestro tab. Cantina Studio opens at `http://[device].local/studio`. The **← Back to Signal Booster** link in its top bar takes you back.
4. The first time, **Setup** opens by itself. Check the list of panels, then click **Accept Configuration**. You can reopen it any time with **⚙ Setup**. See [[Cantina-Studio-Sessions-and-Library]].
5. Optional: in Setup, pick the **Beat detection** engine. The default, **Auto**, suits most songs. See [[Cantina-Studio-Generating-Animations]].

Cantina Studio picks the first Maestro it finds. If you have several, choose one in the device selector next to the title; its dot is green while it is connected.

Cantina Studio needs a Maestro with at least one panel set up. It takes its panels from the Maestro, so with none connected there is nothing to animate.

## The Cantina Studio screen

| Where                   | What is there                                                                                                                                                                                                                                              |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Top bar                 | The device selector, the session menu and **Save**, **Save to Library** (once a Maestro is selected), **Export ▾**, **⚙ Setup**, the **?** help menu and the light/dark button.                                                                            |
| Song strip              | The song's name and length, its **BPM** with **Tap** and **Set**, the time signature, the beat and frame counts, and an **ⓘ** with the detection details. On the right: **Load song ▾**, **✂ Crop**, **🎲 Re-roll…** and a **⋯** menu with **Start over**. |
| Play row                | Skip back, Play/Pause, **Stop**, skip forward, the time, **Live Preview**, a progress bar, **Undo** and **Redo**.                                                                                                                                          |
| Timeline                | The **Beats** track, the waveform, the **Animation** track with one row per panel group, and the **Serial** lane. Zoom buttons, a minimap and **Follow** sit above it.                                                                                     |
| Tools row               | Under the timeline: **Beats** (Detect, Tap beat, Clear), **Sections** (Add section at playhead, Detect, One pattern for whole song) and **Serial** (+ Command at playhead). **Regenerate** appears here after you edit sections or beats.                  |
| Full Animation Overview | Every enabled panel across the whole song, with the playhead and the section markers, at the bottom. It appears once an animation exists.                                                                                                                  |

## Cantina Studio or the Maestro tab

The Signal Booster has two places to build servo animations.

|               | Maestro tab                                                   | Cantina Studio                                  |
| ------------- | ------------------------------------------------------------- | ----------------------------------------------- |
| Best for      | Simple, hand-built sequences                                  | Full beat-aligned animations set to music       |
| How you build | Pose the servos and capture frames, with a delay between each | Load a song; patterns are generated to the beat |
| Timing        | You set the delay per frame                                   | Moves land on the detected beats                |
| Audio         | None                                                          | Drives the whole animation                      |

Use the Maestro tab for a few frames with pauses between them. Use Cantina Studio for an animation that dances to a track. Both end up in the same Sequence Library. You can also open a library sequence in Cantina Studio from its **Studio** button on the Maestro tab: a sequence saved from Cantina Studio reopens with its song and beats, and any other opens with its frames only.

## Everyday use

1. **Load a song.** Click **Load song ▾** and choose **From this computer…**, or drop an MP3, WAV or OGG file on the timeline. Cantina Studio detects the beats, picks the sections and patterns and builds the animation for you.
2. **Play it.** Press Play (or `Space`) to hear the song with the playhead running across the timeline. Turn on **Live Preview** to move the real servos as it plays. Press **Stop** to halt, rewind and de-energize the servos.
3. **Change it.** Re-roll everything with **🎲 Re-roll…**, or click a section's label on the waveform to change just that section. See [[Cantina-Studio-Generating-Animations]].
4. **Fine-tune.** Fix beats, split or merge sections, hand-edit single frames and attach serial commands. See [[Cantina-Studio-Timeline-and-Editing]].
5. **Keep it.** **Save** the session to the Booster, **Save to Library** for the Maestro's Sequence Library, or use **Export ▾**. See [[Cantina-Studio-Sessions-and-Library]].

The sun/moon button in the top bar switches between light and dark. Cantina Studio follows your system setting the first time and remembers your choice afterward. The **?** menu has **Getting started** and **Keyboard shortcuts** (also the `?` key).

## WCB commands

Two things connect Cantina Studio to WCB commands:

- **Play a saved animation from a WCB.** Save the animation to the library, then give it a **Trigger** name in the Maestro tab's Sequence Library. Sending `@A` plus that name from a WCB, a controller button or the Serial tab plays it, and `@Astop` halts it. The setup is covered once in [[Automating-with-WCB-Commands]].
- **Fire WCB commands on beats.** The Serial lane puts commands on beats of the song. **Send to WCB live** sends them to a WCB as the playhead passes, and **Copy WCB Timer String** copies them as one WCB timer string. See [[Cantina-Studio-Timeline-and-Editing]].

## Troubleshooting

**Cantina Studio opens with no panels, or says the device has no panel configuration.** No channel has a Studio Group yet. Set at least one on the Maestro tab (step 2 above), then press **Refresh config from device** in **⚙ Setup**.

**Live Preview is greyed out.** It needs a Maestro selected in the device selector with its panels loaded. If the Maestro's channel settings can't be read, Cantina Studio shows an error and the selector goes back to **Select Device…**.

**A panel is marked "non-servo" and doesn't move.** Its channel is set to Output or Input on the Maestro tab. Cantina Studio skips those channels.

**The servos don't move during playback.** Check **Live Preview** is on and that the Maestro is in USB Dual Port mode. The Maestro tab warns you if it isn't. See [[Maestro-Tab]].

**Save to Library is missing.** It appears once a Maestro is selected.

**The first load takes a moment.** Cantina Studio shows a loading cover while it connects to the Booster, finds the Maestros, loads your panel setup and reopens your last session.

**Beat detection fails or is slow.** If **Signal Booster** detection fails, Cantina Studio says so and falls back to basic in-browser detection. On a device with little memory, a large song can make **On-Device** detection slow or fail, and Cantina Studio warns you first. Try a shorter song, or choose **Signal Booster**. See [[Cantina-Studio-Generating-Animations]].

**A session opens without its song.** Cantina Studio says "Audio file missing -- loading session without audio". The session's beats and animation are there, but it can't play. Load the song (**Load song ▾**, then **From this computer…** or **From HCR or CHiRP…**, or drop it on the timeline). If it is the same length as the saved song (within half a second), the session keeps its beats, sections, animation and channel locks. If the length differs, a **Keep This Session's Work?** dialog offers **Keep Work**, **Replace Work** or **Cancel**. Then press **Save** to store the song with the session. See [[Cantina-Studio-Sessions-and-Library]].

Fixes for beats, patterns and saving are on the sub-pages below.

## Related pages

- [[Cantina-Studio-Generating-Animations]]: loading a song, beat detection, patterns, moods, sections and Re-roll
- [[Cantina-Studio-Timeline-and-Editing]]: the timeline, beats, frames, serial commands and playback
- [[Cantina-Studio-Sessions-and-Library]]: Setup, sessions, Save to Library and export
- [[Maestro-Tab]]: the simple frame-and-delay recorder and the Sequence Library
- [[Automating-with-WCB-Commands]]: triggering a saved animation from a WCB
- [[Media-Editor]]: cropping a song
