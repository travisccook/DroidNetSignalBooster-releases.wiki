# Comlink Tab

The Comlink tab monitors incoming UDP remote commands and shows live statistics and command history. It is commonly used by R2-D2 droid builders running remote control applications on the Comlink app.

> **Note:** This tab is an optional feature. Enable it in [[Config-Tab]] → Feature Management → **Comlink Remote Control**.

<!-- screenshot:comlink-tab-overview - Comlink tab showing Connection Status, Statistics card, and Command History table with fabricated R2-style commands -->
![Comlink tab showing Connection Status card, Statistics card, and Command History table](images/comlink-tab-overview.png)

## What you need

- A Signal Booster (see [[What-You-Need]]).
- A phone or computer on the Booster's WiFi network: an iPhone or iPad running the [Droidnet Comlink app](https://apps.apple.com/us/app/droidnet-comlink/id6748568266), or any phone or computer with a browser, using Comlink View.
- A place for the commands to go: usually a WCB plugged into the Booster by USB. In **Config** you can send them to another USB serial device or a GPIO pin instead.

![What you need for Comlink: a phone or computer, the Booster and a WCB](images/diagram-need-comlink.png)

- **Phone or computer:** this page.
- **Signal Booster:** see [[What-You-Need]].
- **WCB:** see [[WCB-Tab]].

**Already have WCBs?** Plug one into the Booster by USB and Comlink sends it the commands. It passes them on unchanged.

## Overview

Comlink is a UDP-based remote command system. External applications discover your Signal Booster on the local network and send commands to it; the Signal Booster forwards those commands to a connected USB serial device (or a GPIO pin). Every command is logged so you can see exactly what your droid is receiving.

Common uses:

- R2 builders running the Comlink remote control app
- Receiving commands from custom control software
- Integrating with automation systems

> **UDP is fire-and-forget.** Commands are delivered once with a brief acknowledgement (no reply data). If you need to read back a response from the target device, use the HTTP API path instead — see [[WCB-Tab]] for the WCB command path.

## Connection Status

The Connection Status card shows the current state of the Comlink service:

| Field | Description |
|-------|-------------|
| **Service status badge** | Running or Stopped |
| **Command Port** | UDP port that receives commands (default: **8080**) |
| **Discovery Port** | UDP port used for device discovery broadcasts (default: **8081**) |
| **Device Name** | This device's hostname on the network |
| **IP Address** | Current IP address |
| **Commands Received** | Total commands logged in the history file |

## Statistics

The Statistics card provides a quick summary computed from the full command history (not just the filtered view):

| Metric | Description |
|--------|-------------|
| **Total** | All commands ever logged |
| **Today** | Commands received since midnight |
| **Unique** | Distinct command strings seen |
| **Last Command** | Timestamp of the most recent command |
| **Top Commands** | The 10 most frequently received commands with counts |

## Command History

The Command History table shows up to 100 of the most recent commands, newest first.

### Time-Range Filter

Use the filter dropdown in the card header to narrow the view:

| Option | Shows |
|--------|-------|
| **All** | Every command in the history file |
| **Last Hour** | Commands from the past 60 minutes |
| **Last 24h** | Commands from the past 24 hours |
| **Last Week** | Commands from the past 7 days |

### Controls

- **Refresh** — Reload the history from the device without changing the filter.
- **Clear** — Permanently delete all stored command history. This cannot be undone.

### History Columns

| Column | Description |
|--------|-------------|
| **Time** | When the command arrived |
| **Source** | Where the command originated (e.g., `comlink_service` for UDP commands, `web_interface` for commands sent from the web UI) |
| **Command** | The command string that was received |
| **Target** | Where it was forwarded (`usb` or `gpio`) |
| **Status** | `success` or `error` |

### History Self-Heal

If the history file is ever corrupt (for example, due to a power loss mid-write), the Signal Booster automatically detects this, renames the corrupt file to `comlink_history.json.corrupt.<timestamp>` for diagnostics, and starts a fresh history. The Comlink tab recovers without any manual intervention.

