# Dashboard Tab

The Dashboard provides an at-a-glance overview of your DroidNet Signal Booster with real-time system monitoring, service health, and connected device status.

<!-- screenshot:dashboard-overview - Full dashboard showing health metrics, network status, services grid, and USB devices -->
![Dashboard overview showing system health metrics, 12-service status grid, network status, and connected USB devices](images/dashboard-overview.png)

## System Health

The System Health card shows four real-time metrics, each with a progress bar and current value:

| Metric | Description |
|--------|-------------|
| **CPU Usage** | Current processor utilization percentage |
| **Memory** | RAM usage percentage |
| **Temperature** | CPU temperature in degrees Celsius |
| **Disk** | Storage usage percentage |

### Hover Mini-Charts

Hover over any metric row to reveal a mini line chart showing the last 5 minutes of history for that metric. The tooltip displays the current value and the time range covered.

Click the mini-chart (or anywhere in the tooltip area) to open a full-screen expanded chart modal with interactive tooltips showing exact values at each point in time. Click anywhere outside the modal or press the close button to dismiss it.

### Expandable Top-Processes Panels

The CPU and Memory rows have an expand control. Clicking a metric row opens a process panel below it showing the top 5 processes by that metric:

- **CPU panel**: Process name, PID, and CPU usage percentage
- **Memory panel**: Process name, PID, and memory usage percentage

The panel fetches live data from the device each time it is opened. Click the row again to collapse it.

### Health Status Badge

The overall health badge in the card header reflects the most severe metric:

| Status | Color | Condition |
|--------|-------|-----------|
| **Healthy** | Green | All systems within normal thresholds |
| **Warning** | Yellow | Temperature above 70°C |
| **Critical** | Red | Temperature above 80°C, or memory above 90%, or disk above 90% |

## Uptime

Shows the time since the device last booted, formatted as days, hours, and minutes.

## Network Status

The Network card shows your current connection with real-time latency monitoring.

<!-- screenshot:dashboard-services-grid - Close-up of the 12-service status grid with Running and Stopped indicators -->
![Service status grid showing all 12 DroidNet services with green Running and red Stopped indicators](images/dashboard-services-grid.png)

| Field | Description |
|-------|-------------|
| **Network Mode badge** | Current mode: Access Point Mode, Client Mode, or Disconnected |
| **SSID** | Connected or hosted network name |
| **IP Address** | Device's current IP address |
| **Signal Strength** | 5-bar visual meter plus dBm value (Client Mode only) |
| **Latency** | Gateway ping in milliseconds |

### Signal Strength Meter

The 5-bar visual meter maps dBm values to bars as follows:

| Bars | Signal (dBm) |
|------|--------------|
| 5 | -50 or better |
| 4 | -51 to -60 |
| 3 | -61 to -70 |
| 2 | -71 to -80 |
| 1 | -81 to -90 |
| 0 | below -90 |

> **Note:** Signal strength and latency are only available in Client Mode. Both fields show `--` in AP Mode.

### Latency Color Coding

- **Green**: below 50 ms (excellent)
- No color: 50–99 ms (normal)
- **Yellow**: 100 ms or above (poor)

## Service Status

Shows the running state of all 12 DroidNet services:

| Service | Description |
|---------|-------------|
| **Web Server** | The web interface (`droidnet-web`) |
| **VirtualHere** | USB device sharing service |
| **Comlink** | UDP remote command service |
| **Network Controller** | Network mode management |
| **Access Point** | AP mode service (hostapd) |
| **DNS/DHCP** | DHCP server for AP mode (dnsmasq) |
| **Monitor** | System monitoring service |
| **mDNS (Avahi)** | Local network discovery |
| **RF Unblock** | WiFi and Bluetooth hardware enablement |
| **Bluetooth** | Bluetooth service |
| **Victron BLE** | Victron Smart Shunt monitoring (in-process; shows active when monitoring is running) |
| **Display (HDMI)** | HDMI display output (shows active when display power is on) |

Status indicators:

- **Green dot / Running** — service is active
- **Red dot / Stopped** — service is stopped or unavailable

> **Note:** Victron BLE and Display (HDMI) are hardware-conditional. Victron BLE shows Running only when a Smart Shunt is configured and actively monitored. Display (HDMI) shows Running only when HDMI output is powered on.

## USB Devices

The USB Devices card lists all connected USB devices with their details:

- Device name (custom name or auto-detected)
- Serial port path (e.g. `/dev/ttyUSB0`)
- Vendor and product name
- Baud rate last used with this device
- **VH Shared** badge when the device is shared via VirtualHere

### Editing Device Names

Each device row has a pencil button (✏) next to the name. Clicking it opens a prompt to enter a new name for that device. The new name is saved immediately and reflected across the Serial and Firmware tabs.

For full device management including disambiguation of identical boards, see [[USB-Devices-Tab]].

## Auto-Refresh

The dashboard polls automatically at a rate adapted to your Pi model:

| Pi Model | Refresh Rate |
|----------|--------------|
| Pi Zero 2 W | Every 10 seconds |
| Pi 3 | Every 5 seconds |
| Pi 4 | Every 5 seconds |
| Unknown / other | Every 10 seconds |

The model is detected automatically on the first data load. A manual refresh button is always available to trigger an immediate update.

> **Note:** Pi Zero W is **not supported** — DroidNet does not run on the original Pi Zero W (support removed entirely). Use a Pi Zero 2 W.

## Related Pages

- [[USB-Devices-Tab]] — Detailed device management and disambiguation
- [[Serial-Tab]] — Serial monitor for connected devices
- [[Config-Tab]] — System configuration, feature toggles, and network settings
- [[Troubleshooting]] — Common issues and solutions
