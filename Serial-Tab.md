# Serial Tab

## What it does

The Serial tab is a serial monitor for the USB devices plugged into the Signal Booster. Pick a device and a baud rate, click **Connect**, and you see what the device sends and can type commands to it. Use it to test a board after flashing it (see [[Firmware-Tab]]) or to check a baud rate.

<!-- screenshot:serial-monitor - Serial tab showing device selection with saved baud label, output window with sent and received lines, and Connected badge -->

![Serial monitor showing device dropdown, baud rate selector, output terminal with timestamped lines, and green Connected badge](images/serial-monitor.png)

## Connect

1. Choose your device under **Device**.
2. Check the **Baud Rate**: 9600, 19200, 38400, 57600 or 115200 (115200 is the default).
3. Click **Connect**.

The button becomes a red **Disconnect**. A badge above the output shows the state: **Connected** (green), **Disconnected** (grey) or **Error** (red). Connecting also closes the WCB tab's live connection. A device that a VirtualHere client is using shows **(in use remotely)** in the list.

### Saved baud rate

The Booster remembers the baud rate you last connected at for each device, by the USB port it is plugged into. The device list shows it after the name, for example `Arduino Uno (/dev/ttyUSB0) - 115200 baud` (a device you have not renamed shows its USB port in the name too), and choosing that device sets **Baud Rate** to match. You can still change it before you connect. A board moved to another port may need its rate set again.

### Ports an always-on WCB listener owns

A port that an always-on WCB listener holds cannot also be opened here: two readers on one port corrupt each other's data. If you choose one and click **Connect**, a dialog explains that the port is monitored by an always-on WCB listener and offers **Open in WCB tab**, which takes you to the [[WCB-Tab]] with that board selected. Always-on listeners are set up in Config → Features → WCB Boards (see [[Config-Tab]]).

### Arduino boards reset when you connect

Connecting opens the port fresh, which toggles DTR. An Arduino-type board treats that as a new connection and restarts, so you will see its start-up output (or a short burst of garbage) straight away. That is normal.

### When the WCB Wizard has the port

While the [[WCB-Wizard]] is connected to a board it has exclusive control of the port. If you type a command to that port in the Serial tab, the Booster answers "Write refused: the WCB Wizard has exclusive control of this port. Disconnect the Wizard to send commands." and does not send it.

## Read the output

- Lines arrive as the device sends them. Your own commands are shown with a `> ` prefix, in blue; received data has no prefix.
- Commands that arrive through Comlink are shown with a green `⚡ ` prefix (see [[Comlink-Tab]]).
- Warnings, such as lost or corrupted data, appear in amber.
- The window keeps the newest 500 lines.

### Timestamps

Tick **Timestamps** to show the time before each line, like `[10:32:14.123]`. It is on by default and your choice is remembered in your browser. The times come from the Booster, not from your computer, so they show when the Booster received the line. If the Booster's clock and your computer's clock differ by more than 5 seconds, an amber badge appears, for example "device clock 2h behind — times shown are device time".

### Auto-scroll and size

**Auto-scroll** (ticked by default) keeps the newest line in view, but only while you are already at the bottom: scroll up to read something and the window holds still. Drag the handle at the bottom edge of the output up or down to resize it; the height is remembered in your browser.

### Copy and Clear

**Copy** copies the whole output to your clipboard. **Clear** empties the window.

## Send commands

1. Type the command in the box under the output.
2. Press **Enter** or click **Send**.
3. Press **Up** and **Down** to step through the last 50 commands you sent.

## Connection behaviour

A connection you open here is temporary. If it drops, the Booster tries up to 3 times to reconnect before giving up, and `Serial connection closed` appears in the output when it ends. Always-on connections work differently (they reconnect indefinitely) and are managed in Config, not here.

Disconnect before flashing a board. The Firmware tab disconnects the Serial tab for you when you start a flash.

## Troubleshooting

### Garbled text

The baud rate does not match the device's. Try another rate from the list.

### A burst of characters after connecting to an Arduino

That is the board restarting; see above.

### "This port is monitored by an always-on WCB listener"

Use **Open in WCB tab**, or turn off always-on for that board in Config → Features → WCB Boards and restart the Booster. The listener keeps the port until the restart: the row says **Stops after a restart**, and **Reboot now** is in the card.

### Writes are refused

The WCB Wizard is connected to that board. Disconnect it in the Wizard, then send again.

## Related pages

- [[USB-Devices-Tab]] - See and rename connected devices
- [[Firmware-Tab]] - Flash a board (the Serial tab disconnects for you)
- [[WCB-Tab]] - Monitor a WCB with an always-on listener
- [[WCB-Wizard]] - Holds a board's port while it is connected
- [[Comlink-Tab]] - Where the ⚡ commands come from
- [[Config-Tab]] - Set up always-on WCB listeners
- [[Troubleshooting]] - Serial monitor issues
