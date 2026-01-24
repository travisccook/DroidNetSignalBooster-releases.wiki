# Network Modes

DroidNet Signal Booster operates in two network modes.

## AP Mode (Access Point)

**Default mode** - The device creates its own WiFi network.

| Setting | Value |
|---------|-------|
| SSID | `DroidNet-XXXX` (XXXX = last 4 of MAC) |
| Password | `droidnet123` |
| IP Address | `192.168.4.1` |
| Web Interface | `http://192.168.4.1` |

**When to use AP Mode:**
- First-time setup
- No WiFi network available
- Portable/field use
- Troubleshooting connectivity

## Client Mode

The device connects to your existing WiFi network.

| Setting | Value |
|---------|-------|
| IP Address | Assigned by DHCP |
| Hostname | `droidnet` |
| Web Interface | `http://droidnet.local` |

**When to use Client Mode:**
- Permanent installation
- Remote access needed
- Multiple devices on same network
- Internet access required (for updates)

## Switching Modes

### AP → Client Mode

1. Connect to `DroidNet-XXXX` WiFi
2. Open `http://192.168.4.1`
3. Go to **Config** → **WiFi Settings**
4. Click **Scan Networks**
5. Select your network, enter password
6. Click **Switch to Client Mode**

### Client → AP Mode

1. Open `http://droidnet.local`
2. Go to **Config** → **WiFi Settings**
3. Click **Switch to AP Mode**

### Emergency AP Mode

If you lose access to your device in client mode:

1. Power off the device
2. Wait 10 seconds
3. Power on
4. Within 30 seconds, press and hold the button (if equipped)
5. Device will switch to AP mode

## Saved Networks

The device remembers WiFi networks you've connected to:

- View saved networks in **Config** → **Saved Networks**
- Set priority order for automatic connection
- Remove networks you no longer need

## mDNS / Bonjour

In client mode, the device advertises itself via mDNS:

- **Device hostname**: `[your-hostname].local` (e.g., `c2-body.local`)
- **Universal alias**: `droidnet.local` (always works, regardless of custom hostname)
- Works on macOS, iOS, Linux (with Avahi)
- Windows may need [Bonjour Print Services](https://support.apple.com/kb/DL999)

### Universal `droidnet.local` Access

Every Signal Booster in client mode is reachable at `droidnet.local`, in addition to any custom hostname you've configured:

- Provides a consistent, predictable address for accessing your device
- No need to remember custom hostnames
- If you have multiple devices, one will "claim" the alias
- Use the [[Droid-Tab]] to discover and switch between all devices on your network

## Troubleshooting

- **Can't find device in client mode**: Try IP address from router's DHCP list
- **mDNS not working**: Install Bonjour/Avahi on your computer
- **Device won't switch modes**: Check for sufficient disk space

See [[Troubleshooting]] for more help.
