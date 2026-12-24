# Maestro Tab

The Maestro tab controls Pololu Maestro servo controllers from the Signal Booster. You move servos live, build keyframe animations, keep them in a library and trigger them from a WCB.

## What it does

The tab is split into cards:

- **Maestro Device** selects and connects a controller, and backs up or restores its setup.
- **Servo Control** gives live control of every channel: position, speed and acceleration.
- **Animation Editor** builds a sequence from poses you capture or patterns you add, on one timeline.
- **Sequence Library** saves, reorders and syncs sequences, and gives them WCB triggers.
- **WCB Control** sets up stream triggers, flourish triggers and the WCB serial link to the Maestro.
- **Flourish styles** sets how each emotion moves your panels.
- **Script Editor** shows the generated Maestro script, and lets you review or edit it.

The Maestro tab is for simple keyframe animation: poses with pauses between them. For music-synced, beat-aligned servo animation use [[Cantina-Studio]], which the **Open Studio** button at the top of the tab opens. This page doesn't cover Cantina Studio.

The Maestro tab is **off until you switch it on** in **Config → Features → Optional Features**: switch on **Maestro Servo Controller**. See [[Config-Tab]]. Until then the tab shows **Maestro Servo Control Disabled** with a **Turn on in Config** button.

<!-- screenshot:maestro-overview - Connected Micro Maestro 6 showing the Servo Control table (CH0-CH5), position sliders, speed/accel, and the device info bar -->

![Maestro servo controller showing channels CH0-CH5 with position sliders and control buttons](images/maestro-overview.png)

## What you need

- A Signal Booster (see [[What-You-Need]]).
- A Pololu Maestro: Micro Maestro 6, or Mini Maestro 12, 18 or 24, with its own Pololu firmware. Plug it into the Booster with USB and set it to USB Dual Port mode; the tab warns you if it is in another mode.
- Optional: a WCB, if you want the WCB's `;M` commands to move the Maestro too. Wire one of the WCB's serial ports to the Maestro's RX and TX pins. See [[WCB-Tab]].

![What you need for the Maestro tab: Booster, Maestro and an optional WCB](images/diagram-need-maestro.png)

- **Signal Booster:** see [[What-You-Need]].
- **Pololu Maestro:** this page.
- **WCB:** optional; see [[WCB-Tab]].

**Already have WCBs?** The Maestro tab needs only USB, so your WCBs need no change. Wire a serial port of one of them to the Maestro only if you want `;M` commands to reach it.

## Set it up

1. Switch on **Maestro Servo Controller** in **Config → Features → Optional Features** (see above).
2. Connect the Maestro to the Booster by USB.
3. Open the **Maestro** tab. Pick the Maestro in the **Device** list, pressing **Refresh** if it isn't there. It connects when you select it. If nothing is found the tab says **No Maestro detected**.
4. Check the serial mode (below). Press **Disconnect** whenever you are done.

The device info bar shows the **Model** and **Serial** of the connected Maestro, and a sync badge: **Not synced**, **N changes pending** or **Synced** with how long ago.

### Serial mode

The Maestro must be in **USB Dual Port** serial mode for this tab to control it. If it is in another mode (for example UART), a **Serial Mode Issue** banner appears with a **Fix Now** button that switches the mode for you, and a **Dismiss** button. After the change a **Power Cycle Required** banner may appear: unplug the Maestro, wait 5 seconds, plug it back in, then press **Done - Reconnect**.

### Back up and restore

When a Maestro is connected, a row of buttons lets you save and restore its setup:

- **Export for MCC** downloads a Pololu Maestro Control Center file with the channel settings and each sequence's motion. WCB triggers, serial commands, sync flags and Studio links are not included.
- **Back up library** downloads every sequence with its WCB triggers, serial commands and sync flags, plus the channel names. Cantina Studio audio sessions are not included.
- **Import** loads a Maestro Control Center settings file (`.txt` or `.xml`), a library backup (`.json`) or a device config (`.json`). Restore a **Back up library** file with it.
- **Reset to Defaults** deletes the whole sequence library at once and stages factory settings for every channel and name. Nothing is written to the Maestro until you press **Apply All Changes**. A confirmation lists what will go first.

