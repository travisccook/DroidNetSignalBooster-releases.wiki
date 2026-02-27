# Maestro Tab

The Maestro tab provides control for Pololu Maestro servo controllers, commonly used in animatronics and robotics projects.

> **Note:** This tab is an optional feature. Enable it in [[Config-Tab]] → Feature Management.

<!-- screenshot:maestro-overview - Connected Maestro showing all servo channels with position sliders, speed/accel controls -->

![Maestro servo controller with 6 channels, position sliders, and control buttons](images/maestro-overview.png)

## Overview

Pololu Maestro servo controllers allow precise control of multiple servos. This tab provides:

- Real-time servo position control via WebSocket
- Sequence recording and playback
- Sequence library with save/load functionality
- Script compilation and device synchronization
- Sync budget tracking to monitor EEPROM usage before uploading
- Optimized bytecode encoding for smaller sequence scripts
- MCC file import/export (Pololu Maestro Control Center compatibility)
- Channel configuration

## Supported Controllers

- Micro Maestro 6-Channel
- Mini Maestro 12-Channel
- Mini Maestro 18-Channel
- Mini Maestro 24-Channel

## Connecting a Maestro

1. Connect the Maestro via USB
2. Select it from the device dropdown (auto-connects on selection)
3. Use **Disconnect** button when done

The device info bar shows:

- **Model** - Detected Maestro model
- **Firmware** - Controller firmware version
- **Serial** - Device serial number
- **Sync Status** - Shows if library is synced to device

### Serial Mode Alert

If the Maestro is in "UART" serial mode instead of "USB Dual Port" mode, an alert appears with a **Fix Now** button that attempts to configure the correct mode automatically.

## Servo Control

### Channel List

Each servo channel shows:

| Column       | Description                                                    |
| ------------ | -------------------------------------------------------------- |
| **CH**       | Channel number                                                 |
| **Name**     | Custom name (double-click to edit)                             |
| **Position** | Slider for servo position (real-time WebSocket control)        |
| **Value**    | Read-only numeric position display                             |
| **Speed**    | Movement speed limit                                           |
| **Accel**    | Acceleration limit                                             |
| **Actions**  | Center (C), Enable/Disable toggle, Expand config, Hide channel |

### Moving Servos

- **Slider** - Drag to move servo smoothly (50Hz rate-limited updates)
- **Speed** - Set maximum movement speed (0 = unlimited)
- **Accel** - Set acceleration (0 = unlimited)

### Channel Configuration (Expanded View)

Click the expand icon on a channel to access advanced settings:

| Setting         | Description                             |
| --------------- | --------------------------------------- |
| **Mode**        | Servo, Input, or Output mode            |
| **Min/Max**     | Position limits in microseconds         |
| **Home Mode**   | Behavior on startup (Off, Ignore, Goto) |
| **Home**        | Home position value                     |
| **Neutral**     | Center/neutral position                 |
| **Range**       | Motion range setting                    |
| **Speed Limit** | Maximum speed setting                   |
| **Accel Limit** | Maximum acceleration setting            |

Click **Apply All Changes** to save configuration changes to the device.

### Channel Filtering

Filter which channels are shown:

- **All** - Show all channels
- **Active** - Show only channels with servos connected
- **Named** - Show only channels you've named

Hidden channel preferences are saved per device serial number.

### Quick Actions

- **Go Home** - Move all servos to home positions
- **Center All** - Move all servos to center position
- **Disable All** - Turn off all servo outputs
- **Reset to Factory** - Reset all channel configurations to defaults

## Sequence Recorder

Record and playback servo movements:

### Recording

1. Position your servos as desired
2. Click **Record Frame** to capture all channel positions
3. Repeat for each position in your sequence
4. Adjust timing with **Default Delay** between frames

### Playback

- **Play** - Start playing the sequence
- **Stop** - Stop playback
- **Loop Playback** - Toggle continuous loop mode

### Editing Frames

1. Click a frame to select it
2. **Update Delay** - Change time before this frame
3. **Use Current Positions** - Update frame with current servo positions
4. **Delete** - Remove the frame
5. **Done** - Finish editing

### Managing Sequences

- **Clear All** - Remove all recorded frames
- **Export Script** - Download as Maestro script file (.txt)
- **View All as Script** - Preview generated script code

## Sequence Library

<!-- screenshot:maestro-sequence-library - Script editor with example code and Sequence Library panel with Sync to Device button -->

![Script editor and Sequence Library with sync controls](images/maestro-sequence-library.png)

Save and organize your recorded sequences:

### Saving Sequences

1. Record a sequence using the recorder
2. Click **Save to Library**
3. Enter a descriptive name
4. Sequence is saved and can be loaded later

If a sequence with the same name exists, you'll be prompted to **Update** the existing one or **Save as Copy**.

### Loading Sequences

1. Click a sequence name in the Library panel
2. Click **Load** to replace the current recorder contents
3. Or use **Delete** to remove it from the library

### Sync to Device

The **Sync to Device** button compiles all library sequences into Maestro bytecode and uploads them to the device's internal memory. After syncing:

