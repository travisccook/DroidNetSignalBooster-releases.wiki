# Getting Started

This guide takes you from a Raspberry Pi with a fresh SD card to a Signal Booster you can open in a browser, joined to
your WiFi, with the features you use switched on.

## Are you setting up a new Booster or updating an existing one?

**New Booster (fresh SD card):** follow the steps below. You flash an image to the SD card first.

**Existing Booster (already running DroidNet):** you do not need an image. Open the web interface, go to **Config →
System**, and click **Check for Updates**. See [[Updating]].

---

## What you need

A Raspberry Pi (Pi Zero 2 W, Pi 3 or Pi 4), a high-endurance microSD card, a power supply, and a computer with an SD card reader.
[[What You Need|What-You-Need]] lists the full kit, including the boards each feature adds, and [[Installation]] has
the image downloads and flashing instructions.

---

## Step 1: Get the image on the SD card

Download the image for your Pi model and flash it to the card. [[Installation]] has every step, for Raspberry Pi
Imager, balenaEtcher and the command line.

---

## Step 2: First boot

1. Put the flashed SD card in the Pi.
2. Connect power.
3. Wait 2 to 3 minutes. On first boot the Pi expands its filesystem and configures itself.
4. The Pi starts its own WiFi hotspot, called an access point (AP).

---

## Step 3: Connect to the Booster

1. On your computer or phone, open the WiFi settings and look for a network named **DroidNet-XXXX**. The **XXXX** is
   the last four characters of the Pi's MAC address, so it is different on every Booster (for example,
   `DroidNet-A1B2`).
2. Join it with the password **droidnet123**.
3. Open a browser and go to `http://192.168.4.1`.

You should see the Signal Booster's Dashboard.

<!-- screenshot:dashboard-first-connection - Dashboard on first connection over the Booster's own hotspot: Access Point mode at 192.168.4.1, the default name droidnet and no optional feature switched on yet (only the always-offered Display and WCB Wizard) -->

![DroidNet dashboard showing system health metrics and service status](images/dashboard-first-connection.png)

---

## Step 4: Put it on your WiFi (optional)

The Booster is reachable on its own hotspot, but joining your home or workshop WiFi means you do not have to leave your
normal network to use it, and lets it get updates from the internet.

1. Open the **Config** tab. In the **Network** section, find the **Wi-Fi Networks** card.
2. Click **Scan**. The networks in range appear under **Available Networks**, with their signal strength.
3. Click your network, enter its password under **Connect to Network**, and click **Connect**.

