# Serial Tab

The Serial tab provides a full-featured serial monitor for communicating with connected devices.

## Connecting

1. Select a device from the dropdown (or connect from [[Devices Tab]])
2. Choose the correct baud rate
3. Click **Connect**

## Baud Rate

Common baud rates:

| Rate | Common Use |
|------|------------|
| 9600 | Arduino default |
| 115200 | ESP32 default, fast communication |
| 57600 | Some bootloaders |
| 38400 | Legacy devices |

The device remembers your baud rate preference for each connected device.

## Serial Output

- Output appears in real-time as data arrives
- Timestamps show when each line was received
- Auto-scroll keeps newest data visible
- Click output area to pause auto-scroll

## Sending Commands

1. Type your command in the input field
2. Press **Enter** or click **Send**
3. Command history is saved (use Up/Down arrows)

## Controls

| Button | Action |
|--------|--------|
| **Connect/Disconnect** | Toggle serial connection |
| **Clear** | Clear the output window |
| **Copy** | Copy output to clipboard |
| **Pause** | Pause output updates |

## Line Endings

Configure what gets appended to your commands:

- **None** - Send exactly what you type
- **Newline (\\n)** - Most common
- **Carriage Return (\\r)** - Some devices need this
- **Both (\\r\\n)** - Windows-style

## Tips

- Use command history (Up arrow) to repeat commands
- Clear output periodically for better performance with high-volume data
- Disconnect before flashing firmware
- Check baud rate if you see garbled text
