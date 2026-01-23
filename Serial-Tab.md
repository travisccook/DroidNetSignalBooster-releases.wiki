# Serial Tab

The Serial tab provides a full-featured serial monitor for communicating with connected devices.

<!-- screenshot:serial-monitor - Serial tab showing device selection, baud rate, and output window -->
![Serial monitor interface with device selection and output window](images/serial-monitor.png)

## Connecting

1. Select a device from the dropdown (or connect from [[USB-Devices-Tab]])
2. Choose the correct baud rate
3. Click **Connect**

## Baud Rate

Common baud rates:

| Rate | Common Use |
|------|------------|
| 9600 | Arduino default |
| 19200 | Alternative slower rate |
| 38400 | Legacy devices |
| 57600 | Some bootloaders |
| 115200 | ESP32 default, fast communication |

The device remembers your baud rate preference for each connected device based on its unique serial number or USB port.

## Serial Output

- Output appears in real-time as data arrives
- Timestamps show when each line was received
- Auto-scroll keeps newest data visible (always on)
- Sent commands are prefixed with `→`
- Received data is prefixed with `←`

## Sending Commands

1. Type your command in the input field
2. Press **Enter** or click **Send**
3. Command history is saved (use Up/Down arrows to navigate, up to 50 commands)

## Controls

| Button | Action |
|--------|--------|
| **Connect/Disconnect** | Toggle serial connection |
| **Clear** | Clear the output window |
| **Copy** | Copy all output to clipboard |

## Connection Status

The connection status is indicated by the Connect/Disconnect button state.

## Tips

- Use command history (Up arrow) to repeat commands
- Clear output periodically for better performance with high-volume data
- Disconnect before flashing firmware
- Check baud rate if you see garbled text
- The baud rate is automatically saved per device for future connections

## Related Pages

- [[USB-Devices-Tab]] - View and select connected devices
- [[Firmware-Tab]] - Flash firmware to devices
- [[Troubleshooting]] - Serial monitor issues
