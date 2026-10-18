# Droid Tab

The Droid tab is one place to see every Signal Booster in your droid, update them together, flash firmware to boards on several of them at once, and read which WCBs and devices make up the droid.

## What it does

When a droid carries more than one Signal Booster, for example a body Booster and a dome Booster, the Droid tab lets you:

- see each Booster's health, Pi model, network mode, load, uptime and USB device count at a glance
- check for updates and install them on all Boosters in one go
- flash the same firmware file to matching boards plugged into different Boosters
- see the droid's WCBs and the devices announced on their serial ports (the WDP card)

<!-- screenshot:droid-overview - Droid tab with the Devices card showing several Boosters, one offline, with This, AP and Client badges, version markers and the Update All button -->

![Droid tab showing all Signal Boosters in a single aligned table](images/droid-overview.png)

The tab lists the Boosters it finds on the network, and remembers the ones it has seen before. For how Boosters find each other, how they share one hotspot and how a whole droid is set up, see [[Multi-Booster-Droids]]. This page covers the tab itself.

### Which Boosters appear

The Droid tab finds Boosters over the network with mDNS, the same system that makes `droidnet.local` work. A Booster appears when this Booster can see it on the same network. That includes:

- Boosters on your home or shop WiFi
- Boosters that joined the lead Booster's hotspot, and the lead itself, which is in access point mode (its row carries an **AP** badge)

A Booster that has started its own hotspot with no other Booster joined to it is on a network of its own, so the others cannot see it. [[Multi-Booster-Droids]] explains the hotspot and how to put every Booster on it, and [[Network-Modes]] covers access point and client mode.

## Switching between Boosters

You switch Boosters with the **device selector** at the top left of the header, on every tab. It is not part of the Droid tab.

1. Open the selector next to the DroidNet title. It lists the Boosters found on the network by name. The **↻** button next to it scans again.
2. Choose a Booster. The browser opens that Booster's web interface.

With **Preserve tab on device switch** on (the default), you land on the same tab you were using. With it off, you land on the Dashboard. The switch is in **Settings** (the gear in the header); see [[Web-Interface]]. Your light or dark theme choice is carried over to the other Booster.

## The Devices card

The Devices card has one row for each Booster. Its header has:

- a count of the Boosters that are online
- **Refresh**, which scans the network again
- **Check for Updates**
- **Update All**, which appears when at least one online Booster has an update waiting

### Online Boosters

| Column       | What you see                                                                                                                                                                                                                                                    |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Device**   | The Booster's name, a status dot, and badges (below)                                                                                                                                                                                                            |
| **Model**    | The Pi model, for example Pi 4, Zero 2 or Pi 3                                                                                                                                                                                                                  |
| **Version**  | The installed version. A green check means up to date. An up-arrow button means an update is available (a version you dismissed on that Booster counts); press it to update that one Booster. No mark means the Booster has not checked recently enough to say. |
| **CPU**      | A bar and percentage. It is an estimate worked out from the Booster's load, not a direct reading. The bar turns yellow at 50% and red at 80%.                                                                                                                   |
| **Uptime**   | How long the Booster has been running                                                                                                                                                                                                                           |
| **USB**      | How many USB devices are plugged into it                                                                                                                                                                                                                        |
| **Features** | A badge for each feature that is on: Comlink, VH (VirtualHere running), Maestro (a Maestro connected), WCB (an always-on listener running), Victron                                                                                                             |

The badges beside a Booster's name:

| Badge                | Meaning                                                                                              |
| -------------------- | ---------------------------------------------------------------------------------------------------- |
| **This**             | The Booster you are connected to                                                                     |
| **AP** or **Client** | Whether it is running its own hotspot or has joined a WiFi network                                   |
| **droidnet.local**   | This is the Booster that answers the shared name `droidnet.local`                                    |
| **WiFi crashed**     | Its WiFi driver has stopped and cannot restart itself. Power-cycle the droid to restore its hotspot. |
| **Name in use**      | Another device on the network answers to this Booster's name (see below)                             |