Use **Back up library**, not **Export for MCC**, when you want to keep your triggers and serial commands.

<a id="cantina-songs"></a>

> **In DroidNet 3.0.0, deleting a sequence also deletes its Cantina Studio song.** A sequence made in Cantina Studio is linked to its session there. Deleting it (**✕** or **🗑 Delete**), **Reset to Defaults** and an **Import** that replaces the library also delete that session with its song and beats, and the confirmation doesn't say so. To keep them, open the session in Cantina Studio first and use **Export session file…** (see [[Cantina-Studio-Sessions-and-Library]]). The next version keeps the songs. <!-- wiki-lint: ok -->

## Everyday use

### Servo Control

Channels are numbered from **CH0**, matching the Maestro's physical channel numbers. Each row shows:

| Column        | What it is                                                                                                |
| ------------- | --------------------------------------------------------------------------------------------------------- |
| **CH**        | The channel number. Click it to open the channel's settings.                                              |
| **Name**      | A custom name for the channel. Double-click to edit it.                                                   |
| **Position**  | A slider for the servo position. Dragging it moves the servo as you drag.                                 |
| **Value**     | The position in microseconds.                                                                             |
| **Speed now** | A speed limit that applies immediately and is not saved to the Maestro (0 to 255; 0 = unlimited).         |
| **Accel now** | An acceleration limit that applies immediately and is not saved to the Maestro (0 to 255; 0 = unlimited). |
| **Actions**   | Lock out, center, enable or disable, and hide.                                                            |

Channels in **Output** mode show a **LOW** / **HIGH** toggle instead of a slider. Channels in **Input** mode show the pin's reading and no controls.

The Actions buttons for a servo channel are:

- **Lock** (padlock) locks the channel out; see Channel lockouts below.
- **C** centers the servo.
- The **●** / **○** button disables or enables the servo.
- **−** hides the channel. A row at the bottom counts hidden channels and has a **Show All** button. Hidden channels are remembered in your browser for each Maestro.

The card header holds **Expand All**, **Collapse All**, **Go Home** (all servos to their home positions), **Center All**, **Disable All** (stops the pulses to every servo at once) and the **Show** filter:

- **All Channels** shows every channel.
- **Active Only** shows channels whose servo is on (a non-zero position), Output channels driven HIGH, and channels with unsaved changes.
- **Named Only** shows channels you have given a name.

### Maestro Numbers

We recommend giving every Maestro in your droid its own number: the number your WCBs use for it. If your WCB
config says `?MAESTRO,M2:W2S1:57600`, set that Maestro's number to 2, and then `;M2`, `@LOCK2` and `@MOVE2` all
mean the same Maestro. This is a recommendation, not a requirement: every command keeps working whatever the
numbers are.

A Maestro wired straight to a WCB (no Signal Booster in between) already needs this: the WCB addresses it by that
number. A Maestro plugged into a Signal Booster by USB only has no `;M` address, so give it a number that no WCB
slot and no other Maestro uses. Its Booster's WCB number is a good choice when it is free.

Pololu ships every Maestro as 12, so two Maestros you haven't renumbered answer the same tokens.

Under Servo Control, **Maestro number** shows the current number. **Change** sets it (0 to 127).

- **A suggestion.** With one Maestro and one WCB on the Booster, the tab may suggest a number from your WCB
  setup, with a button such as **Use 2** that fills it in. Otherwise a short line repeats the recommendation
  above.
- **A shared number.** The tab points out another Maestro, on this Booster or another one, that has the same
  number: commands for that number reach both. It also points out a WCB `?MAESTRO` slot with the number, unless
  the slot is this Maestro's own (on a WCB plugged into this Booster). Then `;M2` reaches that other Maestro while
  `@MOVE2` reaches this one.
- **Import.** Importing a Maestro settings file sets the number saved in it. When that changes the number, the
  tab warns you which commands stop reaching this Maestro.

Setting the number does not move anything, and DroidNet's commands use the new number straight away.

When you renumber a Maestro, update the stored commands and buttons that name its old number (`@LOCK`,
`@UNLOCK`, `@MOVE`, `@POS`) in the same sitting.

### Channel settings

