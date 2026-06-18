# Network Modes

DroidNet Signal Booster operates in two network modes: **AP Mode** (Access Point) and
**Client Mode**. Understanding which mode to use — and how the device moves between them —
is the foundation of all multi-device and remote-access setups.

<!-- screenshot:network-config-overview - Config tab showing Network Configuration card with mode badge, SSID, IP, and mode-switch button -->
![Config tab Network Configuration card showing current mode, SSID, IP address, and Switch to AP Mode button](images/config-overview.png)

## AP Mode (Access Point)

**Default mode.** The device creates its own WiFi network. Any phone, laptop, or other
Signal Booster can connect directly to it.

| Setting | Value |
|---------|-------|
| SSID | `DroidNet-XXXX` (XXXX = last 4 of MAC address) |
| Default password | `droidnet123` |
| IP address | `192.168.4.1` |
| Web interface | `http://192.168.4.1` |

**When to use AP Mode:**

- First-time setup
- No WiFi network available
- Portable or field use
- Troubleshooting connectivity

### Customizing the AP SSID and Password

Go to **Config** → **Access Point Settings** to change the network name (SSID) and
password. The password must be at least 8 characters (WPA2 requirement). Changes take
effect after restarting the device.

The SSID defaults to `DroidNet-XXXX` (where XXXX is derived from the MAC address) and
is a useful identifier when you have multiple boosters. If you give your primary device a
recognizable name here (for example `DroidNet-BODY`), secondary devices can be configured
to connect to it by name.

## Client Mode

The device connects to your existing WiFi network via NetworkManager.

| Setting | Value |
|---------|-------|
| IP address | Assigned by DHCP |
| Default hostname | `droidnet` |
| Web interface (mDNS) | `http://droidnet.local` |

**When to use Client Mode:**