### Names

Each Booster is listed under its own name, the one set in **Config → Network → Device Name** (see [[Config-Tab]]). If the network software has renamed a Booster to a numbered name such as `droidnet-2`, the Droid tab still lists it under its real name.

When another device really does answer to a Booster's name, the Booster keeps answering at the numbered name and its row shows **Name in use**. Hover over the badge to see the other device's address. Rename one of the two devices to clear it. [[Installation]] has the details.

Give each Booster of a droid its own name before you add it. It keeps the Device column meaningful and avoids name clashes.

### Offline Boosters

A Booster that the tab has seen before but cannot reach now shows a short row with its name and **Last seen** with how long ago ("2h ago"), or "Never connected".

If the address it was last seen at now answers as a different Booster, the row says "Now answers as" and the new name, and suggests removing the entry if the Booster was renamed.

An offline row has a trash button (**Remove from list**). It asks first, with a **Remove** button, then deletes the entry from the list. It is added back by itself if that Booster comes online again.

## Software updates

**Check for Updates** asks every online Booster for its version and compares it with the latest public release. The Version column then shows a check or an up-arrow for each. If a Booster cannot be reached during the check, its earlier answer is kept rather than cleared, and the message names the Boosters that could not check ("A Booster needs internet (Client Mode) to reach the update server"); Update All stays when a kept mark is an up-arrow. When you open the tab, it also asks each Booster for an automatic check, at most once every ten minutes, and a Booster checks only when its own **Check automatically** setting says one is due; otherwise it answers with what it already knows.

The marks follow these rules:

- An up-arrow when the Booster knows a newer version (a dismissed one too), or when the release list this Booster read when the tab opened or refreshed has one.
- A green check when that release list shows it current. Without a list, a green check when the Booster's last check found nothing newer and was within its interval.
- Otherwise no mark, and the earlier mark is kept while the version is unchanged.

There is no release list when this Booster is offline or set to **Never**. Under Never it does not read the list at all, so the marks come only from each Booster's own answer and from **Check for Updates**. Each Booster checks for and downloads the release itself, so do this while the Boosters are on a WiFi network with internet, not on the lead's hotspot. See [[Updating]].

### Update one Booster

Press the up-arrow in that Booster's Version column. It asks you to confirm, because the Booster restarts; if it is the Booster serving this page, the page reconnects when it is back. A progress bar appears under the row. If an update fails, the row shows the error and a **Retry** button; other Boosters carry on independently.

### Update all Boosters

**Update All** asks you to confirm, then starts the update on every online Booster that has one. The updates start a fraction of a second apart and then run side by side. While they run:

- the card header shows "Updating 1/2" with a progress bar
- each Booster being updated has its own progress bar under its row
- **Stop tracking** hides the progress here. It does not cancel anything: updates that have started carry on, and the Boosters restart on their own.

When all of them finish you get a message: "All 2 devices updated successfully", or how many succeeded and failed. See [[Updating]] for how updates work.

## The WDP card

The card **WDP: the droid's boards** shows the droid's WCBs and what is plugged into their serial ports, without anyone typing it in. WDP is Greg Hulette's Wireless Discovery Protocol: every WCB in the droid announces itself over the ESP-NOW mesh, and a WCB can describe all the others. The card is read-only.

<!-- screenshot:droid-wdp-card - WDP card with three WCBs, their serial ports, the devices announced on them and a Mesh clients strip -->

![WDP card with three WCBs, the boards announced on their serial ports and one mesh client](images/droid-wdp-card.png)

It reads one WCB that is plugged into this Booster, only when you open the Droid tab or press the card's **Refresh**. It never asks in the background. The line under the heading says which WCB answered and how long ago ("As heard by WCB 1 (c2-body) · 12 s ago").

What it needs:

