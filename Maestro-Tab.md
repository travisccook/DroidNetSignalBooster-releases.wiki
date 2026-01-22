# Maestro Tab

The Maestro tab provides control for Pololu Maestro servo controllers, commonly used in animatronics and robotics projects.

> **Note:** This tab is an optional feature. Enable it in [[Config-Tab]] → Feature Management.

## Overview

Pololu Maestro servo controllers allow precise control of multiple servos. This tab provides:

- Real-time servo position control
- Sequence recording and playback
- Script editing and execution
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

### Serial Mode Alert

If the Maestro is in "UART" serial mode instead of "USB Dual Port" mode, an alert appears. You may need to configure the Maestro using the Pololu Maestro Control Center software to enable USB control.

## Servo Control

### Channel List

Each servo channel shows:

| Column | Description |
|--------|-------------|
| **CH** | Channel number |
| **Name** | Custom name (click to edit) |
| **Position** | Slider for servo position |
| **Value** | Numeric position value |
| **Speed** | Movement speed limit |
| **Accel** | Acceleration limit |
| **Actions** | Center (C), Enable/Disable toggle, Hide channel |

### Moving Servos

- **Slider** - Drag to move servo smoothly
- **Value** - Enter exact position (typically 500-2500 microseconds)
- **Speed** - Set maximum movement speed (0 = unlimited)
- **Accel** - Set acceleration (0 = unlimited)

### Channel Filtering

Filter which channels are shown:

- **All** - Show all channels
- **Active** - Show only channels with servos connected
- **Named** - Show only channels you've named

### Quick Actions

- **Go Home** - Move all servos to home positions
- **Center All** - Move all servos to center position
- **Disable All** - Turn off all servo outputs

## Sequence Recorder

Record and playback servo movements:

### Recording

1. Position your servos as desired
2. Click **Record Frame** to capture the position
3. Repeat for each position in your sequence
4. Adjust timing with **Default Delay** between frames

### Playback

- **Play** - Start playing the sequence
- **Stop** - Stop playback (implemented)
- **Loop Playback** - Toggle continuous loop mode

### Editing Frames

1. Click a frame to select it
2. **Update Delay** - Change time before this frame
3. **Use Current Positions** - Update frame with current servo positions
4. **Delete** - Remove the frame
5. **Done** - Finish editing the frame

### Managing Sequences

- **Clear All** - Remove all recorded frames
- **Export Script** - Generate Maestro script code

## Script Editor

Write and run Maestro scripts for complex behaviors.

The script editor allows you to write Maestro scripts. Scripts can be typed into the editor for future use.

> **Note:** The Run Script and Upload to Device buttons are planned features and not yet implemented. Currently, scripts can only be viewed and edited in the interface.

### Script Status

The status indicator shows:

- Script running/stopped state
- Error messages if script fails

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
- Try manually entering position values

### Jerky Movement

- Increase acceleration value for smoother motion
- Check for mechanical binding
- Verify adequate power supply

### Script Errors

- Check script syntax
- Review error messages in status area
- Consult Pololu documentation for script language

## Related Pages

- [[Config-Tab]] - Enable Maestro feature
- [[USB-Devices-Tab]] - View connected devices
