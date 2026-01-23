# Dashboard Tab

The Dashboard provides an at-a-glance overview of your DroidNet Signal Booster with real-time system monitoring.

<!-- screenshot:dashboard-overview - Full dashboard showing health metrics, network status, and services -->
![Dashboard overview showing system health, network status, uptime, and service indicators](images/dashboard-overview.png)

## System Health

Real-time system health metrics displayed in expandable cards:

| Metric | Description |
|--------|-------------|
| **CPU Usage** | Current processor utilization (click to see top processes) |
| **Memory** | RAM usage (click to see top memory-consuming processes) |
| **Temperature** | CPU temperature with color-coded warnings |
| **Disk** | Storage usage |

Each metric shows a mini chart on hover displaying 5-minute history. Click the chart to expand it full-screen.

### Health Status

The overall health status badge indicates:

- **Healthy** (green) - All systems normal
- **Warning** (yellow) - Temperature above 70°C
- **Critical** (red) - Temperature above 80°C, memory above 90%, or disk above 90%

## Uptime

Shows time since last device boot in a human-readable format.

## Network Status

Current network configuration with latency monitoring:

| Field | Description |
|-------|-------------|
| **SSID** | Connected network name |
| **IP Address** | Device's current IP |
| **Signal Strength** | WiFi signal quality in dBm (client mode) |
| **Latency** | Gateway ping time in milliseconds |

Latency is color-coded:

- Green: < 50ms (excellent)
- No color: 50-99ms (normal)
- Yellow: >= 100ms (poor)

## Service Status

Shows the health of all DroidNet services (9 total):

| Service | Description |
|---------|-------------|
| **Web Server** | The web interface (droidnet-web) |
| **VirtualHere** | USB device sharing service |
| **Comlink** | UDP command service |
| **Network Controller** | Network mode management |
| **Access Point** | AP mode service (hostapd) |
| **DNS/DHCP** | DHCP server for AP mode (dnsmasq) |
| **Monitor** | System monitoring service |
| **mDNS (Avahi)** | Local network discovery |
| **RF Unblock** | WiFi/Bluetooth hardware enablement |

Status indicators:

- **Green** = running
- **Red** = stopped or error

## USB Devices

Connected USB devices with status:

- Device name and port
- Detected board type
- VirtualHere sharing status (shows "VH Shared" badge if shared)
- Device count badge

Click a device to go to the [[Serial-Tab]] for that device.

## Auto-Refresh

The dashboard automatically refreshes based on your Pi model for optimal performance:

| Pi Model | Refresh Rate |
|----------|--------------|
| Pi Zero W | Every 15 seconds |
| Pi Zero 2 W | Every 10 seconds |
| Pi 3 / Pi 4 | Every 5 seconds |

Manual refresh is always available via the refresh button.

## Related Pages

- [[USB-Devices-Tab]] - Detailed device management
- [[Config-Tab]] - System configuration
- [[Troubleshooting]] - Common issues
