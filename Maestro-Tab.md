# Maestro Tab

The Maestro tab provides direct control for Pololu Maestro servo controllers, commonly used in animatronics and droid builds. It also hosts the unified **Animation Editor** for building keyframe animations, and links to **Cantina Studio** for music-synced servo animation.

> **Note:** This tab is an optional feature. Enable it in [[Config-Tab]] → Feature Management.

<!-- screenshot:maestro-overview - Connected Mini Maestro showing the Servo Control table (CH0-CH5), position sliders, speed/accel, and the device info bar -->
![Maestro servo controller showing channels CH0-CH5 with position sliders and control buttons](images/maestro-overview.png)

## Overview

The Maestro tab is split into a few cards:

- **Maestro Device** — select and connect a controller, and launch Cantina Studio
- **Servo Control** — live per-channel position, speed, and acceleration control
- **Animation Editor** — record or generate keyframe animations on a shared timeline
- **Script Editor** — write or review the generated Maestro script
- **Sequence Library** — save, reorder, and sync animations to the controller

> **Note:** The Maestro tab is for simple keyframe animation (frames plus delays).
> For music-synced, beat-aligned servo animation, use [[Cantina-Studio]] instead — open
> it with the **Studio** button in the Maestro Device card header. The two are
> separate tools; this page does not cover Cantina Studio.

## Supported Controllers

- Micro Maestro 6
- Mini Maestro 12
- Mini Maestro 18
- Mini Maestro 24

## Connecting a Maestro

1. Connect the Maestro via USB.
2. Select it from the **Device** dropdown — it auto-connects on selection.
3. Use the **Disconnect** button when you are done.

The device info bar shows:

- **Model** — detected Maestro model
- **Firmware** — controller firmware version
- **Serial** — device serial number
- **Sync Status** — whether the library has been synced to the device

### Serial Mode Alert

A Maestro must be in **USB Dual Port** serial mode for this tab to control it. If the
device is in another mode (for example UART), a warning banner appears with a **Fix Now**
button that reconfigures the serial mode for you. After the change you may see a
**Power Cycle Required** banner — unplug the Maestro, wait 5 seconds, plug it back in,
then click **Done - Reconnect**.

### Config Export / Import

When connected, an actions row lets you back up and restore the controller setup:

- **Export** — download the device settings and sequence library to a file
- **Import** — load settings from a previously exported file (`.json`, `.txt`, or `.xml`)
- **Reset to Defaults** — reset all channel settings to factory defaults

> **Note:** Earlier versions had separate **Import MCC** / **Export MCC** buttons.
> Those buttons have been replaced by the single **Export** / **Import** pair above.

## Servo Control

### Channel List

Channels are numbered starting at **CH0** to match the Maestro's physical channel
numbers. Each row shows:

| Column | Description |
|--------|-------------|
| **CH** | Channel number (0-based: CH0, CH1, ...) |
| **Name** | Custom name (double-click to edit) |
| **Position** | Slider for the servo position (real-time control) |
| **Value** | Read-only numeric position |
| **Speed** | Movement speed limit |
| **Accel** | Acceleration limit |
| **Actions** | Center, Enable/Disable, expand settings, hide channel |

### Moving Servos

- **Slider** — drag to move the servo smoothly (rate-limited for smooth motion)
- **Speed** — maximum movement speed (0 = unlimited)
- **Accel** — acceleration limit (0 = unlimited)

Channels set to **Output** mode show a HIGH/LOW toggle instead of a position slider.

### Channel Configuration (Expanded View)

Use **Expand All** / **Collapse All**, or the expand icon on a single channel, to access
advanced settings:

| Setting | Description |
|---------|-------------|
| **Mode** | Servo, Servo Multiplied, Input, or Output |
| **Min / Max** | Position limits in microseconds |
| **Home Mode** | Behavior on startup (Off, Ignore, Goto) |
| **Home** | Home position value |
| **Neutral** | Center/neutral position |
| **Range** | Motion range for 8-bit commands |
| **Speed Limit** | Maximum speed |
| **Accel Limit** | Maximum acceleration |

Pending changes are batched. Click **Apply All Changes** to write them to the device.

### Channel Filtering

The **Show:** dropdown filters the table:

- **All Channels** — show every channel
- **Active Only** — show only channels with a servo connected
- **Named Only** — show only channels you have named

Hidden-channel preferences are remembered per device serial number.

