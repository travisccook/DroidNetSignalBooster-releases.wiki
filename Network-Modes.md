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

## Multi-Device Network Strategy

When your droid has multiple Signal Boosters, you can configure them to work seamlessly both at home and in the field.

### The Concept

1. **At home**: All devices connect to your home WiFi for easy access and internet connectivity
2. **Away from home**: One device becomes the access point, and all other devices connect to it automatically

This happens without any manual intervention—the devices detect which networks are available and connect appropriately.

### Setup Steps

#### 1. Designate a Primary Device

Choose one Signal Booster to act as the access point when you're away from home. This is typically the main device in your droid (e.g., `c2-body`).

#### 2. Configure the Primary Device

On your primary device:

1. Connect to your home WiFi and set it as **priority 1**
2. Leave AP mode as the fallback (this happens automatically when no saved networks are found)

The primary device will:

- Connect to home WiFi when available
- Fall back to AP mode when home WiFi isn't detected

#### 3. Configure Secondary Devices

On each secondary device (e.g., `c2-dome`):

1. Connect to your home WiFi and set it as **priority 1**
2. Connect to your primary device's AP network (`DroidNet-XXXX`) and set it as **priority 2**

Secondary devices will:

- Connect to home WiFi when available
- Automatically connect to the primary device's AP when home WiFi isn't found

### Example Configuration

| Device | Priority 1 | Priority 2 |
|--------|-----------|------------|
| c2-body (primary) | Home WiFi | — |
| c2-dome (secondary) | Home WiFi | DroidNet-BODY |

### Behavior Summary

| Location | Primary Device | Secondary Devices |
|----------|---------------|-------------------|
| Home | Connects to home WiFi | Connects to home WiFi |
| Field | Creates AP network | Connects to primary's AP |

### Tips

- **Connection timeout**: If you frequently move between home and field, consider adjusting the connection timeout in **Config** → **Network Behavior**. A shorter timeout means faster fallback to AP mode when away from home.
- **Consistent AP name**: Consider giving your primary device a custom AP name (in **Config** → **Access Point Settings**) so it's easy to identify when configuring secondary devices.
- **Test before events**: After initial setup, power cycle your droid away from home WiFi to verify the automatic failover works correctly.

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
