# Config Tab

The Config tab contains all device, network, and system settings. It is organised into five
sections: **Network Configuration**, **Remote Access (Tailscale)**, **Device Settings**,
**Feature Management**, and **System**.

<!-- screenshot:config-overview - Config tab showing network configuration, AP settings, and WiFi networks -->
![Config tab showing network configuration and access point settings](images/config-overview.png)

---

## Network Configuration

### Current Status

Shows your current network state:

| Field | Description |
|-------|-------------|
| Network | SSID of the connected or hosted network |
| IP Address | Device's current IP address |
| Mode | Access Point Mode or Client Mode badge |

Use **Switch to AP Mode** or **Switch to Client Mode** to change modes.

See [[Network-Modes]] for a full explanation of when to use each mode.

### Access Point Settings

Configure the network your Signal Booster broadcasts when in AP mode.

| Setting | Default | Notes |
|---------|---------|-------|
| Network Name (SSID) | DroidNet-XXXX | XXXX is derived from the device MAC address |
| Password | droidnet123 | Minimum 8 characters (WPA2 requirement) |

Click **Update AP Settings** to save. Changes take effect after a device restart.

> **Note:** The default password `droidnet123` is the same on every new device. Change it
> before deploying in a shared space.

### Wi-Fi Networks

Use this card to connect the device to an existing Wi-Fi network (Client Mode).

**Remembered Networks** lists networks the device already knows, with their priority (1–999).
Higher numbers are preferred when multiple remembered networks are in range.

Click **Forget** to remove a network, or **Connect** to connect to it immediately.

**Available Networks** is populated after you click **Scan**. Select a network from the list
to open the **Connect to Network** form, enter the password, and click **Connect**.

### Network Behavior

**Connection Timeout** (10–300 seconds, default 60) sets how long the device waits to join a
remembered network before falling back to AP mode. Increase this value on networks that are
slow to respond.

Click **Update Settings** to save.

---

## Remote Access (Tailscale)

Tailscale lets you reach your Signal Booster securely over the internet without port
forwarding. You can also optionally share it with someone else (for example, for remote
support) directly from your Tailscale app — sharing is optional and revocable at any time.

<!-- screenshot:config-remote-access-tailscale - Remote Access (Tailscale) card, disconnected state showing Connect button -->
![Remote Access Tailscale card showing disconnected state with Connect button](images/config-remote-access-tailscale.png)

### Connecting

1. Make sure the device is in **Client Mode** with a working internet connection. Tailscale
   requires internet access; it shows "Not connected" in AP mode, which is expected.
2. Go to **Config** → **Remote Access (Tailscale)**.
3. Click **Connect**. A QR code and auth URL appear under "Approve this device".
4. On a phone or computer where you are signed in to Tailscale (free account at
   tailscale.com), open the link or scan the QR code and approve the device.
5. The page updates automatically once approved. The **Status** badge changes to
   **Connected** and the card shows the device's **Tailscale IP** (`100.x.y.z`) and
   **Tailscale Name**.

<!-- screenshot:config-tailscale-connected - Remote Access card in connected state showing IP, name, and Disconnect/Forget buttons -->
![Remote Access Tailscale card in connected state with Tailscale IP and Name](images/config-tailscale-connected.png)

<!-- screenshot:tailscale-connect-qr - Login panel showing QR code and auth URL after clicking Connect -->
![Tailscale login panel with QR code and copyable auth URL](images/tailscale-connect-qr.png)

### Disconnecting and Removing

| Button | Effect |
|--------|--------|
| **Disconnect** | Temporarily drops off the tailnet but keeps the signed-in identity on the device (`tailscale down`). After disconnecting, only the **Forget** button is shown — to reconnect you must click Forget then Connect, which requires approving the device again. |
| **Forget** | Signs the device out completely and removes it from your tailnet (`tailscale logout`). You will need to approve it again to reconnect. |

> **Note:** Tailscale does not affect AP mode, the fallback AP at `192.168.4.1`, or
> Client/AP mode switching. It runs alongside your existing network configuration.

For a full walkthrough, see [[Remote Access]].

---

## Device Settings

### Device Identity

| Setting | Notes |
|---------|-------|
| Device Name | Appears in the header and sets the mDNS hostname |
| .local suffix | Added automatically — for example, a name of `c2-body` is reachable at `c2-body.local` |

Click **Update Name** to apply. Click **Reset Default** to revert to the device's original
auto-generated name.