### Quick Actions

- **Go Home** — move all servos to their home positions
- **Center All** — move all servos to center
- **Disable All** — turn off all servo outputs

## Animation Editor

The Animation Editor builds keyframe animations on a single shared timeline. A mode
toggle in the card header switches between two surfaces:

- **Record** — capture and hand-edit keyframes
- **✨ Generate** — create motion from a pattern, preview it, then commit

Both surfaces share the same graphical timeline below, so generated motion drops straight
into the sequence you are editing.

### Graphical Timeline

The timeline draws one **sparkline lane per channel** above a numbered marker row. Both
share a single horizontal axis that represents **cumulative delay**, so the spacing
between markers reflects the actual timing of your animation (a longer gap = a longer
delay). Servo channels plot their target position; Output channels plot a 0/1 square wave
held across each gap; Input channels are skipped.

You can edit directly on the timeline:

- **Drag a point (vertex)** up or down to change a servo's position in that frame
- **Drag a frame marker** left or right to change the delay before it (its `ms` label updates)
- **Use the reorder arrows** on the selected marker to swap a frame earlier or later
- **Drag the playhead** to scrub through the sequence
- **Click an Output segment** to toggle it HIGH or LOW

Below the timeline, a collapsible **Frame list & details** section lists every frame in
text form.

<!-- screenshot:maestro-animation-editor-record - Animation Editor in Record mode with the toolbar, sequence meta row, sparkline timeline, frame markers with gap-ms labels, and a selected frame's editor panel open -->
![Animation Editor in Record mode showing the sparkline timeline, frame markers, and frame editor](images/maestro-animation-editor-record.png)

### Record Mode

The Record toolbar captures the live servo pose into the timeline:

- **● Record Frame** — capture the current pose as a new keyframe at the end
- **+ At playhead** — capture the current pose and insert it at the playhead
- **▶ Play / ■ Stop** — play the whole sequence on the servos, or stop it
- **↺ Undo / ↻ Redo** — step backward or forward through your edits
- **● Live** — when on, dragging points on the timeline moves the real servos as you edit

Below the toolbar, the sequence meta row holds the **Sequence name**, the **Default delay**
(milliseconds applied to each newly recorded frame), a **Loop** checkbox, the edit-status
indicator, and the save buttons.

#### Editing a Selected Frame

Click a frame marker to open the frame editor:

- **Delay before / after (ms)** — set the gap on either side of the frame (same as dragging the marker)
- **Use current pose** — replace the frame's positions with the current servo pose
- **⧉ Duplicate** — copy the frame right after itself
- **⧉→ To end** — copy the frame to the end of the sequence
- **Done** — close the frame editor

Each frame can be deleted from the Frame list section.

### Generate Mode

Generate mode builds motion from a pattern and previews it as a dashed ghost on the
timeline before you commit.

1. **Choose servos** — the **Servos** row lists eligible channels. Use **Select all** or
   **Clear**, or toggle individual channels.
2. **Pick a pattern** from the gallery (see below).
3. **Set the timing controls** in the sidebar:
   - **Length** — total duration in seconds
   - **Speed** — how fast the motion steps (1 = slow, 5 = fast)
   - **Movement range** — how much of each servo's travel the motion uses (30–100%)
4. **Adjust pattern options** — each pattern exposes its own options (for example a
   Direction, Hold Time, or Wave Size) with a short description.
5. **Commit the preview** to the timeline:
   - **Replace** — replace the whole timeline with the preview
   - **Insert at playhead** — insert the preview frames at the playhead
   - **Append** — add the preview frames to the end

You can also type an **Animation name** and click **Save to library** to save the
generated motion directly, without committing it to the working timeline first.

<!-- screenshot:maestro-generate-gallery - Generate mode with several servos selected, the pattern gallery (Together category), timing sliders, pattern options, and the dashed PREVIEW ghost on the timeline -->
![Generate mode showing the pattern gallery, timing sliders, pattern options, and a dashed preview ghost on the timeline](images/maestro-generate-gallery.png)

> **Note:** A channel is eligible for Generate only if it is in **Servo** or **Servo Multiplied**
> mode with a valid **Min/Max** range set in Servo Control. Channels in Input or Output mode,
> or without a range, are not animated by Generate. If a selected channel can't be animated,
> the editor tells you which channels need configuring.

#### Pattern Gallery