## How Comlink Works

1. The Signal Booster broadcasts a UDP discovery announcement to the local network every 5 seconds on the Discovery Port.
2. Comlink clients listen for the `DROIDNET_ANNOUNCE` broadcast and record the device's name, IP, and capabilities.
3. The client sends commands as UDP packets to the Command Port on the Signal Booster's IP.
4. The Signal Booster forwards each command to the configured output (USB serial device or GPIO pin) and logs it to the Command History.

### Discovery Announcement and Victron Telemetry

The discovery broadcast includes your device name, IP address, MAC address, and capabilities. If a Victron Smart Shunt is configured and actively connected, the broadcast also carries live battery telemetry — so Comlink clients can display battery state alongside droid status without any extra setup. Telemetry is only included when data is less than 120 seconds old; if the Victron monitor is disconnected or the reading is stale, the telemetry field is omitted and the broadcast reverts to the base format.

Battery fields carried in the broadcast:

| Key | Description | Unit |
|-----|-------------|------|
| `V` | Battery voltage | Volts |
| `I` | Current (negative = discharging) | Amps |
| `SOC` | State of charge | % |
| `AH` | Amp-hours consumed | Ah |
| `TTG` | Estimated time to empty | Minutes (`null` if charging) |

## Configuration

Comlink settings live in [[Config-Tab]] → Feature Management → **Comlink Settings** (visible only when Comlink is enabled):

| Setting | Description |
|---------|-------------|
| **Output Target** | `USB Serial Device` or `GPIO Pin` |
| **USB Serial Port** | Dropdown of connected USB devices; the selection is stored by stable device ID so it survives USB port renumbering |
| **GPIO Pin** | GPIO pin number (shown only when Output Target is GPIO; default: GPIO 27 (physical pin 13)) |
| **Default Baud Rate** | Serial speed for USB output (default: **115200**); set this to match the baud rate of your target device |
| **Add CR termination** | Append a carriage return (`\r`) to each command before sending — required for WCB compatibility |

After saving settings, the Comlink service restarts automatically to apply the new configuration. If the service fails to start, the feature toggle reverts to off.

> **Tip:** If you are not seeing any serial output on your target device, the most common cause is a baud-rate mismatch. Verify that the **Default Baud Rate** in Comlink Settings matches the baud rate your device expects.

## Troubleshooting

### No Commands Appearing in History

- Verify Comlink is enabled in [[Config-Tab]] → Feature Management.
- Confirm the sending device is on the same network as the Signal Booster.
- Check that nothing is blocking UDP ports 8080 and 8081 (router firewall, VLAN isolation, etc.).
- In AP mode the Signal Booster is the network gateway; Comlink clients must be connected to **DroidNet-XXXX** (not another network).

### Commands Received But Not Forwarded

- Open [[Config-Tab]] → Comlink Settings and confirm the Output Target and USB device are correctly set.
- Check that the target device is plugged in and visible on the [[USB-Devices-Tab]].
- Verify the **Default Baud Rate** matches the target device.
- If an always-on WCB listener is active on the same port, the two will compete — use the [[WCB-Tab]] to manage listeners, or configure Comlink to target a different port.

### Commands Run Twice

If you suspect a command ran more than once, check the Command History before retrying. The Signal Booster does not auto-retry after a timeout — a command that timed out may still have executed. Sending again would run it a second time.

### History Shows Nothing After a Reset

If the history was cleared by the self-heal mechanism (see above), the corrupt file is preserved as `comlink_history.json.corrupt.<timestamp>` on the device. The tab will show an empty history and resume logging normally from that point.

## Related Pages

- [[Config-Tab]] — Enable Comlink and configure output settings
- [[Serial-Tab]] — Monitor serial output; Comlink commands appear with a ⚡ indicator
- [[WCB-Tab]] — WCB device management and always-on listener configuration
- [[Victron-Tab]] — Victron Smart Shunt setup (required for telemetry in discovery)
- [[USB-Devices-Tab]] — View and name connected USB serial devices
