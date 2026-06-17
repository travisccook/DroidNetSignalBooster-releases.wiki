# Remote Access (Tailscale)

Tailscale lets you reach your Signal Booster securely over the internet from
anywhere — even when you are not on the same WiFi network. You can also optionally
share access with someone else (such as support) and revoke it at any time.

> **Note:** Remote access requires the device to be in **Client Mode** with an
> active internet connection. In AP Mode the Status badge shows "Not connected" —
> this is expected and is not a fault. Switch to Client Mode first, then connect.

<!-- screenshot:config-remote-access-tailscale - Config Remote Access section showing Status badge and Connect button (disconnected state) -->
![Config tab Remote Access (Tailscale) section showing Status: Not connected and Connect button](images/config-remote-access-tailscale.png)

## How it works

Signal Booster joins your personal [Tailscale](https://tailscale.com) network
(a "tailnet") as a plain node. Once connected, it gets a stable `100.x.y.z`
IP address and a DNS name that you can use from any other device on your tailnet.

Tailscale runs alongside the normal network — it does not change the device's
WiFi or AP settings, and it cannot interfere with AP/Client mode switching or the
AP fallback at `192.168.4.1`.

## Connect your device

1. Confirm the booster is in **Client Mode** with internet access (see [[Network-Modes]]).
2. In the booster web interface, open the **Config** tab and scroll to
   **Remote Access (Tailscale)**.
3. Click **Connect**. The "Approve this device" panel opens with a QR code and a
   copyable login link.

<!-- screenshot:tailscale-connect-qr - Login panel after clicking Connect showing QR code, auth URL, Copy button, and Open login page link -->
![Approve this device panel showing QR code and auth URL after clicking Connect](images/tailscale-connect-qr.png)

4. On a phone or computer where you are signed in to Tailscale, scan the QR code
   or open the link and **approve** the device. (If you do not have a Tailscale
   account, create one for free at [tailscale.com](https://tailscale.com).)
5. The page updates automatically. Once approved, the Status badge turns green
   (**Connected**) and the Tailscale IP and Tailscale Name rows appear.

<!-- screenshot:config-tailscale-connected - Config Remote Access section in the Connected state showing Tailscale IP, Tailscale Name, and Disconnect / Forget buttons -->
![Config tab Remote Access section showing Connected badge with Tailscale IP and name](images/config-tailscale-connected.png)

You can now reach the booster web interface from any device on your tailnet by
navigating to the Tailscale IP (`http://100.x.y.z`) or the Tailscale Name shown
in the Status display.

## Status badges

| Badge | Meaning |
|-------|---------|
| **Not connected** | Not signed in to Tailscale; click Connect to start |
| **Connecting…** | Waiting for device approval |
| **Connected** | Active on the tailnet; Tailscale IP and Name are shown |
| **Disconnected (signed in)** | Signed in but not currently active; click Forget then Connect to re-join |
| **Unavailable** | Tailscale is not installed on this image (see below) |

## Share with someone (optional)

You can give a trusted person (such as a support helper) temporary access to your
booster without sharing your own account credentials.

In the **Tailscale admin console** or Tailscale app on your phone, find this
device's node and use **Share** to send an invite link. The recipient can reach
the booster only while the share is active; you can revoke it at any time. The
booster itself stores no third-party credentials.

## Disconnect vs Forget

| Button | When visible | What it does |
|--------|-------------|--------------|
| **Disconnect** | While connected or connecting | Temporarily drops off the tailnet but **keeps the saved login** (runs `tailscale down`). The Status badge changes to "Disconnected (signed in)". |
| **Forget** | While connected, connecting, or disconnected (signed in) | Signs the device out completely, removes it from your tailnet, and **erases the saved login** (runs `tailscale logout`). You will need to approve it again the next time you connect. |

> **Note:** Once you click Disconnect, the device enters "Disconnected (signed in)" state where only
> the **Forget** button is shown. To reconnect, click Forget and then Connect — this requires
> approving the device again in Tailscale.

Use **Disconnect** if you want to temporarily take the device offline (for
example, before a public demo) and plan to Forget and re-approve shortly after.
Use **Forget** if you are decommissioning the device or handing it to someone else.

## Troubleshooting

**"Not connected" in AP Mode — is something wrong?**

No. In AP Mode the device has no upstream internet connection, so Tailscale cannot
reach its servers. The status showing "Not connected" is the correct and expected
behavior. Switch to Client Mode (see [[Network-Modes]]) and click Connect again.

**Connect button produces no QR code**

The device must have an active internet connection. Verify it is in Client Mode
and that the network it joined has internet access before clicking Connect.

**"Unavailable" badge / Tailscale not installed**

Tailscale ships pre-installed on Signal Booster 2.0 images. If you see
"Unavailable", the device may be running an older image (pre-2.0). Update to 2.0
via the System Update card in the Config tab, or re-flash from a 2.0 image (see
[[Installation]]).

**Page did not update after approving**

The page polls for approval automatically after you click Connect. If it stops
polling (after approximately 3 minutes without approval), click **Connect** again
to restart the process.

**Disconnect failed / Forget failed**

Check the device is reachable on the local network and not in the middle of a
mode switch. Refresh the page and try again.

## Related Pages

- [[Network-Modes]] — AP Mode vs Client Mode and how to switch
- [[Config-Tab]] — Full Config tab reference including the Remote Access section
- [[Getting-Started]] — First-time setup and WiFi connection
- [[Troubleshooting]] — Common issues and solutions