The gallery offers **18 patterns** grouped into four categories. Each tile shows an icon,
a name, and a tooltip describing the motion.

| Category | Patterns |
|----------|----------|
| **Sequential** | Buildup, Cascade, Chase, Crest Wave |
| **Together** | Wave, Breathe, Burst, Swell, Heartbeat, Flutter |
| **Offset** | Staggered Wave, Staggered Breathe, Alternating |
| **Organic** | Bounce, Scatter, Twitch, Random Walk, Focus |

A few examples of what the patterns do:

- **Buildup** — channels open one at a time until all are open, then close
- **Cascade** — like Buildup, but closes one at a time too
- **Burst** — all pop open at once, hold, then all close
- **Wave** — a smooth sine wave; all panels rise and fall together
- **Breathe** — a gentle, continuous sine oscillation
- **Heartbeat** — a pulse-pulse-rest "lub-DUB" rhythm
- **Staggered Wave** — a rolling wave with a per-panel offset
- **Bounce** — an elastic snap: open, overshoot, rebound, settle
- **Scatter** — chaotic, with each panel on its own rhythm

### Undo / Redo

Every edit to the working sequence — recording, dragging, retiming, reordering,
duplicating, deleting, and committing a generated preview — can be undone. Use the
**Undo** / **Redo** buttons, or:

| Shortcut | Action |
|----------|--------|
| **Cmd/Ctrl + Z** | Undo |
| **Cmd/Ctrl + Shift + Z** or **Cmd/Ctrl + Y** | Redo |
| **Cmd/Ctrl + D** | Duplicate the selected frame |

> **Note:** Undo history is per-sequence. Loading a different sequence, or clicking
> **New** to start fresh, resets the history (so starting a new sequence cannot be undone).

### Saving Animations

The sequence meta row shows whether you are working on a saved or unsaved animation:

- **New sequence** — the timeline is not yet tied to a library entry
- **Editing: <name>** — you are editing a sequence loaded from the library

The save buttons behave as follows:

- **+ New** — clear the timeline and start a fresh, unsaved sequence
- **💾 Save** — smart save: updates the loaded sequence in place, or creates it if it is new
- **Save as new** — always create a brand-new library entry (never overwrites the original)

## Sequence Library

<!-- screenshot:maestro-sequence-library - Sequence Library with several saved sequences, the inline reorder arrows and drag handle, the info banner, and the Sync to Device button -->
![Sequence Library with saved sequences, inline reorder controls, and the Sync to Device button](images/maestro-sequence-library.png)

The library is the source of truth for your animations. Sequences are stored per device
and synced to the controller when ready.

### Reordering

Reorder sequences directly in the list by dragging the handle or using the ▲ / ▼ arrows.
The order is saved automatically. **Order determines the subroutine index (0, 1, 2, ...)**
used when the library is synced to the device.

### Sync to Device

The **Sync to Device** button compiles the library into Maestro bytecode and uploads it to
the controller's internal memory. After syncing, each synced sequence carries a status
badge (✓ synced, MODIFIED, or NEW).

> **Note:** The device assigns subroutine numbers only to sequences that are flagged for
> sync, counting them in order. The displayed index is the number to use when triggering a
> sequence from an external script or trigger.

### Other Library Actions

- **+ New Sequence** — create an empty sequence
- **View All as Script** — preview the full compiled script for the whole library

## Triggering and Command Passthrough Over WCB

If your droid uses a WCB (Wireless Communication Board) to relay commands, the booster can
pass commands through to a Maestro running in **USB Dual Port** serial mode:

- **`;M` sequence triggers** — trigger a synced Maestro sequence remotely with a `;M` command
  of the form `;M<id><seq>` (for example `;M10` runs subroutine 0 on Maestro 1).
- **Command passthrough** — an external controller (such as NaviCore) can send the full set of
  Pololu servo commands — Set Target, Set Speed, Set Acceleration, Set PWM, Go Home, and script
  start / restart / stop — to the Maestro over the WCB link. The booster relays each one, and
  the most recent command received takes control of the servos.