> **Note:** If two devices share the same name on the same network, the second one
> automatically appends a number (for example, `droidnet-02.local`). Give each device a
> unique name to avoid this.

---

## Feature Management

Enable or disable optional hardware integrations. When a feature is disabled its
corresponding tab is hidden from the interface.

<!-- screenshot:config-feature-management - Feature Management card showing WCB, Comlink, Maestro, and Victron toggles -->
![Feature Management section with four optional feature toggles](images/config-feature-management.png)

| Toggle | Feature |
|--------|---------|
| **WCB Management** | Wireless Communication Board monitoring |
| **Comlink Remote Control** | UDP remote commands via mobile app |
| **Maestro Servo Controller** | Pololu Maestro servo board |
| **Victron Smart Shunt** | Battery monitoring via BLE |

> **Note:** The Display tab does not have a toggle here. It appears automatically when the
> Pi model supports HDMI output and an HDMI display is connected.

### WCB Always-On Monitoring

Visible when **WCB Management** is enabled. Use this card to configure WCB devices that
should be monitored continuously in the background, even when you are viewing other tabs.

- The **N Active** badge shows how many listeners are currently running.
- Each device entry has a baud-rate selector and an enable toggle.
- Click **Save Configuration** to apply. The device must be restarted for changes to take
  effect.

> **Warning:** If a configured WCB device cannot be found (unplugged, moved to a different
> USB port, or reserved by the Maestro mediator), the **WCB Always-On Attention Needed**
> banner appears at the top of the page. Use the **Forget** button on the problem entry to
> clear it, then re-add the device once it is reconnected.

### WCB Devices

When WCB Management is enabled, a **WCB Devices** card also appears below Always-On
Monitoring, listing the currently detected WCB boards available for use in the WCB tab.

### Comlink Settings

Visible when **Comlink Remote Control** is enabled.

| Setting | Options | Notes |
|---------|---------|-------|
| Output Target | USB Serial Device, GPIO Pin | Where Comlink commands are forwarded |
| USB Serial Port | Dropdown of connected USB devices | Shown when Output Target is USB Serial |
| GPIO Pin | GPIO 27 (physical pin 13, recommended), 22, 23, 24, 25, 5, 6 | Shown when Output Target is GPIO Pin |
| Default Baud Rate | 9600 – 115200 (default 115200) | Must match the receiving device |
| Add CR termination | Checkbox (default on) | Appends a carriage return for WCB compatibility |

Click **Save Settings** to apply.

---

## System

### System Update

The **System Update** card shows the current installed version and provides two update paths.

#### Online Update (recommended)

Click **Check for Updates**. If a newer version is available, an **Update Available** banner
appears showing:

- The new version number and your current version
- A **What's new** expandable list of changes in the update
- An **Update Now** button to download and install immediately
- A **Dismiss** button to skip the notification for this version

Clicking **Update Now** shows a progress bar and an **Update Output** console with live
install log lines. The device restarts automatically when the update finishes.

> **Note:** A dismissed update reappears if you manually click **Check for Updates** again.

An amber badge in the page header also appears when an update is available. Clicking it
jumps directly to the System Update card.

#### Manual Update

Click **Manual Update** (collapsible) to expand the file-upload section. Select a `.zip`
update package downloaded from the
[Releases page](https://github.com/travisccook/DroidNetSignalBooster-releases/releases) and
click **Upload Update** to install it.

Manual upload is useful when the device has no internet access.

#### Update Settings

Click **Update Settings** (collapsible) to configure automatic checking:

| Setting | Options | Default |
|---------|---------|---------|
| Automatically check for updates | Checkbox | On |
| Check Interval | Every 6 hours, Every 12 hours, Daily, Weekly | Daily |

Click **Save Settings** to apply.

See [[Updating]] for more detail on the update process.

### System Reboot

Click **Reboot Device** to restart. All users are disconnected during the reboot. Wait
approximately 30–60 seconds before reconnecting. You may need to rejoin the DroidNet Wi-Fi
network after it restarts.

---

## Related Pages

- [[Network-Modes]] — AP vs Client mode explained
- [[Remote Access]] — Secure remote access setup
- [[Updating]] — Software update process
- [[USB-Devices-Tab]] — VirtualHere USB sharing settings
- [[WCB-Tab]] — WCB device management and always-on configuration
- [[Comlink-Tab]] — Remote command system
- [[Victron-Tab]] — Battery monitoring setup
- [[Maestro-Tab]] — Servo controller and Cantina Studio