- a WCB plugged into this Booster with a running always-on listener: **Always-on** turned on for it in **Config → Features → WCB Boards** (see [[WCB-Tab]]), and the Booster restarted since. A Booster with no WCB asks another Booster in the droid instead.
- WCB firmware that has WDP, which is 6.2 or later. The WCB firmware DroidNet ships is Greg Hulette's 7.0.1. Older firmware says it does not know the command.
- WDP switched on in the WCB. If it is off, the card says so and names the command that turns it on (`?WDP,ON`).

Each WCB gets a card of its own:

| Part               | What it shows                                                                                                                                                                                                  |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Title**          | The WCB's number, its alias if it has one, and the Booster it is plugged into                                                                                                                                  |
| **Details**        | Its firmware, its hardware version, and **live**, **not heard for** a time, or **this board** for the WCB that answered                                                                                        |
| **Ports S1 to S5** | The device announced on each serial port: its type, firmware and when it was last heard, or "not heard lately" if it is remembered but quiet. A port with nothing announced is grouped as "nothing announced". A label set on the WCB for a port is shown too, so a labelled port appears even when nothing announces on it. |
| **Maestro**        | Any Maestro on that WCB, with its ID and baud rate                                                                                                                                                             |

Below the WCB cards a **Mesh clients** strip lists boards that are on the mesh without being a WCB, for example a HoloLifter, with their firmware and whether they are live.

A device shows up in a port's list only when its firmware announces itself to its WCB. The PSI Pro, FlthyHPs and R-Series logic boards that run DroidNet's firmware do; a device whose firmware does not announce itself does not appear. See [[What-You-Need]] for the hardware.

If the WCB is busy (the WCB Wizard has its port open, or a backup or restore is running) the card shows the last picture with a note to try again in a moment. If no WCB can be reached it says "No WCB reachable from this Booster."

## Multi-Device Firmware Flash

This card flashes the same firmware file to matching boards plugged into several Boosters in one go.

<!-- screenshot:droid-multi-flash - Multi-Device Firmware Flash card showing grouped USB targets with ESP32 badge, device count, per-Booster checkboxes, and Flash Selected button -->

![Multi-Device Firmware Flash card with a grouped ESP32 target and per-Booster location checkboxes](images/droid-multi-flash.png)

1. **Choose the firmware file** (`.bin` or `.hex`). DroidNet works out the board type from the file: `.hex` or Intel HEX text is Arduino, and a `.bin` that starts with the ESP32 marker byte is ESP32. Anything else is refused as an unknown firmware type.
2. **Review the targets.** DroidNet looks at the USB serial devices on every online Booster and groups the compatible ones by device name. A Booster's custom device names (set on its USB Devices tab) label and group the targets when it has them; if a Booster does not answer quickly, its boards are listed under their automatic names. Which boards are offered, and the **ESP32** or **Arduino** badge, come from each board's automatic name, USB vendor and type, never from a custom name. A Maestro or Pico is not offered, whatever you named it. Each group shows the name, an **ESP32** or **Arduino** badge, a device count, and one checkbox per Booster and port, for example `c2-body /dev/ttyUSB0`.
3. **Tick the boards** you want.
4. **Press Flash Selected.** It asks you to confirm, listing the boards, and warns you not to unplug them until it finishes. Flashing then runs on all ticked boards at once, each with its own elapsed time. A failed board shows its error and a **Retry** button without affecting the others.

Don't flash a WCB from this card: it does not keep the WCB's settings or firmware channel, and a WCB on a CP210x adapter is listed here like any other ESP32. Update a WCB from the [[WCB-Wizard]].

## Related pages

- [[Multi-Booster-Droids]]: how Boosters find each other, share a hotspot and work together
- [[Config-Tab]]: name each Booster, set the droid WiFi role, switch features on
- [[Network-Modes]]: access point and client mode
- [[Updating]]: how updates work
- [[Web-Interface]]: the header device selector and Settings
- [[USB-Devices-Tab]]: USB devices on one Booster
