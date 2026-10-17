# WCB Wizard

The WCB Wizard configures a Wireless Communication Board (WCB) and updates its firmware, from the Signal Booster.

## What it does

The WCB Wizard is an embedded copy of [Greg Hulette's WCB Wizard](https://github.com/greghulette/Wireless_Communication_Board-WCB), the release for WCB firmware 7.0.1, with DroidNet's changes so it works from the Booster. Greg's repository is the authoritative source for WCB configuration, port mapping, ESP-NOW settings and the Wizard's workflow. This page covers only what is different on the Booster.

<!-- screenshot:wcb-wizard-overview - WCB Wizard tab open showing a board card with Hardware Version dropdown, Software Version, and Connect control -->

![WCB Wizard tab showing the WCB 1 board card with its Hardware Version dropdown, Software Version and Connect button](images/wcb-wizard-overview.png)

What the Wizard does differently here:

- **The Booster is the serial port.** You plug the WCB into the Booster, not into your computer. The Wizard connects to the board through the Booster, and **Connect** offers a list of the Booster's serial devices (likely WCBs first).
- **It works from any browser.** The Wizard does not need Chrome or Edge, because it does not use your browser's own serial support. Sharing one board's port across browser tabs is not offered.
- **Firmware comes from the Booster.** The firmware is Greg's own, unmodified, from a store on the Booster, and the Booster does the flashing, so it needs no internet connection.

The **WCB Wizard** tab is always offered, whether or not **WCB Management** is switched on in [[Config-Tab]]. That switch controls the [[WCB-Tab]], not the Wizard. You can hide the tab in **Settings**.

## What you need

- A Signal Booster (see [[What-You-Need]]).
- A WCB, hardware version 1.0, 2.1, 2.3, 2.4, 3.1 or 3.2, connected to the Booster by USB. A WCB that is on the ESP-NOW mesh but not plugged into the Booster can be reached wirelessly through one that is (see [Boards you reach wirelessly](#boards-you-reach-wirelessly)).
- The WCB firmware store on the Booster. Booster images and update packages include it.

## Set it up

1. Click **WCB Wizard** in the navigation bar. The first time you open it in a visit, it loads its serial connection, which takes a moment.
2. Click **Connect** on a board's card and pick the WCB from the list.
3. Check **Hardware Version** (see below), then use the Wizard as Greg describes.

If the Booster has no WCB firmware, an amber banner above the Wizard says **WCB firmware not installed on this device**. Configuration and serial features still work, but **flashing is unavailable** until firmware is added. Installing a DroidNet update package fixes it: see [[Updating]]. A banner can also say firmware is installed for only some board types, and that flashing the others will fail.

<!-- screenshot:wcb-wizard-fw-not-installed-banner - Amber banner above the wizard iframe reading "WCB firmware not installed on this device" -->

![Amber warning banner: WCB firmware not installed on this device — flashing is unavailable](images/wcb-wizard-fw-not-installed-banner.png)

### Hardware version

Every WCB has a version number silkscreened on the PCB, marked **VER:** (for example, `VER:2.4`). Pick the matching entry from the **Hardware Version** dropdown on the board's card. The Wizard will not flash until you have picked one.

<!-- screenshot:wcb-wizard-hw-version-select - Hardware Version dropdown expanded showing all six revisions and the LED Pin selector for 3.1/3.2 -->

![Hardware Version dropdown showing 1.0, 2.1, 2.3, 2.4, 3.1, 3.2 options with LED Pin selector visible for 3.1/3.2](images/wcb-wizard-hw-version-select.png)

| Version | Board | Chip |
| --- | --- | --- |
| 1.0 | LilyGo T7 V1.5 | ESP32 (classic) |
| 2.1 | Custom Board | ESP32 (classic) |
| 2.3 | Custom Board | ESP32 (classic) |
| 2.4 | Custom Board | ESP32 (classic) |
| 3.1 | ESP32-S3 | ESP32-S3 |
| 3.2 | ESP32-S3 | ESP32-S3 |

Versions 3.1 and 3.2 also show an **LED Pin** choice (the NeoPixel pin). The default is 38, with 48 and 47 as common alternatives, or **Other…** for a pin number.

## Everyday use

### Updating firmware

The **Software Version** shows what the board runs. When the firmware on the Booster is newer, a **⬆ Update FW** button appears. The **↻** button next to the version checks again.

| Button | What it does | Notes |
| --- | --- | --- |
| **⬆ Update FW** | Writes the new app and keeps the board's settings. If the board's partition layout is out of date, it updates that too, still keeping the settings. | Needs a direct USB connection |
| **⬆ OTA** | Writes the new app without the BOOT button, reset or download mode. Over USB if the board is connected directly, wirelessly over ESP-NOW if you reached it through another board. | Works for both |
| **🏭 Factory Reset** | Opens a window with two choices (below). | Needs a direct USB connection |

**Factory Reset** offers:

- **Erase NVS + Load Fresh Firmware** erases every stored setting (baud rates, MAC octets, ESP-NOW password, WCB number, hardware version, sequences and Kyber config) and flashes the firmware again. It is a true clean slate.
- **Erase NVS Only** erases the settings and keeps the firmware. The board restarts with factory defaults.

The checkbox **Push current configuration after flashing** applies the Wizard's current configuration to the board once a firmware flash finishes. It applies to the firmware choice only.

### Stored commands and older firmware

WCB 7.0.1 keeps stored commands in a new store that older firmware cannot read. If the Booster put 7.0.1 on a board and you then write older firmware to it, the Wizard asks you to confirm first, because the board would then show none of them. A factory reset is never asked about, since it erases them anyway. [[Adding-DroidNet-to-Your-Droid]] explains the move to 7.0.1.

### Boards you reach wirelessly

Boards on the mesh that are not plugged into the Booster can be reached through one that is. **Connect** on a free board slot offers **Remote via WCB n**, which pulls and pushes configuration wirelessly. Such a board cannot use **⬆ Update FW** or **🏭 Factory Reset**; a message tells you to connect it by USB. **⬆ OTA** does work for it.

### While the Wizard is connected

While the Wizard is connected to a board, that board's always-on features pause: Live Output, Comlink, stream and Display triggers, flourishes, lockout tokens, the Victron responder, the SHADOW button map and the HoloFan link. The [[WCB-Tab]] says **Paused (WCB Wizard)** for the board. Disconnect in the Wizard when you finish, and they resume.

Use the Wizard's **Stored Sequences** for the same stored commands the [[WCB-Tab]] edits.

## Troubleshooting

**Flashing does nothing, or the Wizard says to select the hardware version.** Pick the **Hardware Version** that matches the **VER:** on your board.

**The Booster refuses with a chip mismatch.** It reads the connected chip first. If it is not the chip your hardware version needs (or is not a WCB chip at all), it stops with a message like "Connected chip is … but … firmware was selected". Select the correct hardware version and try again.

**Update FW says it could not read the board's partition table.** Reconnect the board and try Update again. If it still cannot be read, use Factory Reset, which erases the settings, so back the board up on the [[WCB-Tab]] first.

**Flashing is unavailable.** The firmware store is empty or partial. See the amber banner above.

**Update FW and Factory Reset refuse.** The board is connected wirelessly. Connect it to the Booster by USB.

**Live Output on the WCB tab is silent.** The Wizard may still be connected to the board. Disconnect in the Wizard.

## Related pages

- [[WCB-Tab]]: sending commands, stored commands, backups and the setup check
- [[Firmware-Tab]]: flashing Arduino and ESP32 firmware by file upload
- [[Config-Tab]]: switching the WCB feature on and setting up always-on
- [[Adding-DroidNet-to-Your-Droid]]: moving a board to WCB 7.0.1
- [[Troubleshooting]]: WCB and firmware flashing problems