Press a channel's number, or **Expand All**, to open its settings:

| Setting                                             | What it does                                                                                                                                                                                 |
| --------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Mode**                                            | Servo, Servo Multiplied, Output or Input.                                                                                                                                                    |
| **Studio Group**                                    | Not a panel, Pie Panels, Dome Panels, or Group A, B or C. Channels in a group move together in Cantina Studio, and the pattern panel of the Animation Editor can pick a whole group at once. |
| **Flourish**                                        | Tick it to let flourishes move this panel, and set how far it opens (**% max open**). It needs a Studio Group of Pie Panels or Dome Panels.                                                  |
| **Min** and **Max**                                 | The position limits, in microseconds. Commands outside them are clipped.                                                                                                                     |
| **Home Mode** and **Home**                          | What the servo does at power-up (Off, Ignore or Goto) and the position it goes to.                                                                                                           |
| **Neutral** and **Range**                           | The center and half-range for 8-bit commands.                                                                                                                                                |
| **Startup speed limit** and **Startup accel limit** | Limits saved to the Maestro and used from startup. 0 = unlimited.                                                                                                                            |

Changes are held until you press **Apply All Changes**, which writes them to the Maestro.

### Channel lockouts

A locked channel stays still against everything the Booster sends it: flourishes, library sequences, `@A` triggers, the Maestro tab's sliders and buttons, Cantina Studio, and WCB servo commands the Booster relays. Use it for a door with a gadget deployed through it.

