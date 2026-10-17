# Remote Access (Tailscale)

Tailscale lets you reach your Signal Booster securely over the internet from anywhere, even when you are not on the same
WiFi network. You can also share access with someone else, such as a helper who is supporting you, and take it back at
any time.

> **Note:** Tailscale needs internet access, so use it in **client mode** (see [[Network-Modes]]). In AP mode the Status
> badge shows **Not connected**, and the card warns that Tailscale usually only works there if Ethernet is connected.
> That is expected, not a fault.

<!-- screenshot:config-remote-access-tailscale - Config Remote Access section showing the Status badge and Connect button (not connected) -->

![Config tab Remote Access (Tailscale) section showing Status: Not connected and the Connect button](images/config-remote-access-tailscale.png)

## How it works

The Booster joins your own [Tailscale](https://tailscale.com) network (a "tailnet") as a plain node. Once connected, it
has a Tailscale IP address (`100.x.y.z`) and a Tailscale name you can use from any other device on your tailnet.

Tailscale runs alongside the normal network. It does not change the Booster's WiFi or hotspot settings.

## Connect your Booster

1. Check the Booster is in client mode with internet access.
2. Open **Config**, then the **Remote Access** section, to the **Tailscale** card.
3. Click **Connect**. An **Approve this device** panel opens with a QR code, a copyable login link (**Copy**) and an
   **Open login page** link.

<!-- screenshot:tailscale-connect-qr - Approve this device panel after clicking Connect: QR code, login link, Copy button and Open login page link -->

![Approve this device panel showing a QR code and login link after clicking Connect](images/tailscale-connect-qr.png)

4. On a phone or computer where you are signed in to Tailscale, scan the QR code or open the link, and approve the
   device. If you do not have a Tailscale account, you can create one at [tailscale.com](https://tailscale.com).
5. The card updates by itself. Once the device is approved, the Status badge turns green (**Connected**) and the
   **Tailscale IP** and **Tailscale Name** rows appear.

<!-- screenshot:config-tailscale-connected - Tailscale card in the Connected state: Tailscale IP, Tailscale Name, Disconnect and Forget buttons -->

![Tailscale card in the Connected state with the Tailscale IP and name](images/config-tailscale-connected.png)

You can now open the Booster's web interface from any device on your tailnet, at its Tailscale IP
(`http://100.x.y.z`) or its Tailscale name.

**Refresh** at the top of the card reads the status again.

## Status badges

| Badge                        | Meaning                                                 |
| ---------------------------- | ------------------------------------------------------- |
| **Not connected**            | Not signed in to Tailscale. Click **Connect** to start. |
| **Connecting…**              | Waiting for you to approve the device.                  |
| **Connected**                | On the tailnet. The Tailscale IP and name are shown.    |
| **Disconnected (signed in)** | Signed in but not active. Only **Forget** is offered.   |
| **Unavailable**              | Tailscale is not installed on this Booster.             |

## Share with someone (optional)

You can give someone, such as a helper, access to your Booster without sharing your account. In the Tailscale admin
console or your Tailscale app, find this Booster and use **Share** to send an invite link. The person can reach the
Booster only while the share is active, and you can stop sharing at any time.

## Disconnect and Forget

| Button         | When it shows                                           | What it does                                                                                                             |
| -------------- | ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| **Disconnect** | While connected or connecting                           | Pauses remote access and keeps the Booster signed in to your tailnet. The badge changes to **Disconnected (signed in)**. |
| **Forget**     | While connected, connecting or disconnected (signed in) | Removes the Booster from your tailnet and signs it out. You must approve it again the next time you connect.             |

Both ask you to confirm first.

- **Disconnect** opens a **Disconnect Tailscale** dialog.
- **Forget** opens a **Forget this device** dialog: _Removes this device from your Tailscale network. To use Tailscale
  again you must sign in and approve it again._

If you are using the Booster over Tailscale at that moment, the dialog adds a bold warning that this page will stop
responding.

After **Disconnect**, only **Forget** is offered. To bring the Booster back, use **Forget**, then **Connect**, and approve
it again. Use **Forget** whenever you are retiring the Booster or handing it to someone else.

## Troubleshooting

**"Not connected" in AP mode: is something wrong?**

No. In AP mode the Booster usually has no internet connection, so Tailscale cannot reach its servers. Switch to client
mode (see [[Network-Modes]]) and click **Connect** again.

**Connect shows no QR code**

The card shows the reason beneath the buttons. The most common cause is no internet access: check the Booster is in
client mode and that the WiFi network it joined is online, then click **Connect** again.

**The Unavailable badge**

Tailscale is not installed on this Booster. Update it from **Config → System** (see [[Updating]]). If it still says
**Unavailable**, flash a fresh image (see [[Installation]]).

**The card did not update after I approved the device**

After you click **Connect**, the card checks every few seconds for about 3 minutes. If you approved after that, click
**Connect** again, or click **Refresh**.

**Disconnect or Forget failed**

The card says **Disconnect failed.** or **Sign-out failed.** Check the Booster is reachable and not in the middle of a
mode switch, refresh the page and try again.

## Related pages

- [[Network-Modes]]: AP mode, client mode and how to switch
- [[Config-Tab]]: the rest of the Config settings
- [[Getting-Started]]: first-time setup and WiFi
- [[Troubleshooting]]: common problems