- Permanent installation
- Remote access needed (see [Remote Access (Tailscale)](#remote-access-tailscale) below)
- Multiple devices sharing the same home network
- Internet access required (for updates)

### Hostname and mDNS

In Client Mode the device announces itself over mDNS (Bonjour/Avahi). You can reach it
at `http://[device-name].local` in addition to its DHCP IP address.

- **macOS and iOS** — mDNS works out of the box.
- **Linux** — requires Avahi (`avahi-daemon`).
- **Windows** — requires [Bonjour Print Services](https://support.apple.com/kb/DL999) or
  use the device's IP address directly.

### Auto-Renumbering with Multiple Devices

When two devices share the same hostname (both called `droidnet`, for example), the
second device to appear on the network automatically renames itself to `droidnet-02`,
the third to `droidnet-03`, and so on. The renamed hostname persists across reboots.

> **Tip:** To avoid any renaming, give each device a unique name in **Config** →
> **Device Identity** before joining the same network. A device with a custom name is
> never auto-renumbered.

Note that the AP SSID (`DroidNet-XXXX`) is always MAC-based and does not change when a
hostname is renamed.

## Switching Modes

Network settings live in the **Config** tab → **Network Configuration** card.

### AP Mode → Client Mode

1. Connect to the `DroidNet-XXXX` AP and open `http://192.168.4.1`.
2. Go to **Config** tab.
3. In the **Wi-Fi Networks** card, click **Scan**.
4. Select a network from the **Available Networks** list and enter the password.
5. Click **Connect** — the device switches to Client Mode and connects.

### Client Mode → AP Mode

1. Open the web interface at `http://[device-name].local` or the device's IP.
2. Go to **Config** tab.
3. In the **Network Configuration** card, click **Switch to AP Mode**.

## Temporary AP Mode (Automatic Fallback)

If the device is set to Client Mode but cannot reach any saved WiFi network within the
connection timeout, it automatically falls back to AP Mode so you can always get back in.
When this happens, a yellow **Temporary AP Mode** banner appears at the top of the
interface:

> *DroidNet is in AP mode because it couldn't connect to any saved WiFi networks.*

The banner offers two actions:

- **Make AP Mode Permanent** — saves AP Mode as the intended mode; removes the banner.
- **Retry WiFi Connection** — triggers an immediate reconnect attempt to saved networks.

This automatic fallback is the only AP recovery mechanism. There is no hardware button
or power-cycle procedure.

### Connection Timeout

The **Network Behavior** card in Config sets how long (in seconds) the device waits for
each saved network before giving up and falling back to AP Mode.

| Setting | Default | Range |
|---------|---------|-------|
| Connection Timeout | 60 s | 10 – 300 s |

A shorter timeout means faster AP fallback when away from home. A longer timeout is
useful on slower or congested networks.

## Remembered Networks

The device remembers WiFi networks you have connected to. View and manage them in **Config** → **Wi-Fi Networks** → **Remembered Networks**.

<!-- screenshot:wifi-remembered-networks - Wi-Fi Networks card showing Remembered Networks with priority values and Available Networks after a scan -->
![Wi-Fi Networks card with Remembered Networks list showing priority values, Forget buttons, and Available Networks from a scan](images/config-wifi-flow.png)

- **Priority** — Controls the order of connection attempts (1 – 999). Higher numbers are
  preferred. If two networks are in range, the one with the higher priority connects first.
- **Forget** — Removes the network from the remembered list.
- Click a network in **Available Networks** to open the Connect form.

## Remote Access (Tailscale)

Tailscale lets you reach your Signal Booster securely over the internet from anywhere —
no port forwarding required.

<!-- screenshot:config-remote-access-tailscale - Config Remote Access (Tailscale) section showing disconnected state with Connect button -->
![Config tab Remote Access (Tailscale) section showing status badge, Tailscale IP and Name rows, and Connect/Disconnect/Forget buttons](images/config-remote-access-tailscale.png)

### Requirements

- The device must be in **Client Mode** with an active internet connection.
- You need a free Tailscale account at [tailscale.com](https://tailscale.com).
- Tailscale does not work in AP Mode (no internet upstream). The status shows
  "Not connected" in that state, which is expected.

### Connecting

1. Make sure the device is in Client Mode.
2. Open **Config** → **Remote Access (Tailscale)**.
3. Click **Connect**. A QR code and a login URL appear.
4. On your phone or computer (signed in to your Tailscale account), scan the QR code or
   open the URL and **approve the device**.
5. The page updates to show **Connected**, the device's Tailscale IP address (`100.x.y.z`),
   and its Tailscale name.

The device is now reachable from anywhere on your tailnet via the displayed IP or name,
even when it is on a different network from your phone or laptop.

<!-- screenshot:tailscale-connect-qr - Config Remote Access section mid-connect showing login panel with QR code and copyable auth URL -->
![Config Remote Access section showing the login panel with QR code and copyable Tailscale auth URL](images/tailscale-connect-qr.png)

### Sharing with Support (optional)

In your Tailscale admin console or app, use the **Share** option on this device's node
to send an invite link. The recipient can reach the booster only while the share is
active; you can revoke access at any time.

### Disconnecting

In **Config** → **Remote Access (Tailscale)** you have two options:

| Button | What it does |
|--------|-------------|
| **Disconnect** | Drops off the tailnet but keeps the signed-in identity on the device (`tailscale down`). After disconnecting, only the **Forget** button is shown — to reconnect you must click Forget then Connect, which requires approving the device again. |
| **Forget** | Signs the device out completely and removes it from your tailnet (`tailscale logout`). You will need to approve it again to reconnect. |

> **Note:** Tailscale runs as a plain node. It does not modify the device's routing or
> DNS, and it cannot interfere with AP/Client mode switching or the AP fallback at
> `192.168.4.1`.

See [[Config-Tab]] for a full walkthrough of the Remote Access settings.

## Multi-Device Network Strategy

When your droid has multiple Signal Boosters, you can configure them to work seamlessly
both at home (on your home WiFi) and in the field (one booster acting as an AP for the
others).

### The Concept

1. **At home** — all devices connect to your home WiFi for easy access and internet
   connectivity (updates, Tailscale).
2. **Away from home** — one device creates the AP network, and all other devices connect
   to it automatically, as a saved Remembered Network at lower priority.

This happens automatically. No manual mode switching is required.

### Setup Steps

#### 1. Designate a Primary Device

Choose one Signal Booster to act as the access point when away from home. This is
typically the main body controller (for example, `c2-body`).

#### 2. Configure the Primary Device

On your primary device:

1. Connect to your home WiFi and give it a high priority (e.g. `100`).
2. Rename its AP SSID to a recognizable name (e.g. `DroidNet-BODY`) in **Config → Access Point Settings**, so secondary devices can save it by name as a Remembered Network.
3. AP Mode is the automatic fallback — no extra configuration needed.

#### 3. Configure Secondary Devices

On each secondary device (for example, `c2-dome`):

1. Connect to your home WiFi (high priority, e.g. `100`).
2. Connect to your primary device's AP (`DroidNet-XXXX`) with a lower priority (e.g. `50`).

Secondary devices will:

- Connect to home WiFi when available.
- Automatically connect to the primary device's AP when home WiFi is not in range.

### Example Configuration

| Device | Priority 100 | Priority 50 |
|--------|-------------|-------------|
| c2-body (primary) | Home WiFi | — |
| c2-dome (secondary) | Home WiFi | DroidNet-BODY |

### Behavior Summary

| Location | Primary Device | Secondary Devices |
|----------|---------------|-------------------|
| Home | Connects to home WiFi | Connects to home WiFi |
| Field | Falls back to AP Mode | Connects to primary's AP |

### Tips

- **Give each device a unique name** in **Config** → **Device Identity** before
  deploying. This prevents hostname collisions and makes them easy to identify in the
  [[Droid-Tab]].
- **Shorter connection timeout** — if you frequently move between home and field, a
  shorter timeout (for example, 30 s) means faster fallback to AP Mode when your home
  WiFi is not in range.
- **Test before events** — after initial setup, power-cycle your droid away from your
  home WiFi to confirm the automatic failover works correctly.

## mDNS / Bonjour

In Client Mode, each Signal Booster advertises its hostname via mDNS:

- **Device hostname** — `[device-name].local` (e.g. `c2-body.local`)
- **Discovery alias** — `droidnet.local` always resolves to whichever device currently
  claims it; useful as a predictable address when you only have one device.

When multiple devices are on the same network, the discovery alias `droidnet.local` is
claimed by the first device that joins. Use the [[Droid-Tab]] to discover and switch
between all devices.

> **Windows users:** If `droidnet.local` does not resolve, install
> [Bonjour Print Services](https://support.apple.com/kb/DL999) or use the device's
> DHCP IP address from your router's device list. You can also reach devices through the
> [[Droid-Tab]] by their IP address.

## Troubleshooting

- **Can't find the device in Client Mode** — Check your router's DHCP client list for
  the device's IP address. Make sure it hasn't fallen back to AP Mode (look for the
  `DroidNet-XXXX` network on your WiFi list).
- **`droidnet.local` shows the wrong device** — Multiple devices are sharing the alias.
  Use each device's own `[name].local` hostname instead, or open the [[Droid-Tab]] for
  discovery. Assign unique names in **Config** → **Device Identity**.
- **mDNS not resolving on Windows** — Install Bonjour Print Services or use the IP
  address directly.
- **Tailscale shows "Not connected" in AP Mode** — This is expected behavior. Tailscale
  requires a Client Mode connection with internet access. Switch to Client Mode and
  click **Connect** again.
- **Mode switch fails** — Check that a WiFi network is in range and that the saved
  network credentials are correct. Review the device logs via the **Logs** link in the
  header.

See [[Troubleshooting]] for additional help.

## Related Pages

- [[Config-Tab]] — Full reference for network, AP, device identity, and Tailscale settings
- [[Getting-Started]] — First-time setup walkthrough
- [[Droid-Tab]] — Discovering and managing multiple Signal Boosters in one droid
- [[Troubleshooting]] — Common connectivity issues and solutions
- [[Updating]] — Keeping your device's software current (requires Client Mode with internet)
