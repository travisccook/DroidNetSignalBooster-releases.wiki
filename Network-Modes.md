# Network Modes

A Signal Booster is always in one of two network modes: **AP mode** (access point), where it makes its own WiFi
hotspot, or **client mode**, where it joins a WiFi network that already exists. This page explains both, how a Booster
moves between them, and how remembered networks work. If your droid has more than one Booster, read
[[Multi-Booster Droids|Multi-Booster-Droids]] as well.

You manage everything here in the **Config** tab, in the **Network** section.

<!-- screenshot:config-network-status - Config tab Network section: Current Status card with the Mode badge, address, IP address and the mode-switch button -->

![Config tab Network section showing the Current Status card with the mode and the button that switches it](images/config-network-status.png)

## AP mode (access point)

A new Booster starts in AP mode. It makes its own WiFi network, and any phone, laptop or other Booster can join it.

| Setting             | Value                                                         |
| ------------------- | ------------------------------------------------------------- |
| Network name (SSID) | `DroidNet-XXXX` (XXXX = last 4 characters of the MAC address) |
| Default password    | `droidnet123`                                                 |
| IP address          | `192.168.4.1`                                                 |
| Web interface       | `http://192.168.4.1`                                          |

**Use AP mode for:**

- First-time setup
- A place with no WiFi network
- Portable or field use
- Getting back in when something else has gone wrong

### Change the hotspot name and password

Open **Config → Network → Access Point Settings**.

- **Network Name (SSID):** tick **Use the default name** to keep `DroidNet-XXXX`, or untick it and type a name of your
  own (up to 32 characters).
- **Password:** 8 to 63 characters, letters, numbers and symbols, but no accents or emoji. **Show** reveals what you
  typed.
- Click **Save AP Settings**. Changes apply after a restart.

This hotspot is how you reach the Booster when it cannot join your WiFi, so write down the password you set.

The card also shows a **Hotspot program** line: **patched (iPhone-safe)**, **standard** or **unknown**. The patched
program ignores the phone queries that can crash the Pi's WiFi driver. If yours says **standard**, avoid tapping the
info button for the hotspot on an iPhone.

## Client mode

In client mode the Booster joins your WiFi, and you reach it by name on that network.

| Setting       | Value                                                                    |
| ------------- | ------------------------------------------------------------------------ |
| IP address    | Assigned by your router (DHCP)                                           |
| Default name  | `droidnet`                                                               |
| Web interface | `http://droidnet.local`, or `http://<name>.local` once you have named it |

**Use client mode for:**

- A permanent installation
- Remote access (see [[Remote Access|Remote-Access]])
- Several Boosters on the same network
- Internet access, which update checks need

### Name your Booster

Open **Config → Network → Device Name**, type a name (letters, numbers and hyphens, up to 32 characters), and click
**Update Name**. A dialog tells you the new address and warns that the old one stops working, so bookmarks and other
Boosters in the droid may need updating. **Reset Default** goes back to the automatic name.

The hotspot name does not change when you rename the Booster. It always stays the MAC-based `DroidNet-XXXX` unless you
set your own under **Access Point Settings**.

### Two Boosters with the same name

A new Booster is called `droidnet`. If you put a second Booster on the same network, the one that arrives later
renames itself to the next free number (`droidnet-02`, then `droidnet-03`) and keeps that name. This changes its address
but not its hotspot name. [[Installation]] describes what happens on the first boot.

To avoid surprises, give every Booster a unique name before they share a network. The [[Droid-Tab]] lists every Booster
by name, and marks a Booster **Name in use** when another device on the network answers to the same name.

### If the name does not open

Your computer or phone has to resolve `<name>.local` for the address to work. If it does not, open the Booster by its IP
address instead. You can find it in your router's list of connected devices, or in **Config → Network → Current
Status** (the **IP Address** row) when you can reach the Booster another way.

One Booster also answers to `droidnet.local` as a shared address, which is useful when you only have one. The
[[Droid-Tab]] marks the Booster that answers it with a **droidnet.local** badge. With several Boosters, use each one's
own name.

## Switching modes

The **Current Status** card shows the **Network** you are on, the **Address**, the **IP Address** and the **Mode**, and
one button that switches to the other mode.

### Client mode to AP mode

1. Open the Booster's web interface.
2. In **Config → Network → Current Status**, click **Switch to AP Mode**.
3. Read the dialog and confirm. The Booster stays in AP mode, even after power cycles, until you switch it back.

The Booster drops off your WiFi, and the page sends you to `http://192.168.4.1`. Join the Booster's `DroidNet-XXXX`
hotspot to keep using it.

### AP mode to client mode

There are two ways.

- **Join a new network.** In the **Wi-Fi Networks** card, click **Scan**, click a network under **Available Networks**,
  enter its password under **Connect to Network** and click **Connect**. The Booster switches to client mode and
  connects.