- A **Subroutine Map** shows the index number for each sequence
- Use **Test** to run individual subroutines on the device
- Sequences can be triggered by external scripts using their subroutine number

### Sync Budget

<!-- screenshot:maestro-sync-budget - Sync budget bar showing used vs remaining EEPROM space with per-sequence size breakdown -->

The Maestro has 8 KB of EEPROM for storing compiled scripts. The sync budget display shows how much of that space your synced sequences will use before you upload:

- **Per-sequence sizes** - Estimated bytecode size for each sequence in the library
- **Total / remaining** - Combined size of all synced sequences and how much space is left
- **Progress bar** - Visual indicator of EEPROM usage

This helps you decide which sequences to include and whether you need to trim or optimize before syncing.

### OPT Badge

Sequences that use the optimized bytecode encoder display an **OPT** badge in the library list. The optimized encoder uses pattern decoders to produce smaller bytecode, letting you fit more sequences within the 8 KB EEPROM budget. Standard sequences without optimization have no badge.

<!-- screenshot:maestro-library-sequences - Sequence Library showing multiple saved sequences with OPT badges, Run/Edit buttons, and sync status -->

![Sequence Library with saved sequences showing frame counts, OPT badges, and durations](images/maestro-library-sequences.png)

## MCC Import/Export

Import and export files compatible with Pololu Maestro Control Center:

### Import MCC File

1. Click **Import MCC**
2. Select a `.mcc` or `.mcf` file from your computer
3. Review import warnings (if any)
4. Sequences and scripts are added to your library

### Export MCC File

1. Click **Export MCC**
2. A `.mcc` file is downloaded containing all sequences and settings
3. This file can be opened in Pololu's Maestro Control Center software

## Script Editor

<!-- screenshot:maestro-script-editor - Script Editor with Run/Stop buttons, progress feedback, and compiled bytecode size display -->

![Script Editor with Maestro script code and execution controls](images/maestro-script-editor.png)

Write and edit Maestro scripts for complex behaviors with a full-featured code editor.

### Editor Features

- **Syntax highlighting** — Keywords, commands, numbers, comments, and labels are color-coded using the Dracula theme
- **Line numbers** — Visible in the left gutter for easy reference
- **Autocomplete** — Start typing a command (2+ characters) to see suggestions, or press **Ctrl+Space** to trigger manually. Autocomplete includes all Maestro keywords plus any subroutines and labels defined in your script.
- **Live error checking** — As you type, the editor compiles your script in the background and shows errors inline with red underlines and error messages beneath the offending line, before you ever hit Run

### Running a Script

1. Write or edit your script in the editor
2. Click **Run**
3. The script is compiled first to check for errors (pre-flight check)
4. A confirmation dialog shows the compiled bytecode size and warns that uploading will overwrite the device EEPROM
5. If you have synced library sequences on the device, the dialog notes that those will be replaced
6. Confirm to compile, upload, and start the script on the device
7. Progress feedback shows in the button ("Compiling...") and a toast notification confirms success

If compilation fails, error messages appear inline in the editor and in the status area below.

### Script Status

The status indicator shows:

- **Script running** - Green indicator when a script is executing
- **Stopped** - No script running
- **Error** - Script execution error with message

### Script Controls

- **Run** - Compile, upload, and run the script on the device
- **Stop** - Halt the running script

> **Note:** Running a script from the editor overwrites whatever is currently stored in the device EEPROM. If you previously synced library sequences, you will need to re-sync them afterward.

See the [Pololu Maestro User's Guide](https://www.pololu.com/docs/0J40) for script language documentation.

## Safety Considerations

### Servo Limits

- Set appropriate speed and acceleration limits to prevent mechanical damage
- Use the **Go Home** function to return to safe positions
- **Disable All** cuts power to servos immediately

### Power Requirements

- Servos require significant power - use appropriate power supplies
- Don't power servos from the Maestro's USB connection
- Check that your power supply can handle all servos moving simultaneously

### Testing

- Test movements slowly first (low speed setting)
- Ensure mechanical linkages can handle full range of motion
- Keep clear of moving parts during testing

## Troubleshooting

### Maestro Not Detected

- Check USB connection
- Try a different USB port
- Verify Maestro has power (LED should be on)
- Ensure USB drivers are working

### Servos Not Moving

- Check servo power supply
- Verify channel is not disabled
- Check servo connections to Maestro
- Check Serial Mode (use Fix Now if needed)

### Jerky Movement

- Increase acceleration value for smoother motion
- Check for mechanical binding
- Verify adequate power supply

### Script Errors

- Check the inline error annotations in the editor — errors appear as you type with red underlines and messages
- If errors only appear after clicking **Run**, check the status area and toast notifications
- Consult Pololu documentation for script language

### EEPROM Full

- Check the sync budget display to see how much space your sequences use
- Remove or shorten sequences to free space
- Sequences with the **OPT** badge already use optimized encoding for smaller size

### Sync Issues

- If "Out of Sync" shows, click **Sync to Device** to update
- Ensure Maestro is connected before syncing
- Check that library contains valid sequences

## Related Pages

- [[Config-Tab]] - Enable Maestro feature
- [[USB-Devices-Tab]] - View connected devices
