# Serial Tab

The Serial tab provides a full-featured serial monitor for communicating with connected USB devices in real-time.

<!-- screenshot:serial-monitor - Serial tab showing device selection with saved baud label, output window with sent and received lines, and Connected badge -->
![Serial monitor showing device dropdown, baud rate selector, output terminal with timestamped lines, and green Connected badge](images/serial-monitor.png)

## Connecting

1. Select your device from the **Device** dropdown
2. Verify the **Baud Rate** (see below for auto-saved behavior)
3. Click **Connect**

The button changes to **Disconnect** (red) when connected. A status badge to the right of the output heading shows the current state: **Connected** (green), **Disconnected** (grey), or **Error** (red).

### Always-On WCB Listener Guard

If you select a device that has an always-on WCB listener active on it, the Serial tab will refuse to connect and show the message:

> This device has an always-on WCB listener. Please use the WCB tab to monitor it.

This is by design. An always-on listener and a direct serial connection compete for the same data stream, causing corruption. Use the **WCB tab** to monitor and send commands to that device instead.

### Arduino Auto-Reset on Connect

When you connect to an Arduino-type device, the server performs a DTR toggle on the serial port. This is how Arduino boards detect a new connection — the board resets and sends its startup output. You will see a burst of characters (or brief garbage) immediately after connecting. This is normal and expected.

## Baud Rate

Common baud rates:

| Rate | Common Use |
|------|------------|
| 9600 | Arduino default |
| 19200 | Alternative slower rate |
| 38400 | Legacy devices |
| 57600 | Some bootloaders; WCB Maestro S-port |
| 115200 | ESP32 default, fast communication |

### Saved Baud Per Device

The last successfully used baud rate is remembered for each device. When you select a device in the dropdown, the label shows the saved rate — for example, **Arduino Uno (/dev/ttyUSB0) - 115200 baud** — and the Baud Rate dropdown automatically updates to match. You can still override it before connecting.

> **Note:** Baud rates are saved per physical USB port path (or per serial number when the board has one). If you move a device to a different USB port you may need to set the baud rate again.

## Serial Output

- Output appears in real-time as data arrives
- Each line is prefixed with a timestamp, e.g. `[10:32:14]`
- **Sent commands** are shown with a `> ` prefix in blue
- **Received data** has no prefix
- Auto-scroll keeps the newest data visible
- **Comlink commands** (received via the Comlink service) appear with a `⚡ ` prefix in green — see [[Comlink-Tab]] for details
- **Warning messages** (data loss, corruption) appear in amber when the connection detects anomalies

### Output Window

The output area is **resizable**: drag the handle at the bottom edge of the output window up or down to adjust its height. The size is saved to browser storage and restored on page reload.

## Sending Commands

1. Type your command in the input field at the bottom of the output window
2. Press **Enter** or click **Send**
3. Use the **Up** / **Down** arrow keys to navigate command history (up to 50 commands stored)

## Controls

| Button | Action |
|--------|--------|
| **Connect / Disconnect** | Toggle the serial connection |
| **Clear** | Clear the output window |
| **Copy** | Copy all output to clipboard |

## Connection Behavior

**Temporary connection:** When you connect via the Serial tab, the server opens a temporary session. If the connection drops unexpectedly, the server will attempt up to 3 reconnects before giving up. You will see `Serial connection closed` in the output when the session ends.

**Always-on connections** (configured in Config > WCB Always-On Monitoring) reconnect indefinitely with backoff — these are not managed from the Serial tab.

Disconnect before flashing firmware so esptool or avrdude can take control of the port.

## Tips

- Use command history (Up arrow) to repeat recent commands
- Clear output periodically when monitoring high-volume devices
- If you see garbled text, check that the baud rate matches your device
- If you see a brief burst of characters right after connecting to an Arduino, that is the reset/boot output — this is normal
- Check the [[WCB-Tab]] if connecting is blocked by an always-on listener

## Related Pages

- [[USB-Devices-Tab]] - View and rename connected devices
- [[Firmware-Tab]] - Flash firmware to devices (disconnect serial first)
- [[WCB-Tab]] - Monitor WCB devices with always-on listeners
- [[Comlink-Tab]] - Remote command integration (Comlink ⚡ indicator)
- [[Troubleshooting]] - Serial monitor issues