The Booster switches to client mode and you lose the connection to its hotspot. Join your WiFi on your computer or
phone, then open `http://droidnet.local`. If you gave the Booster another name, use that name in place of `droidnet`
(see [Step 5](#step-5-name-your-booster)).

<!-- screenshot:config-wifi-flow - Wi-Fi Networks card showing Remembered Networks in order with the arrow buttons, and Available Networks after a scan -->

![Wi-Fi Networks card with Remembered Networks and Available Networks lists](images/config-wifi-flow.png)

If the Booster cannot join a remembered network within the connection timeout (60 seconds unless you change it), it
starts its own hotspot again at `192.168.4.1` and shows a **Temporary access-point mode** banner.
[[Network Modes|Network-Modes]] explains AP mode, client mode and how to choose between them.

---

## Step 5: Name your Booster

A new Booster answers at `droidnet.local`. If your droid has more than one Booster, give each its own name in **Config →
Network → Device Name**, so the addresses stay predictable. [[Installation]] and
[[Multi-Booster Droids|Multi-Booster-Droids]] have the details.

---

## Step 6: Change the hotspot password

Every new Booster has the same default hotspot password. In **Config → Network → Access Point Settings**, set your own
password (8 to 63 characters) and, if you like, a name for the hotspot, then click **Save AP Settings**. Changes apply
after a restart. This hotspot is how you get back in when the Booster cannot join your WiFi, so note the new password
down.

---

## Step 7: Turn on the features you use

Each feature starts off, and a feature that is off hides its tab. The one exception is HCR Vocalizer: its switch turns itself on once, the first time the Booster sees an HCR on USB. Open **Config → Features** and use
the **Optional Features** switches:

<!-- screenshot:config-feature-switches - Optional Features card, first row of switches: WCB Management, Comlink Remote Control, Maestro Servo Controller, Victron Smart Shunt and CHiRP Audio Trigger -->

![The first row of the Optional Features switches](images/config-feature-switches.png)

| Switch                       | Tab it shows                 | What it is for                                                                  |
| ---------------------------- | ---------------------------- | ------------------------------------------------------------------------------- |
| **WCB Management**           | [WCB](WCB-Tab)               | Live output, stored commands and backups for your WCBs                          |
| **Comlink Remote Control**   | [Comlink Stats](Comlink-Tab) | Take commands from the Comlink phone app over WiFi                              |
| **Maestro Servo Controller** | [Maestro](Maestro-Tab)       | Pololu Maestro servo boards and their sequences; Cantina Studio opens from here |
| **Victron Smart Shunt**      | [Victron](Victron-Tab)       | Battery monitoring over Bluetooth                                               |
| **CHiRP Audio Trigger**      | [CHiRP](CHiRP-Tab)           | Manage the CHiRP sound card over USB                                            |
| **HCR Vocalizer**            | [HCR](HCR-Tab)               | Back up and browse the HCR vocalizer's SD card over USB                         |
| **SHADOW Button Map**        | [SHADOW](SHADOW-Tab)         | Remap the droid's controller buttons from this Booster                          |
| **HoloFan**                  | [HoloFan](HoloFan-Tab)       | Keep the dome HoloFan's clips here, with previews and play commands             |

Two hardware tabs have no switch. The [[WCB Wizard|WCB-Wizard]] tab is always offered, because it sets up new boards. The [[Display|Display-Tab]] tab appears on its own on every supported Pi model.

WCB Management and Comlink also show a setup card below the switches (**WCB Boards** and **Comlink Output**), and
HoloFan shows one for the fan.

To reorder or hide tabs, click the gear in the header (**Settings**).

---

## What's next?

### Every Booster

- [[Dashboard-Tab]]: system health, services and USB devices at a glance
- [[USB-Devices-Tab]]: view, rename and share the connected boards
- [[Firmware-Tab]]: flash Arduino and ESP32 boards
- [[Serial-Tab]]: monitor and send serial commands
- [[Droid-Tab]]: see and manage every Booster in a droid
- [[Config-Tab]]: network, remote access, features and updates

### Your droid's hardware

Most have a switch in **Config → Features → Optional Features** (see Step 7).

- [[WCB-Tab]] and [[WCB-Wizard]]: Wireless Communication Boards
- [[Maestro-Tab]] and [[Cantina-Studio]]: servos, and servo shows timed to music
- [[HCR-Tab]], [[CHiRP-Tab]], [[HoloFan-Tab]], [[Display-Tab]], [[Victron-Tab]], [[SHADOW-Tab]] and [[Comlink-Tab]]
- [[Automating-with-WCB-Commands]]: start sequences, videos and more from a line of text on the WCB bus

### Learn more

- [[Network-Modes]]: AP mode and client mode, fallback, and remembered networks
- [[Remote-Access]]: reach the Booster from anywhere with Tailscale
- [[Updating]]: keep the Booster up to date
- [[Troubleshooting]]: common problems and fixes

---

## Quick reference

| Item                     | Value                                                         |
| ------------------------ | ------------------------------------------------------------- |
| Hotspot name             | `DroidNet-XXXX` (XXXX = last 4 characters of the MAC address) |
| Default hotspot password | `droidnet123`                                                 |
| Hotspot address          | `http://192.168.4.1`                                          |
| Address on your WiFi     | `http://droidnet.local`, or the name you gave the Booster     |
| SSH                      | `root` / `droidnet`                                           |
| Supported Pi models      | Pi Zero 2 W, Pi 3, Pi 4                                       |

> **Security reminder:** the default hotspot password is the same on every new Booster. Change it in **Config → Network →
> Access Point Settings** before you use the droid anywhere shared.

---

## Join the community

Have questions? Want to share your build?

**[Join the Bluegrass Droidworks Discord](https://discord.gg/SV9N6MX7xR)**

The Discord is the best place to get help, share feedback, show off your droid builds and collaborate on new features.

---

## Related pages

- [[Installation]]: flashing the image
- [[Network-Modes]]: AP mode, client mode and fallback
- [[Config-Tab]]: all Booster settings
- [[Updating]]: software updates
- [[Troubleshooting]]: common issues
- [[Remote-Access]]: secure remote access with Tailscale
