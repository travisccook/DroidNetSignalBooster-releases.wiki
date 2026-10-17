# Dashboard Tab

The Dashboard is the first thing you see when you open a Signal Booster. It shows how the Booster is doing, which network it is on, which of its services are running, which features are switched on and what is plugged into its USB ports.

## What it does

The page is a set of cards. Together they answer "is this Booster healthy, and is everything it should be doing running?"

<!-- screenshot:dashboard-overview - Dashboard tab scrolled past the header: the System Health, This booster, Network, Services and Features cards -->

![Dashboard overview showing the System Health, This booster, Network, Services and Features cards](images/dashboard-overview.png)

The cards, in order:

- **System Health:** CPU, memory, disk and temperature, plus uptime.
- **This booster:** which Booster you are looking at.
- **Network:** how it is connected.
- **Services:** the Booster's background services.
- **Features:** the optional features that are switched on, each one a shortcut to its tab.
- **USB Devices:** the boards plugged in.

While the Dashboard is on screen it refreshes by itself, and a line in the System Health header says when it last did (for example "Updated 14:32:05"). It stops asking while you are on another tab or the browser tab is hidden, so an open Dashboard in the background does not keep the Booster busy.

### If the Booster stops answering

If two refreshes in a row fail, the health badge changes to **Can't reach booster**, the values are dimmed, and the update line reads "Last updated 14:32:05 — retrying". The Dashboard keeps trying and recovers on its own when the Booster answers again. If the Booster answers but cannot collect its status, the badge reads **Status unavailable** instead.

## System Health

The System Health card shows four metrics, each with a bar and its current value, and an uptime line ("since last reboot").

| Metric           | What it shows                      | Bar turns yellow | Bar turns red |
| ---------------- | ---------------------------------- | ---------------- | ------------- |
| **CPU Usage**    | Processor load, in percent         | 60%              | 80%           |
| **Memory** | RAM in use, in percent             | 70%              | 85%           |
| **Disk Usage**   | Storage in use, in percent         | 70%              | 85%           |
| **Temperature**  | CPU temperature in degrees Celsius | 60 °C            | 70 °C         |

The badge in the card header summarises the Booster:

| Badge        | Colour | When                                                            |
| ------------ | ------ | --------------------------------------------------------------- |
| **Healthy**  | Green  | Neither of the rows below applies                               |
| **Warning**  | Yellow | Temperature above 70 °C                                         |
| **Critical** | Red    | Temperature above 80 °C, or memory above 90%, or disk above 90% |

### History charts

Each of the four rows has a small chart button. Hover over a metric's bar to see a mini chart of the Booster's recent samples for that metric (the chart title ends with "(recent)", and the times under the chart show where it starts and ends). The Booster takes a sample every 5 seconds (every 10 seconds on a Pi Zero 2 W), and only while the Dashboard is open. Click the mini chart, or press the row's chart button, to open a larger chart in a window. In the larger chart, hover over the line to read the exact value at a point in time. Close it with the **×** button or by clicking outside it. On a phone the mini chart is hidden and only the chart button is shown.

### Busiest processes

The **CPU Usage** and **Memory** rows can be expanded. Press the row's name to open a panel listing the five busiest processes by that measure, with their name, process number (PID) and share. The list is read from the Booster each time you open the panel. Press the row again to close it.

## This booster

A short identity card for the Booster whose Dashboard you are on:

| Field             | What it shows                                                                                                                                             |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Name**          | The Booster's name, the one you set in [[Config-Tab]] under **Network → Device Name**                                                                                       |
| **Version**       | The installed DroidNet version. When a newer release is available, an update link ("Update available", with the new version) appears beside it and opens the update section in Config. |
| **Model**         | The Raspberry Pi model                                                                                                                                    |
| **Network**       | **Access point** or **WiFi client**, followed by the network name                                                                                         |
| **Remote access** | **Connected as** and the name this Booster has on your Tailscale network, **Off**, or **Not installed**. See [[Remote-Access]].                           |

A field the Booster cannot read shows a dash.

## Network

The Network card shows how the Booster is connected.

| Field          | What it shows                                                                 |
| -------------- | ----------------------------------------------------------------------------- |
| **Mode badge** | **Access Point Mode**, **Client Mode** or **Disconnected**                    |
| **SSID**       | The network the Booster hosts (Access Point Mode) or has joined (Client Mode) |
| **IP Address** | The Booster's current address                                                 |
| **Signal**     | A five-bar meter and the signal strength in dBm                               |
| **Latency**    | How long the Booster takes to reach the network's gateway, in milliseconds    |

In Access Point Mode the Booster is the network, so there is no upstream signal or latency to measure and both read **N/A in AP mode**.

The meter turns the signal strength into bars:

| Bars | Signal (dBm)  |
| ---- | ------------- |
| 5    | -50 or better |
| 4    | -51 to -60    |
| 3    | -61 to -70    |
| 2    | -71 to -80    |
| 1    | -81 to -90    |
| 0    | below -90     |

