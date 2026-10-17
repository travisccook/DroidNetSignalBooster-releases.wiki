# Victron Tab

## What it does

The Victron tab shows live battery readings from a Victron SmartShunt, read over Bluetooth Low Energy (BLE) by the
Booster's own Bluetooth. It charts the history, puts the state of charge in the header on every tab, and can answer a
serial request from your own board with the stats.

<!-- screenshot:victron-overview - Victron tab in the Connected state showing telemetry grid and status badge -->

![Victron tab showing real-time battery telemetry and connection status](images/victron-overview.png)

## What you need

- A Signal Booster (see [[What-You-Need]]). It reads the SmartShunt with the Pi's built-in Bluetooth, so no extra radio is needed.
- A Victron SmartShunt, with Instant Readout via Bluetooth turned on.
- Optional: your own board on a serial port of the Booster's own WCB, to ask for the stats with `?VSTATS`. Switch on **Answer requests on the WCB serial bus** in the **Serial Telemetry Responder** card below; [[Automating-with-WCB-Commands]] covers the wiring and the reply. See also [[WCB-Tab]].

![What you need for the Victron tab: Booster, SmartShunt and an optional WCB with your own board](images/diagram-need-victron.png)

- **Signal Booster:** see [[What-You-Need]].
- **Victron SmartShunt:** this page.
- **WCB:** optional; see [[WCB-Tab]].
- **Your own board:** optional; this page.

**Already have WCBs?** The tab needs none. If you want a board of yours to get the stats, use a serial port on the WCB plugged into this Booster.

## Set it up

### Turn the feature on

The Victron tab is hidden until you turn it on:

1. Open the **Config** tab and go to **Features**.
2. In **Optional Features**, switch on **Victron Smart Shunt** ("Battery monitoring over Bluetooth").

The tab appears in the navigation bar. If you open it while the feature is off, it shows **Victron Monitoring
Disabled** with a **Turn on in Config** button. Turning the feature on also starts the Pi's Bluetooth service; turning
it off stops it again.

### Find the shunt's address and key

In the VictronConnect app, connect to the SmartShunt and open **Settings → Product Info**:

- The Bluetooth address is listed there (the MAC address).
- Under **Instant Readout**, press **Show** to reveal the 32-character hexadecimal encryption key.

### Add the shunt

1. Click **Configure Device**.
2. Fill in the form:
   - **MAC Address:** `AABBCCDDEEFF` or `AA:BB:CC:DD:EE:FF`.
   - **Encryption Key:** the 32-character key. **Show** and **Hide** reveal or mask it.
   - **Device Name:** a label such as "House Battery Bank".
   - **History Retention (hours):** 1 to 24. It also decides which chart ranges are offered.
3. Click **Save & Start**.

<!-- screenshot:victron-config-form - Configure Smart Shunt form with example MAC address, encryption key, and device name filled in -->

![Configure Smart Shunt form](images/victron-config-form.png)

Once a shunt is saved, the Device Configuration card shows its name, address and retention, and its buttons become
**Edit Configuration**, **Stop Monitoring** (it turns into **Start Monitoring**) and **Delete Configuration**. Stop
keeps your settings; Delete removes the settings and the stored history.

## Everyday use

### Live readings

The **Real-Time Telemetry** card shows:

| Tile               | What it shows                                                                                             |
| ------------------ | --------------------------------------------------------------------------------------------------------- |
| **Voltage**        | Battery voltage (V)                                                                                       |
| **Current**        | Current (A); positive charges the battery, negative drains it                                             |
| **Power**          | Power (W)                                                                                                 |
| **SoC**            | State of charge (%)                                                                                       |
| **Consumed**       | Amp-hours consumed (Ah)                                                                                   |
| **Time Remaining** | Estimated time left (minutes, then hours and minutes, then days; an infinity sign when there is no limit) |
| **Temperature**    | Degrees C. Only appears when the shunt reports it                                                         |
| **Aux Voltage**    | Auxiliary input (V). Only appears when the shunt reports it                                               |

If the shunt raises an alarm, a **Battery alarm** banner appears above the tiles. The last known readings stay on screen
if the link drops.

### Connection status

A badge beside the title tells you the state, with the signal strength (RSSI) and the time of the last reading. A
number closer to 0 dBm is a stronger signal.

