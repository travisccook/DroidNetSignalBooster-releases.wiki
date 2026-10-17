# Web Interface Overview

The Signal Booster's web interface gives you every feature in a browser, so there is nothing to install. Open it at `http://192.168.4.1` when you are on the Booster's own hotspot, or at `http://[name].local` when the Booster is on your WiFi.

## What it does

Every page has the same layout: a **header** across the top, a row of **warning banners** that appear only when something needs attention, a **navigation bar** of tabs, and the tab you are on.

<!-- screenshot:home-hero-overview - Full app: the header with the device selector and status pills, and the navigation bar with every optional feature's tab on and Dashboard active -->

![DroidNet Signal Booster web interface showing the header and navigation tabs](images/home-hero-overview.png)

The tab you are on is kept in the address (`?tab=`), so you can bookmark a tab, reload it, and use the browser's Back and Forward buttons to move between tabs. The navigation bar stays at the top of the screen as you scroll.

## Header

From left to right the header holds:

- **DroidNet** and the **device selector**, a menu of every Signal Booster found on the network by name. The **↻** button next to it scans again. Choosing a Booster opens that Booster's interface. This is how you move between the Boosters in a droid; see [[Droid-Tab]].
- **Controller battery:** a small battery chip that appears while the droid's SHADOW controllers report a battery level. It shows the Foot and Dome controllers, changes colour when a battery is low or critical, and opens the [[SHADOW-Tab]] when pressed.
- **Battery percentage:** the charge of the Victron SmartShunt, once the [[Victron-Tab]] has a reading. It changes colour below 40% and again below 20%, greys out when readings stop arriving, and shows `!` if Bluetooth is unavailable. Pressing it opens the Victron tab.
- **Update badge:** an amber "Update" badge with the new version appears when a newer release is available. Pressing it opens the update section in [[Config-Tab]].
- **Online or Unreachable:** shows whether your browser can reach the Booster. It checks every 15 seconds. After two missed answers in a row it turns red and reads **Unreachable**; hover over it to see when the Booster stopped answering. A Booster that is simply restarting recovers on its own.
- **Network mode:** **Access Point** when the Booster hosts its own WiFi, **Access Point (fallback)** when it fell back to a hotspot after failing to join your WiFi, or **WiFi: [network name]** when it has joined a network. While the Booster is unreachable it reads **Mode unknown**.
- **Comlink View:** a link to the phone remote page. See [[Comlink-Tab]].
- **Logs** and **Console:** developer pages that appear only when the Booster is in debug mode.
- **Settings** (the gear): see below.

## Warning banners

A banner appears below the header when something needs attention, and goes away when it is fixed. Several can show at once.

| Banner                             | When it shows                                                                                                                   | What to do                                                                 |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| **Temporary access-point mode**    | The Booster could not join a saved WiFi network and is running its own hotspot instead.                                         | **Stay in AP mode permanently**, or **Retry WiFi**. See [[Network-Modes]]. |
| **WiFi driver crashed**            | The Booster's WiFi hardware has stopped and cannot restart itself.                                                              | Power-cycle the droid to restore the hotspot.                              |
| **WCB always-on attention needed** | A WCB's always-on listener cannot open its device: it may be unplugged, moved to another USB port, or now owned by the Maestro. | **Fix always-on settings** opens them in Config. See [[WCB-Tab]].          |
| **HCR in File Access mode** | An HCR maintenance session is running, so the HCR is silent while DroidNet works on its SD card. | **Open HCR tab**. See [[HCR-Tab]]. |
| **Do not power off the droid** (red) | The same banner, turned red, while DroidNet is flashing, restarting or writing to the HCR. It may read "Writing to the HCR card: do not power off the droid". | Keep the droid powered until it finishes. See [[HCR-Tab]]. |
| **WCB setup needs attention**      | A WCB lacks a setting that one of the features you use needs.                                                                   | **Review and fix** opens the WCB setup check. See [[WCB-Tab]].             |

A bar at the bottom of the screen, **This page is out of date**, appears when the Booster has been updated since the page loaded, for example in a tab you left open. Press **Reload now** to load the new version. DroidNet never reloads by itself, because the page may hold something you have not saved. See [[Updating]].

## Navigation tabs

The navigation bar has 16 tabs. Seven are always there. Eight appear when their switch under **Config → Features → Optional Features** is on (see [[Config-Tab]]), and Display appears on Pi models that support it. A feature that is switched off has no tab.