Latency is green below 50 ms, plain from 50 to 99 ms and yellow at 100 ms or more. For what the modes mean and how to switch, see [[Network-Modes]].

<!-- screenshot:dashboard-services-grid - Close-up of the Services card with Running, Stopped and neutral off-by-design badges -->

![Services card showing Running, Stopped and neutral badges](images/dashboard-services-grid.png)

## Services

The Services card lists the Booster's background services, each with a coloured dot and a badge.

| Service                | What it is                                                 |
| ---------------------- | ---------------------------------------------------------- |
| **Web Server**         | The web interface you are using                            |
| **VirtualHere**        | USB sharing over the network (see [[USB-Devices-Tab]])     |
| **Comlink**            | Remote commands from the Comlink app (see [[Comlink-Tab]]) |
| **Network Controller** | Switches between access point and client mode              |
| **Access Point**       | The Booster's own WiFi network (hostapd)                   |
| **DNS/DHCP**           | Hands out addresses on that network (dnsmasq)              |
| **Monitor**            | System monitoring                                          |
| **mDNS (Avahi)**       | Lets other devices find the Booster by name                |
| **RF Unblock**         | Keeps WiFi and Bluetooth switched on                       |
| **Bluetooth**          | The Bluetooth service                                      |
| **Victron BLE**        | Reads a Victron SmartShunt (see [[Victron-Tab]])           |
| **Display (HDMI)**     | HDMI output (see [[Display-Tab]])                          |

A service has one of three looks:

- **Running** (green).
- **Stopped** (red): it should be running and is not.
- **Off by design** (grey): the service is not meant to run right now, so it is not shown as a fault. The badge reads **Off (AP only)** for **Access Point** and **DNS/DHCP** while the Booster is in client mode, and **No display** for **Display (HDMI)** when HDMI power is off.

**Comlink** and **Victron BLE** have no row at all while their feature is switched off in Config. Turn them on under **Config → Features → Optional Features**.

## Features

The Features card has one row for each optional feature that is switched on, with its current state (SHADOW is the one feature with no row). Display has no switch: its row is there on any Pi that supports it. Press a row to open that feature's tab. A row for the [[Droid-Tab]] is there too, unless you have hidden that tab in Settings.

| Row                                          | What the state tells you                                                                                                                                       |
| -------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **WCB**                                      | **Always-on listening**, **No always-on listener**, or a warning such as "1 listener needs attention". The warning row opens the always-on settings in Config. |
| **Maestro**                                  | **Connected** or **Not connected**                                                                                                                             |
| **Comlink**                                  | **Enabled** or **Disabled**                                                                                                                                    |
| **Victron**                                  | The battery level, for example "Battery 82%", marked **(stale)** when readings have stopped; **No reading yet** before the first one                           |
| **CHiRP**, **Display**, **HoloFan**, **HCR** | **Enabled** (HCR: **Available**). The row only tells you the feature is on. |
| **Droid**                                    | **See all boosters**                                                                                                                                           |

When no optional feature is on, the card says "No optional features enabled — turn them on in Config."

<!-- screenshot:dashboard-features-card - Features card with several features switched on and one WCB warning row -->

![Features card with a row for each feature that is on, the WCB row saying a listener needs attention](images/dashboard-features-card.png)

## USB Devices

The USB Devices card lists what is plugged in, with a count badge ("2 Connected") and a **Refresh** button. Each device shows:

- its name, with a pencil button to rename it: the name you gave it, or the automatic one
- its port, vendor and product
- the baud rate DroidNet remembers for it, such as `115200 baud`. A device with no remembered baud rate shows nothing there
- a green **VH Shared** badge while VirtualHere is running. The badge appears on every device in the list, and hovering over it shows "VirtualHere is running". It means the VirtualHere service is on, not that this particular device is shared; see [[USB-Devices-Tab]] for the sharing status

Press the pencil, type a new name in the box that opens and press **OK**. The new name is saved and shows on the USB Devices, Serial and Firmware tabs and on this card. For everything else about USB devices, including how two identical boards are told apart, see [[USB-Devices-Tab]].

## Refresh rate

The Dashboard asks the Booster for fresh numbers at a pace that suits its Raspberry Pi:

| Pi model      | Refresh rate     |
| ------------- | ---------------- |
| Pi Zero 2 W   | Every 10 seconds |
| Pi 3          | Every 5 seconds  |
| Pi 4          | Every 5 seconds  |
| Anything else | Every 10 seconds |

**Refresh** on the USB Devices card asks for new numbers straight away. The **This booster** card refreshes about once a minute and the **Features** card about every 30 seconds.

## Related pages

- [[USB-Devices-Tab]]: manage USB devices and VirtualHere
- [[Droid-Tab]]: all the Signal Boosters in your droid
- [[Config-Tab]]: switch features on and set the Booster's name
- [[Network-Modes]]: access point and client mode
- [[Web-Interface]]: the header, navigation and Settings
- [[Troubleshooting]]: common problems and fixes
