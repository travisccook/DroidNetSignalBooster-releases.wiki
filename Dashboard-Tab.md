# Dashboard Tab

The Dashboard provides an at-a-glance overview of your DroidNet Signal Booster.

## System Status

Real-time system health metrics:

| Metric | Description |
|--------|-------------|
| **CPU Usage** | Current processor utilization |
| **Memory** | RAM usage (used / total) |
| **Temperature** | CPU temperature |
| **Disk** | Storage usage |
| **Uptime** | Time since last boot |

## Network Status

Current network configuration:

- **Mode**: AP (Access Point) or Client
- **IP Address**: Device's current IP
- **Signal Strength**: WiFi signal quality (client mode)
- **Connected Clients**: Devices connected (AP mode)

## Connected Devices

USB devices currently connected to your Pi:

- Arduino boards
- ESP32/ESP8266 modules
- Other USB serial devices

Click a device to go to the [[Serial Tab]] for that device.

## Service Status

Shows the health of DroidNet services:

- **Web Server**: The web interface
- **Network Controller**: Mode switching
- **Comlink**: UDP command service

Green = running, Red = stopped/error

## Quick Actions

- **Refresh**: Update all status information
- **View Logs**: Open system logs in new tab
- **Reboot**: Restart the device (in Config tab)

## Auto-Refresh

The dashboard automatically refreshes every 60 seconds. Manual refresh is always available.
