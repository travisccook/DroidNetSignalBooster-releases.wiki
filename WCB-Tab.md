# WCB Tab

The WCB (Wireless Communication Board) tab provides tools for managing WCB devices used in droid building projects.

> **Note:** This tab is an optional feature. Enable it in [[Config-Tab]] → Feature Management.

<!-- screenshot:wcb-overview - Connected WCB showing preset buttons, always-on status, live output with data, command input -->
![WCB tab with connected device, preset command buttons, and live output showing WCB data](images/wcb-overview.png)

## Overview

The WCB tab allows you to:

- Send commands to WCB devices
- Use preset command buttons for common operations
- Manage stored key-value command pairs
- Export and import command configurations
- Monitor real-time output with always-on background listening

## Selecting a Device

1. Connect your WCB via USB
2. Select it from the device dropdown
3. The connection status shows when ready

## Sending Commands

### Manual Commands

1. Type a command in the input field
2. Press **Enter** or click **Send**
3. Response appears in the output area

### Preset Commands

Click preset buttons for common operations:

| Button | Command | Description |
|--------|---------|-------------|
| **CONFIG** | `?CONFIG` | View current configuration |
| **DON** | `?DON` | Enable debug output |
| **DOFF** | `?DOFF` | Disable debug output |
| **DIAG** | `?CDIAG` | Diagnostic information |

## Stored Commands

<!-- screenshot:wcb-stored-commands - Stored Commands table with filters, Update Delay slider, Export/Import, and Configuration Backups history -->
![Stored Commands interface with backup history and restore options](images/wcb-stored-commands.png)

The Stored Commands table lets you manage key-value pairs that can be sent to the device:

### Managing Commands

- **Add** - Create a new key-value command pair
- **Edit** - Modify an existing command (values are editable inline)
- **Remove** - Remove a command from the list
- **Update All** - Send all commands to the device sequentially
- **Clear All** - Remove all stored commands (export first to save a backup)

### Filtering

Use the filter fields to search commands by:

- **Key** - Filter by command key name
- **Value** - Filter by command value

### Delimiter Parsing

Toggle delimiter parsing to convert `^` characters to newlines when displaying multi-line values.

### Update Delay

Use the slider (100-1000ms) to control the delay between commands when sending multiple updates. Slower delays may be needed for devices that process commands slowly.

## Configuration Backups

> **Requires WCB firmware v5.6 or later**

The Configuration Backups section provides full device backup and restore capabilities:

### Creating a Backup

1. Click **Backup** in the Configuration Backups section
2. The WCB sends its complete configuration (may take 10-30 seconds)
3. Backup appears in the history list with timestamp

### Backup Contents

WCB v5.6+ backups include:

- Broadcast I/O mappings
- Serial monitor configurations
- PWM settings and calibration
- All key-value pairs

### Restoring a Backup

1. Select a backup from the history list
2. Click **Restore**
3. Commands are sent to the device sequentially
4. Wait for completion before sending additional commands

### Backup History

- Backups are stored locally in your browser
- Each backup shows: timestamp, device, version
- Auto-refresh updates the list when new backup data is received

## Export & Import

### Exporting Commands

1. Click **Export**
2. Commands are saved as a JSON file
3. Use this for backup or sharing configurations

### Importing Commands

1. Click **Import**
2. Select a previously exported JSON file
3. Commands are loaded into the table

## Output Window

- Real-time display of device responses
- Color-coded comments (lines starting with `***`)
- Auto-scroll toggle to control automatic scrolling
- **Copy** - Copy output to clipboard
- **Clear** - Clear the output window

## Always-On Monitoring

WCB devices can be configured for continuous background monitoring, even when you're on other tabs. This keeps the connection active and collects data continuously.

Configure always-on monitoring in [[Config-Tab]] → WCB Always-On Monitoring.

## Tips

- Wait for commands to complete before sending another
- Large responses take time to process
- Use debug mode (`?DON`) for troubleshooting
- Export your commands regularly as a backup
- The update delay slider helps prevent command collisions

## Related Pages

- [[Config-Tab]] - Enable WCB feature and configure always-on monitoring
- [[USB-Devices-Tab]] - View connected devices
- [[Serial-Tab]] - General serial communication