- **Use a network it already remembers.** Click **Switch to Client Mode**. The dialog names the network the Booster will
  try first and the address to open afterwards, and says that if no remembered network is in range the Booster returns
  to AP mode after the connection timeout.

**Switch to Client Mode** refuses to go if the Booster has no remembered networks. It tells you to add one under
**Wi-Fi Networks** first, because otherwise it would only fall back to AP mode again.

When the Booster leaves AP mode, this page stops responding. Join your WiFi on your computer or phone, then open the
Booster by its name.

## When the Booster cannot join your WiFi

If a Booster set to client mode cannot join any remembered network within the connection timeout, it falls back to AP
mode so you can still reach it. A banner appears at the top of every tab:

> **Temporary access-point mode.** The reason the Booster could not join, then: _It is running its own access point
> until you choose what to do._

The header also shows **Access Point (fallback)** in place of the usual **WiFi:** and your network's name.

The banner offers two choices.

| Button                          | What it does                                                                                                                                                                                                                                                                    |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Stay in AP mode permanently** | After you confirm, the Booster stays in AP mode, even after power cycles, until you switch it back to client mode. It stops trying your remembered networks.                                                                                                                    |
| **Retry WiFi**                  | After you confirm, the Booster stops its hotspot and tries your remembered networks now and after power cycles. This page disconnects; reconnect on your WiFi at the Booster's name, or rejoin its hotspot if it falls back again.  |

If you chose **Stay in AP mode permanently** earlier and now want your WiFi back, use **Switch to Client Mode** in
**Current Status** (the banner is gone by then).

### Connection timeout

The **Wi-Fi Networks** card ends with a **Fallback to Access Point** section. **Connection timeout (seconds)** sets how
long the Booster tries before it starts its own hotspot. It is 60 by default and can be 10 to 300. Click **Save
Timeout** after you change it.

A shorter timeout means a quicker fallback when you are away from home. A longer one helps on a slow or busy network.
On a Booster with a Droid WiFi role, the role sets this value and a note under the field says so. See
[[Multi-Booster Droids|Multi-Booster-Droids]] for the numbers.

### WiFi driver crashed

If a banner says **WiFi driver crashed**, the Booster's WiFi driver has crashed and cannot recover by itself. Power-cycle
the droid to restore its hotspot. The [[Droid-Tab]] shows a **WiFi crashed** badge on that Booster.

## Remembered networks

The **Wi-Fi Networks** card lists the networks the Booster remembers, under **Remembered Networks**. In client mode it
tries them in order, top first.

<!-- screenshot:config-wifi-flow - Wi-Fi Networks card showing Remembered Networks in order with the arrow buttons, and Available Networks after a scan -->

![Wi-Fi Networks card with the Remembered Networks list in try order and Available Networks from a scan](images/config-wifi-flow.png)

- Each row shows its place in the order, the network name, and whether it is **Connected**, **In range** or **Not in
  range** (**Saved** while the Booster is in AP mode).
- Use the **Try earlier** and **Try later** arrows to change the order. They appear when you have more than one network.
  A network you add later is tried after the ones you ordered.
- In client mode, **Connect** appears on a network that is in range and not already connected. It joins that network without asking
  for the password again.
- **Forget** removes the network, after a confirmation that says you will need to enter the password again to reconnect.
- **Scan** lists the networks in range under **Available Networks**. Click one to open the **Connect to Network** form.

## Remote access

Tailscale lets you reach a Booster over the internet from anywhere. It needs client mode with a working internet
connection. [[Remote Access|Remote-Access]] walks through it.

## More than one Booster

At home, every Booster in a droid joins your WiFi. Away from home, you do not want each Booster making its own hotspot
and your phone joining one per Booster. The **Droid WiFi role** card (**Config → Network**) solves that: one Booster, the
lead, makes the droid's hotspot and the others, the members, join it. [[Multi-Booster Droids|Multi-Booster-Droids]]
explains how to set it up, what the lead and members wait for, and what each member status means.

## Troubleshooting

- **Can't find the Booster:** see [[Troubleshooting]], which covers a missing hotspot, a page that will not load, and
  losing access after switching modes.
- **Tailscale says "Not connected" in AP mode:** see [[Remote Access|Remote-Access]].
- **Several Boosters unreachable or missing:** see [[Troubleshooting]] and [[Multi-Booster Droids|Multi-Booster-Droids]].

## Related pages

- [[Config-Tab]]: the rest of the Config settings
- [[Getting-Started]]: first-time setup
- [[Droid-Tab]]: find and manage every Booster in a droid
- [[Multi-Booster Droids|Multi-Booster-Droids]]: one hotspot for the whole droid
- [[Remote Access|Remote-Access]]: Tailscale
- [[Troubleshooting]]: common connection problems
- [[Updating]]: software updates; checking for one needs client mode and internet
