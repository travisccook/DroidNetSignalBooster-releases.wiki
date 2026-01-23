# Config Tab

The Config tab contains all device, network, and system settings.

<!-- screenshot:config-overview - Config tab showing network configuration, AP settings, and WiFi networks -->
![Config tab showing network configuration and access point settings](images/config-overview.png)

## Network Configuration

### Current Status

Shows your current network configuration:

- Connection mode (AP or Client)
- Connected network name (SSID)
- IP address

### Switch Modes

- **Switch to Client Mode** - Connect to existing WiFi
- **Switch to AP Mode** - Create own network

See [[Network-Modes]] for details.

## Access Point Settings

Configure Access Point mode:

- **SSID** - Network name (default: DroidNet-XXXX where XXXX is the last 4 characters of MAC address)
- **Password** - Network password (default: droidnet123)

Changes require a restart to take effect.

## Wi-Fi Networks

### Scan Networks

1. Click **Scan Networks**
2. Available networks appear in a list
3. Click a network to connect
4. Enter password if required

### Saved Networks

View and manage remembered WiFi networks:

- **Priority** - Order for auto-connect (1-999, lower numbers connect first)
- **Forget** - Remove a saved network
- **Connect** - Manually connect to a saved network

## Network Behavior

### Connection Timeout

Set how long the device waits to connect to a saved WiFi network before falling back to AP mode. Useful in areas with intermittent connectivity.

## Device Settings

### Device Name

- Set a custom name for your device
- Appears in the header and mDNS hostname
- Access device at `http://[name].local` in client mode
- Helps identify multiple devices on the same network

## Feature Management

<!-- screenshot:config-feature-management - Feature toggles for WCB, Comlink, Maestro, Display, Victron -->
![Feature management toggles for enabling optional tabs](images/config-feature-management.png)

Enable or disable optional features. When disabled, the corresponding tab is hidden from the interface:

- **WCB Management** - Wireless Communication Board tools
- **Comlink Remote Control** - UDP remote command system
- **Maestro Servo Controller** - Pololu Maestro servo control

## WCB Always-On Monitoring

When WCB Management is enabled, configure continuous background monitoring:

- Select which WCB device to monitor
- Monitoring continues even when viewing other tabs
- Data is collected in the background

## Comlink Settings

When Comlink is enabled, configure the output target:

- **Output Target** - Choose USB Serial or GPIO
- **Serial Port** - Select the serial port for output
- **GPIO Pin** - Select GPIO pin for output
- **Default Baud Rate** - Communication speed
- **Add CR Termination** - Append carriage return to commands

## System Update

### Manual Update

1. Download an update package from the [Releases page](https://github.com/travisccook/DroidNetSignalBooster-releases/releases)
2. Click **Choose File** and select the `.zip` file
3. Click **Upload** to install

The system automatically backs up before updating and rolls back on failure.

See [[Updating]] for more details.

## System Reboot

- Restarts the device
- Use after configuration changes
- Wait 2-3 minutes for full restart
- You'll need to reconnect to the WiFi after reboot

## Related Pages

- [[Network-Modes]] - AP vs Client mode details
- [[Updating]] - Software update process
- [[USB-Devices-Tab]] - VirtualHere USB sharing settings
- [[WCB-Tab]] - WCB device management
- [[Comlink-Tab]] - Remote command system