Both are forwarded over the WCB's serial port to the Maestro, so the Maestro must be in
**USB Dual Port** mode (see [Serial Mode Alert](#serial-mode-alert)).

### WCB link baud

The rate the booster reads the Maestro's serial port must match the baud of the WCB serial
port (**S-port**) wired to the Maestro. If they differ, triggers and passthrough fail
silently — the command is accepted but the Maestro receives garbled bytes and never moves.

Set this with the **WCB link baud** control on the Maestro tab, which appears once a Maestro
is connected. Common values are **57600** and **115200** — match it to whatever your WCB
S-port is configured for. You can check or set the WCB S-port on the WCB itself with a command
such as `?MAESTRO,M1:W1S1:57600`.

See [[WCB-Tab]] for WCB setup and command details.

## Script Editor

<!-- screenshot:maestro-script-editor - Script Editor showing generated Maestro script with syntax highlighting, line numbers, and Run/Stop controls plus Save/Delete/Clear buttons -->
![Script Editor showing Maestro script code and execution controls](images/maestro-script-editor.png)

The Script Editor is a full code editor that shows the generated Maestro script for the
sequence you are editing. You can review or hand-edit the script here, with editing aids
that make longer scripts easier to read and write:

- **Syntax highlighting** — keywords (`begin`, `repeat`, `if`, `sub`, `return`, …), built-in
  commands (`servo`, `speed`, `acceleration`, `delay`, stack operations, …), numbers, labels,
  operators, and comments are color-coded.
- **Line numbers** — shown down the left gutter so error messages and the script reference line
  up with what you see.
- **Code folding** — block structures (`begin … repeat`, `sub … return`, `if … endif`) can be
  collapsed and expanded from the fold markers in the gutter to focus on one section at a time.
- **Live compile-error annotations** — while a Maestro is connected, the script is checked as you
  type. Lines the compiler rejects are underlined in red with the error message shown inline
  beneath the line, and the same errors are summarized in the panel below the editor. The
  annotations clear automatically once the script compiles cleanly.
- **Autocomplete** — start typing a keyword, built-in command, subroutine, or label (or press
  **Ctrl+Space**) to get suggestions, including subroutine and label names defined in your own
  script.

### Controls

- **Run** — run the current sequence on the device
- **Stop** — stop a running script
- **💾 Save** — save changes to the current sequence in the library
- **🗑 Delete** — delete the current sequence from the library
- **Clear** — clear the editor and stop editing

The status indicator shows **Script running**, **Stopped**, or an **Error** with a message.

See the [Pololu Maestro User's Guide](https://www.pololu.com/docs/0J40) for the script
language reference.

## Safety Considerations

### Servo Limits

- Set appropriate speed and acceleration limits to prevent mechanical damage.
- Use **Go Home** to return to safe positions.
- **Disable All** cuts power to servos immediately.

### Power Requirements

- Servos can draw significant current — use an adequate external power supply.
- Do not power servos from the Maestro's USB connection.
- Make sure your supply can handle all servos moving at once.

### Testing

- Test movements at low speed first.
- Make sure mechanical linkages can handle the full range of motion.
- Keep clear of moving parts during testing.

## Troubleshooting

### Maestro Not Detected

- Check the USB connection and try a different port.
- Verify the Maestro has power (its LED should be on).
- Refresh the device list with **Refresh**.

### Servos Not Moving

- Check the servo power supply.
- Verify the channel is not disabled and is in Servo mode.
- Check the serial mode — use **Fix Now** if the Serial Mode Alert appears.

### Jerky Movement

- Increase the acceleration value for smoother motion.
- Check for mechanical binding.
- Verify the power supply is adequate.

### Generated Channels Can't Be Animated

- A channel must be in **Servo** or **Servo Multiplied** mode with a valid **Min/Max** range
  to appear as eligible in Generate. Set the range in **Servo Control** → expanded channel view.

### `;M` Trigger or Passthrough Does Nothing

- Confirm the sequence is synced to the device and you are using the correct subroutine index.
- Confirm the Maestro is in **USB Dual Port** serial mode (triggers and passthrough only work
  in that mode).
- Confirm the **WCB link baud** control on the Maestro tab matches your WCB S-port baud. If
  they differ, triggers and passthrough are silently garbled (see [WCB link baud](#wcb-link-baud)).

### Sync Issues

- If the sync badge shows MODIFIED or NEW, click **Sync to Device** to update the controller.
- Ensure the Maestro is connected before syncing.

## Related Pages

- [[Config-Tab]] — enable the Maestro feature
- [[Cantina-Studio]] — music-synced servo animation
- [[USB-Devices-Tab]] — view connected devices
- [[WCB-Tab]] — relay `;M` triggers over a WCB