| Tab               | When it appears                                                                    | What it is for                                                           |
| ----------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| **Dashboard**     | Always                                                                             | Health, network, services and USB devices at a glance. [[Dashboard-Tab]] |
| **Droid**         | Always                                                                             | All the Signal Boosters in your droid. [[Droid-Tab]]                     |
| **HCR**           | **HCR Vocalizer** switch is on, or an HCR maintenance session is running           | The HCR vocalizer's SD card. [[HCR-Tab]]                                 |
| **USB Devices**   | Always                                                                             | Connected devices, names and VirtualHere. [[USB-Devices-Tab]]            |
| **Firmware**      | Always                                                                             | Flash Arduino and ESP32 boards. [[Firmware-Tab]]                         |
| **Serial**        | Always                                                                             | Serial monitor and command box. [[Serial-Tab]]                           |
| **Config**        | Always. It cannot be hidden.                                                       | Network, remote access, features and system. [[Config-Tab]]              |
| **Victron**       | **Victron Smart Shunt** switch is on                                               | Battery monitoring. [[Victron-Tab]]                                      |
| **WCB**           | **WCB Management** switch is on                                                    | Live output, stored commands and backups for your WCBs. [[WCB-Tab]]      |
| **WCB Wizard**    | Always, whether or not WCB Management is on                                        | Set up a WCB and update its firmware. [[WCB-Wizard]]                     |
| **Comlink Stats** | **Comlink Remote Control** switch is on                                            | Statistics for the Comlink phone app. [[Comlink-Tab]]                    |
| **Display**       | The Booster is a Pi model that supports it (Pi Zero 2 W, Pi 3 or Pi 4). No switch. | Video and image playback on HDMI. [[Display-Tab]]                        |
| **Maestro**       | **Maestro Servo Controller** switch is on                                          | Servo control and sequences. [[Maestro-Tab]]                             |
| **CHiRP**         | **CHiRP Audio Trigger** switch is on                                               | The CHiRP sound card. [[CHiRP-Tab]]                                      |
| **SHADOW**        | **SHADOW Button Map** switch is on                                                 | The droid's controller button map. [[SHADOW-Tab]]                        |
| **HoloFan**       | **HoloFan** switch is on                                                           | The dome HoloFan's clips. [[HoloFan-Tab]]                                |

You can also hide any tab except Config in Settings; a hidden tab stays hidden even when its feature is on.

[[Cantina-Studio]] is a separate full-screen editor for music-synced servo animation. It opens at `/studio` from the Maestro tab.

## Settings

Press the **gear** in the header to open **Settings**.

<!-- screenshot:tab-settings-modal - Settings window showing the Theme and Preserve tab switches and the tab list with arrow buttons -->

![Settings window with the theme switch, the preserve tab switch and the tab list with visibility checkboxes](images/tab-settings-modal.png)

- **Theme:** switch between light and dark. It changes at once and is saved in your browser. Until you choose, the interface follows your device's light or dark setting. It carries over when you switch to another Booster from the header.
- **Preserve tab on device switch:** on by default. When on, choosing another Booster in the header keeps you on the same tab. When off, you land on the Dashboard. It applies when you press **Save Changes**.
- **Tab list:** every tab, in the order they appear. Drag a row, or use the up and down arrows beside it, to reorder. Untick a tab to hide it. Each row is marked **Core** or **Feature**, and a feature whose switch is off says "Off – turn on in Config → Optional Features". Display says "Not supported on this booster" on a Pi that cannot use it. Config says "Always shown".
- **Reset to Default** asks you to confirm, then restores the default order, shows every tab again and turns Preserve tab back on, at once.
- **Save Changes** applies the new order, what is hidden and the preserve-tab switch. Closing the window without saving discards them.

The tab order, what is hidden and the preserve-tab choice are saved on the Booster, so they apply in any browser you use with it. The theme is saved per browser.

<!-- screenshot:web-interface-dark-mode - Dashboard displayed in dark mode with system health metrics visible -->

![DroidNet web interface in dark mode showing the Dashboard](images/web-interface-dark-mode.png)

## Keyboard shortcuts

| Shortcut  | Action                                                    |
| --------- | --------------------------------------------------------- |
| `Enter` | Send the command in the Serial tab's or the WCB tab's command box |
| `↑` / `↓` | Step back and forward through the last 50 serial commands |

Use the **Clear** button in the Serial tab to clear the output.

## Phones and tablets

The interface adjusts to small screens. For a phone, the **Comlink View** link in the header opens a page made for phone screens. See [[Comlink-Tab]].

## Related pages

- [[Home]]: feature overview and where to start
- [[Dashboard-Tab]]: the first tab
- [[Droid-Tab]]: all the Boosters in your droid, and the device selector
- [[Config-Tab]]: network, name and feature switches
- [[Network-Modes]]: access point and client mode, and Tailscale remote access
- [[Updating]]: what the update badge and the out-of-date bar mean
- [[Cantina-Studio]]: the music-synced servo animation editor
