# WCB Wizard

The WCB Wizard is an embedded copy of [Greg Hulette's WCB Wizard](https://github.com/greghulette/Wireless_Communication_Board-WCB) (branch HCR_Integration), included in DroidNet for convenience and offline flashing. Greg's project is the authoritative source for WCB configuration documentation.

> **Note:** Greg's upstream repository is the primary reference for WCB setup, port mapping, ESP-NOW configuration, and general wizard workflow. This page covers only the DroidNet-specific differences.

<!-- screenshot:wcb-wizard-overview - WCB Wizard tab open showing a board card with Hardware Version dropdown, Software Version, and Connect control -->
![WCB Wizard tab showing a connected board with Hardware Version dropdown and flash controls](images/wcb-wizard-overview.png)

## Opening the WCB Wizard

The WCB Wizard tab appears automatically in the navigation bar as long as the device responds to the WCB configuration endpoint (which it always does on a standard DroidNet image). The WCB Wizard is independent of the **WCB Management** feature toggle in [[Config-Tab]] > Feature Management — that toggle controls the WCB commands and monitoring tab, not the Wizard. Click **WCB Wizard** in the navigation bar to open it.

The wizard loads inside an embedded panel at `/wizard/`. The first time you open the tab in a session, the wizard initialises its serial bridge — this takes a moment.

> **Note:** The WCB Wizard requires **Chrome or Edge**. Safari and Firefox do not support the Web Serial API that the wizard uses to communicate with connected boards.

## Offline Firmware Store

DroidNet ships with a local copy of Greg's WCB firmware (currently built from the HCR_Integration branch). When you flash a board, the firmware is loaded from this on-device store — no internet connection is required.

If firmware is not yet installed on your device (for example, after a manual OS install rather than a standard image flash), a banner appears at the top of the WCB Wizard tab:

<!-- screenshot:wcb-wizard-fw-not-installed-banner - Amber banner above the wizard iframe reading "WCB firmware not installed on this device" -->
![Amber warning banner: WCB firmware not installed on this device — flashing is unavailable](images/wcb-wizard-fw-not-installed-banner.png)

> **WCB firmware not installed on this device.** Configuration and serial features still work, but **flashing is unavailable** until firmware is added. This is resolved automatically when you install a DroidNet update package from the [[Updating]] page.

## Hardware Version — Brick Safety

> **Warning:** Always select the correct hardware version for your board before flashing. Selecting the wrong version can brick the board.

Every WCB has a version number silkscreened on the PCB, marked **VER:** (for example, `VER:2.4`). Use that number to pick the correct entry from the **Hardware Version** dropdown on the board's card.

<!-- screenshot:wcb-wizard-hw-version-select - Hardware Version dropdown expanded showing all six revisions and the LED Pin selector for 3.1/3.2 -->
![Hardware Version dropdown showing 1.0, 2.1, 2.3, 2.4, 3.1, 3.2 options with LED Pin selector visible for 3.1/3.2](images/wcb-wizard-hw-version-select.png)

The available hardware versions are:

| Version | Chip |
|---------|------|
| 1.0 | ESP32 (classic) |
| 2.1 | ESP32 (classic) |
| 2.3 | ESP32 (classic) |
| 2.4 | ESP32 (classic) |
| 3.1 | ESP32-S3 |
| 3.2 | ESP32-S3 |

Versions 3.1 and 3.2 also expose a **LED Pin** selector (NeoPixel GPIO, default 38).

**Classic ESP32 boards (versions 1.0 through 2.4):** the bootloader lives at address `0x1000`. If the ESP32-S3 firmware (which uses address `0x0`) were written to one of these boards, it would brick it. DroidNet's flasher refuses to proceed unless a recognised hardware version is selected, preventing this accident.

## Flash Operations

Two flash buttons are available once a board is connected via USB:

| Operation | What it does | When to use |
|-----------|-------------|-------------|
| **⬆ Update FW** | Flashes the app partition only — bootloader and settings (NVS) are preserved | Normal firmware updates; safest option |
| **🏭 Factory Reset** | Opens a modal with two choices (see below) | Clean slate / troubleshooting |

> **Note:** Both operations require a **direct USB connection**. Boards reached over the wireless relay cannot be flashed remotely — you will see a toast notification if you attempt it.

### Factory Reset Options

The Factory Reset modal offers:

- **Erase NVS + Load Fresh Firmware** — wipes all stored settings and re-flashes the latest firmware. Use this for a true clean slate.
- **Erase NVS Only** — wipes all stored settings but keeps the existing firmware. The board reboots with factory defaults.

An optional checkbox, **Push current configuration after flashing**, re-applies the wizard's current config to the board automatically after a firmware flash completes.

## Related Pages

- [[WCB-Tab]] — Sending commands, stored commands, backups, and the always-on listener
- [[Firmware-Tab]] — Flashing Arduino and ESP32 firmware via file upload
- [[Config-Tab]] — Enabling the WCB feature and configuring the always-on listener
- [[Troubleshooting]] — Common WCB and firmware flashing issues
