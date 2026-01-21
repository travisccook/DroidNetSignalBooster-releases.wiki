# Web Interface

The DroidNet web interface provides access to all device features.

## Dashboard

The main dashboard shows:

- **System Status**: CPU, memory, temperature, disk usage
- **Network Status**: Current mode, IP address, signal strength
- **Connected Devices**: USB devices detected
- **Service Status**: Running services

## Tabs

### Devices Tab

Manage connected Arduino and ESP32 devices:

- View detected USB devices
- Select device for serial monitor
- Flash firmware
- Detect board type

### Serial Tab

Serial monitor for communicating with connected devices:

- Real-time serial output
- Send commands
- Adjustable baud rate
- Command history

### WCB Tab

Wireless Communication Board features:

- Send WCB commands
- View command presets
- Backup and restore configurations
- Real-time monitoring

### Config Tab

System configuration:

- **Device Settings**: Name, VirtualHere
- **WiFi Settings**: Network mode, connections
- **AP Settings**: SSID, password
- **System Update**: Check and install updates
- **System Reboot**: Restart device

## Header

The header bar shows:

- **Device Name**: Click to switch devices
- **Update Badge**: Appears when update available
- **Connection Status**: Online/offline indicator
- **Network Mode**: AP or Client mode
- **Quick Links**: Logs, Console

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Enter` | Send serial command |
| `Up/Down` | Navigate command history |
| `Ctrl+L` | Clear serial output |

## Mobile Support

The interface is responsive and works on mobile devices:

- Tap tabs to navigate
- Swipe to scroll long output
- Pinch to zoom if needed

## Dark Mode

Toggle dark mode via the theme button in the header (if available).
