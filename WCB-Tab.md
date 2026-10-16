# WCB Tab

The WCB tab provides tools for sending commands, managing stored configurations, and
monitoring Wireless Communication Board (WCB) devices.

> **Note:** This tab is an optional feature. Enable it in [[Config-Tab]] → Feature Management
> → **WCB Management**.

<!-- screenshot:wcb-overview - Connected WCB showing preset buttons, always-on status, live output with data, command input -->
![WCB tab with connected device, preset command buttons, and live output showing WCB data](images/wcb-overview.png)

## What you need

- A Signal Booster (see [[What-You-Need]]): a Raspberry Pi 3, 3B, 3B+, Pi Zero 2 W or Pi 4.
- At least one WCB (Greg Hulette's Wireless Communication Board), hardware version 1.0, 2.1, 2.3, 2.4, 3.1 or 3.2, running Greg Hulette's WCB firmware 7.0.1. The [[WCB-Wizard]] installs that firmware.
- A USB cable from the Booster to the WCB. Your droid's own boards connect to the WCB's serial ports (S1 to S5).
- Optional: more WCBs on the same ESP-NOW mesh.

![What you need for the WCB tab: Booster, WCB, your droid's serial boards and optional extra WCBs](images/diagram-need-wcb.png)

- **Signal Booster:** see [[What-You-Need]].
- **WCB** and **More WCBs:** this page and the [[WCB-Wizard]].
- **Your droid's serial boards:** see [[What-You-Need]].

**Already have WCBs?** Keep them. Plug one into the Booster with USB; the others stay on the mesh. See [[Adding DroidNet to Your Droid|Adding-DroidNet-to-Your-Droid]].

## Overview

The WCB tab lets you:

- Send commands to a connected WCB device
- Use per-device editable preset buttons for common operations
- Manage stored key-value command pairs and send them to the device
- Create and restore configuration backups with delta detection and scheduling
- Monitor real-time output in the Live Output window

To flash WCB firmware or configure a new board, use the **[[WCB-Wizard]]** tab instead.

---

## Selecting a Device

The **Device Connection** card contains the **WCB Device** dropdown. Select the device you
want to work with. The connection status badge in the card header updates when a connection is
established. An inline status row below the dropdown shows the device state once connected.

Click **DISCONNECT** to release the active connection.

> **Tip:** Keep each WCB on the same USB port across reboots. WCB always-on listeners are
> identified by USB port path, so moving a device to a different port breaks the binding.
> See [Always-On Monitoring](#always-on-monitoring) below.

---

## Sending Commands

### Manual Commands

1. Type a WCB command in the input field at the bottom of the **Live Output** card.
2. Press **Enter** or click the **Send** button.
3. The response appears in the Live Output window.

### Command Builder

For commands with structured parameters, switch a command row to **Builder** (the Builder /
Text toggle) to compose it from a guided, fielded form instead of typing raw serial syntax.
The WCB tab includes a bundled library of command templates for common boards, so you can pick
the command and fill in its parameters without memorising the format. Toggle back to **Text**
at any time to view or edit the raw command before sending.

### Preset Commands

Preset buttons appear next to the device dropdown once a device is selected. The defaults are:

| Button | Command | Description |
|--------|---------|-------------|
| **BACKUP** | `?BACKUP` | Trigger a full configuration backup |
| **CONFIG** | `?CONFIG` | Show current configuration summary |
| **STATS** | `?STATS` | Device statistics |
| **MAESTRO LIST** | `?MAESTRO,LIST` | List registered Maestro routings |
| **KYBER LIST** | `?KYBER,LIST` | List Kyber crystal mappings |
| **IDENTIFY** | `?IDENTIFY` | Identify the board |
| **DON** | `?DON` | Enable debug output |
| **DOFF** | `?DOFF` | Disable debug output |

> **Note:** Presets are saved **per device**. Each WCB in your project can have its own
> customised set.

### Editing Presets

Click the pencil icon (✏) next to the preset buttons to open the **Preset Editor** modal.
From there you can rename, reorder, add, remove, and reset presets to defaults. Changes are
saved per device and load automatically when you select that device in future.

---

## Live Output

The **Live Output** card displays all incoming serial data from the connected WCB in real
time.

- **Auto-scroll** checkbox keeps the newest data visible (checked by default).
- **Copy** copies the current output to the clipboard.
- **Clear** empties the output window.
- Drag the **resize handle** at the bottom of the card to adjust the output area height.

> **Note:** Lines starting with `***` are displayed as colour-coded comments.

---

## Stored Commands

<!-- screenshot:wcb-stored-commands - Stored Commands table with filters, Update Delay slider, Export/Import, and Configuration Backups history -->
![Stored Commands interface with backup history and restore options](images/wcb-stored-commands.png)

The **Stored Commands** card manages a key-value table of commands that can be sent to the
device.

### Managing Commands

| Action | Description |
|--------|-------------|
| **Add** | Create a new key-value row |
| **Update All** | Send all commands to the device sequentially |
| **Clear All** | Remove all stored commands (export first to save a local copy) |

Values are editable inline. Click a value cell to edit it directly.

> **Tip:** Add a row with key `***` to insert a comment line. Comments are shown with
> distinctive colour coding and are not sent to the device.

### Filtering

Filter the table by **KEY** or **VALUE** using the column-header filter fields. A clear (×)
button appears when a filter is active.

### Delimiter Parsing

When **Delimiter parsing (^ ↔ newline)** is checked, `^` characters in values are displayed
as line breaks. This makes multi-line stored command values readable. The `^` is preserved
when sent to the device.

### Update Delay

The **Update Delay** slider (100–1000 ms, default 250 ms) sets the pause between commands
when **Update All** sends multiple entries. Increase this if your WCB drops responses from
rapid commands.

### Export and Import

- **Export** saves the current stored commands as a `.json` file.
- **Import** loads a previously exported `.json` file into the table.

Use Export/Import to back up your command set or share it with another device.

---

## Configuration Backups

The **Configuration Backups** card saves and restores the full WCB device configuration
server-side on the Signal Booster — backups are **not** stored in your browser.

### Creating a Backup

Click **Backup Now** (enabled once a device is selected). The device sends its configuration;
a backup entry appears in the table when complete. This may take 10–30 seconds.

### Backup Settings

Click the gear icon in the card header to open **Backup Settings**:

| Setting | Range | Default | Description |
|---------|-------|---------|-------------|
| Enable automatic backups | On/Off | Off | Triggers periodic backups automatically |
| Backup Interval (hours) | 0.5–24 | 1 | How often to check for changes |
| Max Backups to Keep | 5–500 | 50 | Count-based retention limit |
| Save all backups | On/Off | Off | When off, only saves when configuration changes (delta mode) |

The **Auto: On / Auto: Off** badge in the card header reflects the current scheduled-backup
state.

### Backup Table

Each backup row shows:

| Column | Description |
|--------|-------------|
| Date/Time | Timestamp of when the backup was captured |
| WCB # | The WCB board number stored on the device |
| MAC | Device MAC address (used to identify the board) |
| Checksum | Configuration checksum for change detection |
| Changes | Summary of what changed since the previous backup (or "Initial backup") |

Use the **Prev / Next** buttons to page through a long backup history.
Click **Delete History** to remove all stored backups for the selected device.

### Backup Details

Click the **Details** button on a row to open the **Backup Details** modal, which shows
the full backup information and lets you copy the raw backup data.

### Restoring a Backup

1. Click **Restore** on a backup row.
2. Choose a restore mode:

| Mode | What it does |
|------|-------------|
| **Configured Board** | Sends only the commands needed for a board with its existing bootloader and settings intact. Use for most restores. |
| **Factory Reset Board** | Sends a full command set suitable for a freshly erased board with factory defaults. Use after a factory reset. |

3. Optionally click **Preview** to inspect the commands that will be sent before committing.
4. Click **Restore** to send the commands to the device.

> **Warning:** Restoring overwrites the current WCB configuration. Back up first if you are
> unsure.

### Firmware Compatibility

DroidNet's backup parser supports both the v5.6 (concatenated-token) and v6.1
(HCR_Integration comma-grammar) backup formats. Backups captured from boards running either
firmware version are read and restored correctly.

---

## Always-On Monitoring

WCB devices can be configured for continuous background monitoring that persists when you
navigate to other tabs. This is configured in [[Config-Tab]] → WCB Always-On Monitoring.

### What It Does

An always-on listener opens the serial port on startup and keeps it open indefinitely,
automatically reconnecting if the device is unplugged and re-plugged. Incoming data is
captured even when you are not viewing the WCB tab.

### Identity and Port Binding

Listeners are bound to a **USB port path** (the physical socket on the Signal Booster). If
you move a WCB to a different USB port, the listener can no longer find it.

- Each listener entry has a **baud-rate selector** and an **enable toggle**.
- Click **Save Configuration** to apply changes.
- Changes require a **device restart** to take effect.

### The "Attention Needed" Warning Banner

If a configured listener cannot bind its device, a yellow **WCB Always-On Attention Needed**
banner appears at the top of every page. The banner shows how many listeners are affected and
explains the likely cause (unplugged, moved to a different USB port, or the port is now
reserved by the Maestro mediator).

<!-- screenshot:wcb-alwayson-warning-banner - DEFERRED: needs console dev-server WCB always-on mocks (not yet implemented). -->

Click **Open WCB Settings** in the banner to jump to the WCB tab.

### Per-Entry Status and the Forget Button

Each always-on entry in the Config tab shows a live status:

| Status | Meaning |
|--------|---------|
| `ok` | Listener is active and the device is found |
| `device_missing` | The configured USB device is not currently connected |
| `wrong_device` | A different device is on the expected port |
| `maestro_reserved` | The port is reserved by the Maestro TTL mediator; both cannot share it |
| `port_conflict` | Another process holds the port |

For entries in a non-`ok` state, a **Forget** button appears. Clicking **Forget** removes the
stale entry from the always-on configuration. Re-add the device once it is reconnected and
on its expected port.

<!-- screenshot:wcb-alwayson-config - DEFERRED: needs console dev-server WCB always-on mocks (not yet implemented). -->

> **Important:** Opening a separate serial connection to a port that already has an always-on
> listener will cause both to compete for data, resulting in garbled or dropped output. Use
> the WCB tab's built-in command interface instead — it is aware of active listeners and
> enqueues writes safely.

---

## Triggering Maestro Subroutines over WCB (`;M` commands)

A WCB can trigger subroutines on a Pololu Maestro connected to the Signal Booster via a
dedicated TTL wire and the **USB Dual-Port** serial mode. The Signal Booster acts as a
mediator: it reads the WCB's 4-byte trigger frames arriving on the Maestro's TTL port and
re-issues them on the Maestro's command port.

### Wiring

Connect the WCB's designated S-port TX line to the Maestro's RX pin. Set the Maestro to
**USB Dual Port** mode in the Maestro Control Center so the TTL port forwards bytes to the
host without executing them.

### Critical: S-Port Baud Must Be 57600

> **Warning:** The WCB S-port baud rate for the Maestro connection **must be set to 57600**.
> The Signal Booster mediator uses `WCB_LINK_BAUD = 57600` to frame the incoming bytes. If
> the WCB's S-port baud differs from 57600, every trigger frame is mis-sampled as garbage and
> `;M` commands silently do nothing.

Register the routing on the WCB using:

```
?MAESTRO,M<id>:W<wcb>S<port>:57600
```

For example, to register Maestro #1 on WCB #2, S-port 1 at 57600:

```
?MAESTRO,M1:W2S1:57600
```

Use the **MAESTRO LIST** preset button to confirm the routing is stored.

### Sending a Trigger

From any WCB command source (Comlink, serial, stored command), send:

```
;M<id><subroutine>
```

where `<id>` is the Maestro device number (1–12) and `<subroutine>` is the 0-based subroutine
index to run.

For example, to run subroutine 1 on Maestro #1:

```
;M11
```

> **Note:** Subroutine numbers are 0-based and match the index shown in the Maestro Sequence
> Library. `;M10` runs subroutine 0, `;M11` runs subroutine 1, and so on.

### Always-On Listener Requirement

The Maestro TTL port must **not** have an always-on WCB listener configured on it. The
mediator exclusively owns that port. If an always-on entry exists for the Maestro's TTL port,
it will appear with `maestro_reserved` status and must be removed with **Forget**.

---

## Tips

- Wait for a command to complete before sending the next one.
- Large WCB responses (such as `?BACKUP`) can take 10–30 seconds.
- Use **DON** (`?DON`) to enable verbose debug output for troubleshooting; use **DOFF**
  (`?DOFF`) to turn it off again.
- Export your stored commands regularly so you have a recoverable copy.
- The **Update Delay** slider prevents command collisions when sending multiple commands
  in sequence.

---

## Related Pages

- [[Config-Tab]] — Enable WCB feature and configure always-on monitoring
- [[WCB-Wizard]] — Flash WCB firmware and configure a new board
- [[USB-Devices-Tab]] — View connected USB devices and port assignments
- [[Serial-Tab]] — General-purpose serial monitor
- [[Comlink-Tab]] — Send WCB commands remotely via UDP
- [[Troubleshooting]] — WCB connection errors and `;M` trigger failures
