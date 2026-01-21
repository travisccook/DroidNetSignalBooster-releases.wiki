# WCB Tab

The WCB (Wireless Communication Board) tab provides tools for managing WCB devices.

## Overview

The WCB tab allows you to:

- Send commands to WCB devices
- Use preset command buttons
- Backup and restore configurations
- Monitor real-time output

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

- **?DON** / **?DOFF** - Enable/disable debug output
- **?BACKUP** - Full configuration backup
- **?CDIAG** - Diagnostic information

## Backup & Restore

### Creating a Backup

1. Click **Backup** or send `?BACKUP`
2. Wait for the full response (~30 seconds)
3. Backup is saved automatically

### Viewing Backups

1. Click **Backup History**
2. Select a backup to view
3. Compare backups to see changes

### Restoring

1. Select a backup from history
2. Click **Restore**
3. Choose restore mode:
   - **Configured Only** - Just your settings
   - **Full** - Complete restore
4. Commands are sent to the device

## Output Window

- Real-time display of device responses
- Color-coded for readability
- Auto-scroll with pause option
- Copy output for sharing

## Tips

- Wait for commands to complete before sending another
- Large responses (like ?BACKUP) take time
- Use debug mode (?DON) for troubleshooting
- Regular backups protect your configuration