- Press the padlock in a channel's Actions to lock or unlock it. A locked channel's slider and center button are greyed out, and a note appears above the table.
- Lockouts are saved per Maestro.
- A synced sequence that a WCB starts with `;M` ignores lockouts. To keep a lock, give the sequence a **Trigger** and start it with that instead. The note above the table says the same.
- Scripts run from the [Script Editor](#script-editor) (or Maestro Control Center) run on the Maestro itself and ignore lockouts.
- The `@LOCK` and `@UNLOCK` tokens lock and unlock channels from a WCB. The number they use to name this Maestro is shown at the top of the Servo Control card, above the channels, as "Device number for @LOCK / @UNLOCK tokens: N" (it shows "unknown" if it can't be read, and the line is hidden if the Booster doesn't recognise the selected Maestro). See [[Automating-with-WCB-Commands]].
- A library sequence's **Guard** box is the other half: while the Booster plays that sequence, flourishes leave its Maestro alone. Use it for deploy and retract routines.

### Animation Editor

The Animation Editor sits right under Servo Control, because that is where you set the poses it captures. A sequence is a list of poses with a pause between each one. You can build one two ways and mix them freely on the same timeline:

- **Pose it yourself:** move the servos in Servo Control, then **Capture pose** for each frame.
- **Start from a pattern:** **+ Add a pattern** opens a panel that generates motion (a wave, chase, breathe and so on) and adds it to the timeline.

When the timeline is empty, the editor shows both options as a start panel. The card header always shows the sequence's status and the **New**, **Save** and **Save as new** buttons, whatever else is open.

#### The timeline

The timeline draws one **sparkline lane per channel** above a numbered marker row. Both share a single horizontal axis that represents **cumulative delay**, so the spacing between markers reflects the actual timing of your animation: a longer gap is a longer delay. Servo channels plot their target position; Output channels plot a 0/1 square wave held across each gap; Input channels are skipped.

You can edit directly on the timeline:

- **Drag a point** up or down to change a servo's position in that frame.
- **Drag a frame marker** left or right to change the delay before it (its `ms` label updates).
- **Use the reorder arrows** on the selected marker to swap a frame earlier or later.
- **Drag the playhead** to scrub through the sequence (a click on blank timeline just moves it). The playhead marks a moment in time, so it stays put when you add or retime frames.
- **Click an Output segment** to toggle it HIGH or LOW.

Below the timeline, a collapsible **Frame list & details** section lists every frame in text form.

<!-- screenshot:maestro-animation-editor-record - Animation Editor with the header save group, the name row with the Servos follow edits switch, the toolbar, the sparkline timeline, frame markers with gap-ms labels, and a selected frame's editor panel open -->

![Animation Editor showing the sparkline timeline, frame markers, and frame editor](images/maestro-animation-editor-record.png)

#### Capturing poses

The name row holds the sequence **Name** (a new sequence starts as "Sequence 1", "Sequence 2" and so on; rename it any time) and the **Servos follow edits** switch. When the switch is on, dragging a point or the playhead and clicking a frame move the real servos; turn it off to edit without moving the droid.

The toolbar below it:

- **◉ Capture pose** captures the pose set in Servo Control as a new frame at the end.
- **Insert after playhead** captures the pose and inserts it after the frame at the playhead.
- **Hold … ms** is how long each newly captured frame holds before the next one.
- **+ Add a pattern** opens the pattern panel (see below).
- **▶ Play** and **■ Stop**. Play runs the sequence on the servos from the playhead. While it plays, the playhead moves along with the time beside it and the frame being played is highlighted. After Stop the playhead stays where playback got to, so Play carries on from there; at the last frame, Play starts over from frame 1. Serial cues fire from the same point. Play takes over from whatever else is driving the Maestro, and **Stop** stops everything driving it.
- **Loop** repeats from the start while you play it here (it is not saved with the sequence).
- **↺ Undo** and **↻ Redo** step backward or forward through your edits.

Capturing a pose ends any frame selection, so your next slider move sets the next pose rather than changing the frame you had selected.

**Which channels are captured.** The **Records** line under the toolbar says what **Capture pose** records. A new sequence records every channel that's on in Servo Control, including channels the Servo Control **Show** filter hides. A saved sequence records the channels its frames use.

**Change channels** opens **Channels in this sequence**: tick channels one by one, or use the Studio group buttons (Pie Panels, Dome Panels and so on), **Select all** or **Clear**. Once you change it, Capture records only the ticked channels. A ticked channel that's off in Servo Control is skipped, and the capture message says so. Ticking a channel affects later captures only. Unticking a channel that frames use asks first, then takes it out of every frame; Undo brings it back.

#### Editing a selected frame

Click a frame marker to open the frame editor:

- **Delay before** and **after (ms)** set the gap on either side of the frame (the same as dragging the marker).
- **Use current pose** replaces the frame's positions with the current servo pose.
- **⧉ Duplicate** copies the frame right after itself.
- **⧉→ To end** copies the frame to the end of the sequence.
- **Serial command…** attaches a WCB serial command to the frame.
- **✕ Delete** removes the frame (or press **Delete**).
- **Done** closes the frame editor.

While a frame is selected, the Servo Control sliders edit that frame, and Servo Control shows a note saying so. Press **Done** on either card to stop.

#### Serial commands on frames

Serial commands attached to frames show on a lane under the timeline. Click the lane to add one to the selected frame. **Serial cue options** below it holds:

- **Send serial cues during Play**, which sends the frames' commands to a WCB while the sequence plays here. Pick the WCB in the list beside it. This is best effort.
- **Copy Timer String**, which copies the frames' commands as a timer string for a WCB. A gap longer than the 30-minute timer cap shows a warning.

#### Adding a pattern

**+ Add a pattern** opens a panel above the timeline. It builds motion from a pattern and shows it on the timeline where it will land: your frames stay solid and numbered, and the pattern is drawn dashed inside a **PREVIEW** band. Play, Undo and Save stay on screen while it is open, and **✕ Cancel** closes it without changing anything.

1. **Choose servos.** The **Servos** row starts with the sequence's servos. Use the group buttons, **Select all** or **Clear**, or tick individual channels. Nothing previews until at least one is ticked.
2. **Pick a pattern** from the gallery (see below).
3. **Set the timing controls** in the sidebar:
   - **Length** is the total duration in seconds.
   - **Speed** is how fast the motion steps (1 = slow, 5 = fast).
   - **Movement range** is how much of each servo's travel the motion uses (30 to 100%).
4. **Adjust pattern options.** Each pattern exposes its own options (for example a Direction, Hold Time or Wave Size) with a short description.
5. **Choose Where** it goes, and the preview moves to match:
   - **At the end** puts it after the last frame.
   - **After frame N** puts it after the frame at the playhead (click one of your frame numbers on the timeline to choose it); the frames after it move later.
   - **Replace all** puts it in place of your frames.
6. **▶ Try on servos** (optional) plays just the pattern once on the droid; the button becomes **■ Stop** while it runs. It needs a connected Maestro.
7. **Add pattern** adds it exactly as the preview shows. On an empty timeline there's no Where choice and the button reads **Use this pattern**.

<!-- screenshot:maestro-generate-gallery - Add a pattern panel with several servos ticked, the pattern gallery (Together category), timing sliders, pattern options, and the dashed PREVIEW ghost on the timeline -->

![Add a pattern panel showing the pattern gallery, timing sliders, pattern options, and a dashed preview ghost on the timeline](images/maestro-generate-gallery.png)

A channel can take a pattern only if it is in **Servo** or **Servo Multiplied** mode with a valid **Min** and **Max** set in its settings. Channels in Input or Output mode, or without a range, are not animated by patterns. If a selected channel can't be animated, the editor tells you which channels need configuring.

#### Pattern gallery

The gallery has **18 patterns** in four categories, shown as a tab per category. Each tile has an icon, a name and a tooltip describing the motion.

| Category       | Patterns                                        |
| -------------- | ----------------------------------------------- |
| **Sequential** | Buildup, Cascade, Chase, Crest Wave             |
| **Together**   | Wave, Breathe, Burst, Swell, Heartbeat, Flutter |
| **Offset**     | Staggered Wave, Staggered Breathe, Alternating  |
| **Organic**    | Bounce, Scatter, Twitch, Random Walk, Focus     |

A few examples of what the patterns do:

- **Buildup:** channels open one at a time until all are open, then close.
- **Cascade:** like Buildup, but closes one at a time too.
- **Burst:** all pop open at once, hold, then all close.
- **Wave:** continuous oscillation; all panels move smoothly up and down in sync.
- **Breathe:** a smooth sine wave; all panels rise and fall together.
- **Heartbeat:** a pulse-pulse-rest "lub-DUB" rhythm.
- **Staggered Wave:** a rolling wave with a per-panel offset.
- **Bounce:** an elastic snap: open, overshoot, rebound, settle.
- **Scatter:** chaotic, with each panel on its own rhythm.

#### Undo and redo

Every edit to the working sequence (capturing, dragging, retiming, reordering, duplicating, deleting and adding a pattern) can be undone. Use the **Undo** and **Redo** buttons, or:

| Shortcut                                     | Action                       |
| -------------------------------------------- | ---------------------------- |
| **Cmd/Ctrl + Z**                             | Undo                         |
| **Cmd/Ctrl + Shift + Z** or **Cmd/Ctrl + Y** | Redo                         |
| **Cmd/Ctrl + D**                             | Duplicate the selected frame |
| **Delete** or **Backspace**                  | Delete the selected frame    |

Undo history is per sequence. Loading a different sequence, or pressing **New** to start fresh, resets the history, so starting a new sequence cannot be undone.

#### Saving sequences

The status in the card header shows what you are working on:

- **New sequence:** the timeline is not yet tied to a library entry.
- **Editing: <name>:** you are editing a sequence loaded from the library.
- **· unsaved:** added (in amber) when there are edits you haven't saved.

The buttons beside it:

- **➕ New** clears the timeline and starts a fresh sequence. It asks first only when there are unsaved edits.
- **💾 Save** updates the loaded sequence in place, or adds it to the library if it is new.
- **Save as new** always adds a new library entry and never overwrites the original.

The first time you save a new sequence, a message says where it went, with a **Show in Library** button. Pressing **Open Studio** with unsaved edits asks first.

### Sequence Library

The library is the source of truth for your animations. Sequences are stored per Maestro.

<!-- screenshot:maestro-sequence-library - Sequence Library with several saved sequences, the inline reorder arrows and drag handle, the info banner, and the Sync to Device button -->

![Sequence Library with saved sequences, inline reorder controls, and the Sync to Device button](images/maestro-sequence-library.png)

Each row shows the sequence's name, its frame count, duration and size, and these controls:

- **▲ / ▼** and the drag handle reorder it. The order is saved automatically.
- The number badge (**#0**, **#1**, … or **—**) is the sequence's subroutine number on the Maestro. Only sequences ticked **Sync** get a number, counted in list order, so reordering changes the numbers.
- **Sync** marks it to be compiled and uploaded to the Maestro, for standalone playback.
- **Guard** stops flourishes from moving this Maestro while the Booster plays the sequence.
- **Trigger** is the name a WCB uses to play the sequence from the library; a ⚡ badge shows the full token. Use letters and digits only; **use name** fills it from the sequence name. See [[Automating-with-WCB-Commands]] for how to send it.
- A status badge: **✓** synced, **MODIFIED** or **NEW**.
- **▶ Load & play** loads it into the Animation Editor and plays it on the servos; while it plays the button is **■ Stop**.
- **♫ Studio** opens it in Cantina Studio.
- **✎ Edit** opens it in the Animation Editor and the Script Editor.
- The clock button opens its **version history**, and **✕** deletes it. In DroidNet 3.0.0 its Cantina Studio song goes with it: see [Back up and restore](#cantina-songs). <!-- wiki-lint: ok -->

The card header has **+ New Sequence**, **{ } View All as Script** (the compiled script for the whole library) and **Sync to Device**.

**Sync to Device** compiles the synced sequences into Maestro bytecode and uploads them to the controller's memory. The **Device Sync Budget** bar shows how much of the Maestro's **8,192 bytes** the synced sequences use. A sequence over 8 KB is marked **exceeds 8KB**.

A Trigger needs no Sync: the Booster plays the sequence from its library. A subroutine number needs Sync: the sequence runs on the Maestro itself.

### WCB Control

This card sets up how a WCB drives the Maestro. You use it once and rarely change it, so the details are in [[Automating-with-WCB-Commands]]; here is what each group does.

<!-- screenshot:maestro-wcb-control - WCB Control card with the Stream triggers, Flourish triggers and Maestro passthrough groups -->

![WCB Control card with the Stream triggers, Flourish triggers and Maestro passthrough groups](images/maestro-wcb-control.png)

- **Stream triggers:** **Enable stream triggers**, the **Prefix** (default `@A`) and the **Stop word** (default `stop`), with a preview of the stop token. A status line says whether an always-on WCB listener is running. Triggers can't fire without one, and **Set up always-on** takes you to the setting.
- **Flourish triggers:** **Enable flourishes**, a **Prefix** (default `@F`) and **Stop word**, a **Turn on broadcast echo** button, and a **Try** row to play any flourish code now for a number of **Seconds**. The status line says how many channels are ticked **Flourish** on this Maestro. See [[Automating-with-WCB-Commands]] for the codes and the broadcast setup.
- **Maestro passthrough:** the **WCB link baud** (9600, 19200, 38400, 57600 or 115200). It must match the baud of the WCB serial port wired to the Maestro, or commands arrive garbled and silently do nothing. The WCB side is covered in [[WCB-Tab]].

### Flourish styles

The **Flourish styles** card sets how each emotion moves your panels. It belongs to the Booster, so every Maestro on it uses the same styles. For each emotion you can switch styles on or off, set how often each comes up, tune the flourish, **Try** it with no sound, and put it back with **Reset to defaults**.

<!-- screenshot:maestro-flourish-styles - Flourish styles card with one emotion open: its styles, how often each comes up, and the Try and Reset to defaults buttons -->

![Flourish styles card with Happy open: its four styles, how often each comes up, Try, the tuning sliders and Reset to defaults](images/maestro-flourish-styles.png)

The card header holds:

- **Copy to...** sends these styles to other Boosters in the droid.
- **Copy from...** replaces these styles with another Booster's.
- **Export** saves the styles as a profile file.
- **Import** loads a profile saved by Export. It replaces every emotion's styles and tuning on this Booster, so Export first if you may want the current ones back.

The card appears only on a Booster that has Flourish styles. The tokens that play a flourish are in [[Automating-with-WCB-Commands]]; the Boosters you copy between are set up on [[Multi-Booster-Droids]].

### Script Editor

The Script Editor is a code editor for the Maestro script of the sequence you are editing. It starts folded away: press **Show editor** to open it.

<!-- screenshot:maestro-script-editor - Script Editor showing generated Maestro script with syntax highlighting, line numbers, and Run/Stop controls plus Save/Delete/Clear buttons -->

![Script Editor showing Maestro script code and execution controls](images/maestro-script-editor.png)

You can review or hand-edit the script with editing aids:

- **Syntax highlighting:** keywords (`begin`, `repeat`, `if`, `sub`, `return` and so on), built-in commands (`servo`, `speed`, `acceleration`, `delay`, stack operations and so on), numbers, labels, operators and comments are colour-coded.
- **Line numbers** down the left gutter, so error messages line up with what you see.
- **Code folding:** block structures (`begin … repeat`, `sub … return`, `if … endif`) collapse and expand from the fold markers in the gutter.
- **Live compile-error annotations:** while a Maestro is connected, the script is checked as you type. Lines the compiler rejects are underlined in red with the error shown beneath, and the errors are summarized below the editor. They clear once the script compiles.
- **Autocomplete:** start typing a keyword, built-in command, subroutine or label (or press **Ctrl+Space**) for suggestions, including names defined in your own script.

The buttons:

- **Run** compiles the script, then asks **Upload & Run Script?** before uploading it to the Maestro and starting it. The confirmation warns about overwriting what is stored on the Maestro and shows the script size against the 8,192-byte limit.
- **Stop** stops everything driving the Maestro: the onboard script and any playing sequence.
- **💾 Save** saves changes to the current sequence in the library.
- **🗑 Delete** deletes the current sequence from the library.
- **Clear** clears the editor and stops editing.

The status indicator shows whether a script is running, stopped or in error. See the [Pololu Maestro User's Guide](https://www.pololu.com/docs/0J40) for the script language.

### Safety

- Set speed and acceleration limits that your mechanics can handle, and use **Go Home** to return to safe positions.
- **Disable All** stops the pulses to every servo at once.
- Test movements at low speed first, make sure linkages can handle the full range, and keep clear of moving parts.

## Move by Percent with @MOVE and @POS

Two commands name a Maestro by its number (see [Maestro Numbers](#maestro-numbers)). Send them from a WCB stored
command or a Comlink button:

| Command | What it does |
|---------|--------------|
| `@MOVE<n>,<ch>,<pct>` | Moves channel `<ch>` of Maestro `<n>` to `<pct>` percent (0 to 100) of its travel. 0 is the channel's Min and 100 its Max. `@MOVE2,10,100` moves channel 10 to its Max (open). |
| `@POS<n>,<ch>,W<board>,<var>` | Puts the channel's position, as a percent, into the variable `<var>` on WCB `<board>`, the WCB that gets the answer. `@POS2,10,W1,pie3` sets `pie3` on WCB1. |

Channels count from 0, as in the channel list (CH0, CH1, ...).

### Before you start

These commands travel as WCB broadcasts. The Booster with the Maestro acts on one only when it hears it from the
WCB plugged into it, which needs two settings on that Booster:

- **An always-on WCB listener** on that WCB (see [[WCB-Tab]], Always-On Monitoring).
- **Broadcast echo to USB** on that WCB: `?BCAST,OUT,S0,ON` (WCB firmware 6.2.1 or later; the WCB saves it). The
  **Turn on broadcast echo** button under **WCB Control → Flourish triggers** on this tab sends it for you.

Without the echo, a command sent from a Comlink button or another WCB does nothing, and nothing is logged.

### What to know

- **Set your Min and Max first:** percent is only as good as your limits.
- `@MOVE` uses the channel's own speed and acceleration, and stops a running sequence on that Maestro.
- Only servo channels move. An **Output** channel (a relay, a solenoid) is never driven.
- A locked channel (`@LOCK`) does not move, and nothing else on that Maestro is stopped.
- **STOP does not stop a move already sent.** To halt a panel mid-travel, add `@LOCK<n>,<ch>` to your stop
  command, which freezes the channel where it is. The channel stays locked: start each command that moves it
  again with `@UNLOCK<n>,<ch>`, or its `@MOVE` is refused.
- `@POS` reports the position the Maestro is commanding, not a sensor reading. A channel that is off, or is not a
  servo, gives no answer. The Booster drops an answer it could not send within three quarters of a second, but
  the mesh can still deliver a sent answer late, so clear the variable before each `@POS` (below).
- If two Maestros share a number, both act.

### Checking a position from a stored command

A WCB `IF` guards only the command right after it, and it is checked when its chain starts. So a check that
fails safe takes five steps:

1. **Let the panel finish moving, then lock it** with `@LOCK`. Nothing else (a panels-closed sequence, a
   flourish, another button) can move it after that, so the position you check is still true when you act on it.
2. **Clear the variable** to a value that fails your test: 0 for "is it open", 100 for "is it closed". If no
   answer comes, the test then fails.
3. **Send `@POS`,** and wait at least one second (`;t1000`) for the answer. A locked channel is answered.
4. **Test in a separately recalled stored command,** with `;C<key>,L` (WCB 6.2 or later; `,L` keeps the recall
   on this board).
5. **Clear the variable again** right after the test.

Example: WCB1 opens Pie 3 (Maestro 2, channel 10) and raises a HoloFan only once the panel is open. Two stored
commands on WCB1:

| Key | Value |
|-----|-------|
| `holodeploy` | `@UNLOCK2,10^;t300^@MOVE2,10,100^;t1500^@LOCK2,10^;t100^;V,pie3,0^@POS2,10,W1,pie3^;t1000^;Choloraise,L` |
| `holoraise` | `IF,pie3>=90^#HLU^;V,pie3,0` |

- `holodeploy` unlocks Pie 3 (a lock left from an earlier run would refuse the open), opens it, waits 1.5 s for
  it to travel (use your panel's own travel time), locks it, clears `pie3`, asks for the position, waits a second,
  then runs `holoraise`.
- `holoraise` puts an `IF` before `#HLU`, which stands for your lift's raise command. Its last step clears `pie3`.
- If no answer comes, `pie3` stays 0 and nothing rises. Pie 3 stays open and locked until your retract command
  unlocks it.
- The mesh resends a lost message after half a second, so before a close leave at least `;t800` between the
  `@UNLOCK` and the `@MOVE`, or a lost unlock can leave the close refused and the panel open.

## WCB commands

A WCB can drive the Maestro with `;M`, `@A`, `@F`, `@LOCK` and `@UNLOCK`. They are explained, with examples, on [[Automating-with-WCB-Commands]]. `@MOVE` and `@POS` are covered above, in [Move by Percent with @MOVE and @POS](#move-by-percent-with-move-and-pos).

## Troubleshooting

**Maestro not detected.** Check the USB connection and try a different port. Check the Maestro has power. Press **Refresh** beside the **Device** list.

**Servos don't move.** Check the servo power supply. Check the channel is enabled (the **●** button) and in Servo mode. If a **Serial Mode Issue** banner is showing, press **Fix Now**. Check the channel isn't locked out: a locked channel's slider is greyed out.

**Movement is jerky.** Increase the acceleration value for smoother motion. Check for mechanical binding and that the power supply is adequate.

**A channel can't take a pattern.** It must be in **Servo** or **Servo Multiplied** mode with a valid **Min** and **Max**. Set them in the channel's settings.

**A `;M` trigger or passthrough does nothing.** Check the sequence is ticked **Sync**, synced, and that you are using the number in its badge. Check the Maestro is in **USB Dual Port** mode. Check the **WCB link baud** in WCB Control matches the WCB serial port's baud. See [[Automating-with-WCB-Commands]].

**A trigger (`@A`) does nothing.** Check **Enable stream triggers** is ticked and the status line shows a listener. If it says no always-on listener is running, use **Set up always-on**.

**A locked channel still moves.** A synced sequence started with `;M` ignores lockouts. Start it with its Trigger instead.

**The sync badge shows pending changes, MODIFIED or NEW.** Press **Sync to Device**, with the Maestro connected.

## Related pages

- [[Config-Tab]]: switch on the Maestro feature
- [[Automating-with-WCB-Commands]]: `;M`, `@A`, `@F`, `@LOCK` and `@UNLOCK`
- [[Cantina-Studio]]: music-synced servo animation
- [[USB-Devices-Tab]]: see connected devices
- [[WCB-Tab]]: wire and set up a WCB
- [[Multi-Booster-Droids]]: set up several Boosters in one droid