| Badge                      | Meaning                                                                                        |
| -------------------------- | ---------------------------------------------------------------------------------------------- |
| **Connected**              | A fresh reading is arriving                                                                    |
| **Stale**                  | The last reading is old; **Reconnect** and **View Logs** appear                                |
| **Disconnected**           | The link is lost; **Reconnect** and **View Logs** appear                                       |
| **Recovering (attempt N)** | The Booster is reconnecting in the background                                                  |
| **Connection Failed**      | Automatic attempts did not work; **Reconnect**, **Restart Bluetooth** and **View Logs** appear |
| **Bluetooth Unavailable**  | The Pi's Bluetooth is not responding; **Restart Bluetooth** and **View Logs** appear           |
| **No data**                | Monitoring is on but no reading has arrived yet                                                |
| **Error**                  | The tab could not fetch the status                                                             |

The Booster reconnects by itself and does not give up: it tries a quick Bluetooth adapter reset first, restarts the
whole Bluetooth service on every third attempt, and waits longer between tries. **Reconnect** starts a fresh attempt at
once and **Restart Bluetooth** restarts the service. **View Logs** opens the **Victron/Bluetooth Logs** window with the
latest Victron and Bluetooth log lines and a **Refresh** button.

After the Booster restarts it shows the last reading it saved, marked **Stale**, until a fresh one arrives.

### Header battery chip

When readings are arriving, a battery chip with the state of charge shows in the header of every tab. Click it to open
the Victron tab.

| Look       | Meaning                                           |
| ---------- | ------------------------------------------------- |
| Normal     | 40% or more                                       |
| Amber      | Low: 20% to 39%                                   |
| Red        | Critical: under 20%                               |
| `!`        | Bluetooth is unavailable                          |
| Greyed out | Readings stopped arriving; the last value is kept |

The chip is hidden when there is no data, while recovering, and after **Connection Failed**.

### Historical Data

The **Historical Data** card draws **Battery Voltage**, **Battery Current** and **State of Charge**. Click a chart to
enlarge it. The range buttons are **5m**, **15m**, **30m**, **1h**, **6h**, **12h** and **24h**; you only get the ones
that fit inside your History Retention (1h is the default).

## WCB commands

The **Serial Telemetry Responder** card lets a board on the WCB serial bus ask for the stats. When it is on, the
Booster answers a request token with one line of JSON, for example
`{"ok":true,"t":"vstats","v":13.24,"soc":87.5,"stale":false}`.

- **Answer requests on the WCB serial bus:** the switch. It stays off until a shunt is configured.
- **Request token:** defaults to `?VSTATS`. Click **Save** to apply both.
- A line under the description says whether an always-on WCB listener is running, with a **Set up always-on** link when
  none is. The responder only hears requests while a listener is reading the WCB's stream.

The wiring (how the request gets in and the reply gets out) is in [[Automating-with-WCB-Commands]].

## Troubleshooting

### The Victron tab is not visible

Switch on **Victron Smart Shunt** in **Config → Features → Optional Features**. If you hid the tab yourself, show it
again in **Settings**.

### Cannot connect

- Check the MAC address against VictronConnect (Settings → Product Info).
- The encryption key must be exactly 32 hexadecimal characters.
- Make sure Instant Readout via Bluetooth is on in VictronConnect.
- Move the Booster closer to the shunt. Walls, metal enclosures and other Bluetooth devices cut the range.
- Close VictronConnect on your phone: only one device can be connected to the shunt at a time.

### The connection keeps dropping

- Check RSSI. A value weaker than about -80 dBm is a marginal link; move the Booster closer.
- Click **Reconnect** or **Restart Bluetooth** if it does not recover.

### Bluetooth Unavailable

Click **Restart Bluetooth** first. If it stays, open **View Logs** to look for the error. A reboot clears most Bluetooth
hardware faults.

### The readings look wrong

- Check the shunt's calibration, battery capacity and wiring (polarity, and all loads passing through it) in
  VictronConnect.

### Status shows Stale after a restart

That is expected: the last saved reading is shown as **Stale** until a fresh one arrives.

### The responder does not answer

- Check that **Answer requests on the WCB serial bus** is on and a shunt is configured.
- Check the line under the description: with no always-on listener, requests are never heard.
- See [[Automating-with-WCB-Commands]] for the wiring.

## Related pages

- [[Config-Tab]]: switch on **Victron Smart Shunt** under Features
- [[Dashboard-Tab]]: the **Victron BLE** service row
- [[Automating-with-WCB-Commands]]: the `?VSTATS` responder wiring
- [[WCB-Tab]]: the WCBs your board connects to
