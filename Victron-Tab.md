# Victron Tab

The Victron tab provides real-time battery monitoring for a Victron Smart Shunt device via Bluetooth Low Energy (BLE). It is **disabled by default** — you must enable it before the tab appears.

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

## Enabling Victron Monitoring

The Victron tab is hidden until you turn it on:

1. Open the **Config** tab.
2. Scroll to **Feature Management**.
3. Toggle **Victron Smart Shunt** on.

The Victron tab appears in the navigation bar immediately. If you visit the tab while it is disabled, you will see a "Victron Monitoring Disabled" overlay with a **Go to Config** button.

> **Note:** Enabling Victron also starts the Pi's Bluetooth service. Disabling it stops Bluetooth again to save CPU resources.

Supported hardware: Pi Zero 2 W, Pi 3, Pi 4. (The original Pi Zero W is not supported in Signal Booster 2.0.)

## Prerequisites

- Victron Smart Shunt with Bluetooth enabled in VictronConnect
- Smart Shunt encryption key (32-character hex string)
- Raspberry Pi in a supported model with Bluetooth

## First-Time Setup

### Configure Your Smart Shunt

1. Click **Configure Device**.
2. Fill in the form:
   - **MAC Address** — Your Smart Shunt's Bluetooth address. Accepted formats: `AABBCCDDEEFF`, `AA:BB:CC:DD:EE:FF`, or hyphen-separated.
   - **Encryption Key** — 32-character hex key from VictronConnect.
   - **Device Name** — A friendly label, e.g. "House Battery Bank".
   - **History Retention (hours)** — How many hours of chart history to keep (1–24).
3. Click **Save & Start**.

### Finding Your Encryption Key

1. Open the VictronConnect app.
2. Connect to your Smart Shunt.
3. Go to **Settings → Product Info → Instant Readout → Show**.
4. Copy the 32-character hex encryption key.

### Finding Your MAC Address

In VictronConnect, the Bluetooth address is listed under **Settings → Product Info → Address**.

## Real-Time Telemetry

Once connected, the telemetry grid shows six live readings:

| Metric | Description |
|--------|-------------|
| **Voltage** | Battery voltage in volts (V) |
| **Current** | Current flow in amps (A) — positive = charging, negative = discharging |
| **Power** | Calculated power in watts (W) |
| **State of Charge** | Battery level as a percentage (%) |
| **Consumed** | Energy consumed in amp-hours (Ah) |
| **Time Remaining** | Estimated time until battery is depleted (minutes) |

The telemetry refreshes automatically while you are on the Victron tab. The last known values stay on screen even if the connection is temporarily lost.

## Connection Status

The status badge and icon appear above the telemetry grid and update automatically.

| Badge | Meaning |
|-------|---------|
| **Connecting** | Establishing initial BLE link |
| **Connected** | Live data flowing from the Smart Shunt |
| **Stale** | Last reading is older than expected — device was restarted or link was briefly lost; **Reconnect** and **View Logs** buttons appear |
| **Disconnected** | BLE link lost; **Reconnect** and **View Logs** buttons appear |
| **Recovering (N/3)** | Auto-recovery in progress (up to 3 attempts); tries an HCI reset first, then a full Bluetooth service restart |
| **Connection Failed** | All 3 automatic recovery attempts exhausted; **Reconnect**, **Restart Bluetooth**, and **View Logs** buttons appear |
| **Bluetooth Unavailable** | The Pi's Bluetooth hardware is not responding; **Restart Bluetooth** and **View Logs** buttons appear |
| **No data** | Monitoring is running but no reading has arrived yet |
| **Error** | Unexpected failure fetching status from the device |

The RSSI value next to the badge shows Bluetooth signal strength. Closer to 0 dBm is a stronger signal (e.g. −50 dBm is better than −80 dBm).

## Reconnection

The Signal Booster monitors the BLE connection in the background and recovers automatically when the link drops:

1. An HCI adapter reset is attempted first (faster and less disruptive).
2. If that fails, the full Bluetooth service is restarted.
3. The system retries up to 3 times before stopping and displaying **Connection Failed**.

While recovery is in progress the badge shows **Recovering (N/3)**. The last known telemetry values remain visible.

If all automatic attempts fail you can intervene manually:

- **Reconnect** — Resets the recovery counter and starts a fresh connection attempt.
- **Restart Bluetooth** — Restarts the Pi's Bluetooth service and initiates recovery.

## Bluetooth Unavailable

If the Pi's Bluetooth hardware becomes unresponsive (for example after a power event or OS-level error):

- The badge shows **Bluetooth Unavailable** in red.
- The header SoC indicator shows `!` instead of a percentage.
- **Restart Bluetooth** and **View Logs** buttons appear.

Click **Restart Bluetooth** to try to recover. If the problem persists, use **View Logs** to open the Victron/Bluetooth Logs modal and check for error messages.

## View Logs

Clicking **View Logs** opens the **Victron/Bluetooth Logs** modal. It shows the most recent log lines filtered for Victron, Bluetooth, BLE, and HCI entries. Use the **Refresh** button inside the modal to reload the logs; click **Close** to dismiss.

## Historical Charts

View battery trends over time with three interactive charts:

- **Battery Voltage** — Voltage over time
- **Battery Current** — Charge/discharge current over time
- **State of Charge** — Battery percentage over time

Click a chart to expand it to a full-screen detail view. Click anywhere outside the expanded chart to close it.

### Chart Time Ranges

Select how much history to display:

- **5m** — Last 5 minutes
- **15m** — Last 15 minutes
- **30m** — Last 30 minutes
- **1h** — Last hour (default)

History is stored on the device for the retention period you set in Device Configuration. The charts show data from the current retention window; older data is pruned automatically.

## Header SoC Indicator

When Victron monitoring is active and receiving data, a battery icon and SoC percentage appear in the header bar. This is visible from every tab.

The indicator is color-coded:

| Color | Condition |
|-------|-----------|
| Normal (no highlight) | SoC ≥ 40% |
| **Low** (amber) | SoC between 20% and 39% |
| **Critical** (red) | SoC below 20% |
| **!** (error marker) | Bluetooth is unavailable |

The header indicator is hidden automatically when there is no current data (No data, Connection Failed, or Recovering states).

## Managing Configuration

### Change Settings

Click **Configure Device** to open the form and edit the MAC address, encryption key, device name, or history retention. Click **Save & Start** to apply.

### Stop Monitoring

Click **Stop Monitoring** to disconnect from the Smart Shunt. Your configuration is preserved and you can restart manually or on next device boot.

### Delete Configuration

Click **Delete Configuration** to remove all settings and stored telemetry history. You will need to reconfigure the device from scratch to use Victron monitoring again.

## Victron on the Dashboard

When Victron is enabled, a **Victron BLE** row appears in the Dashboard service status grid. A green dot means the background monitoring service is running; a red dot means it has stopped.

<!-- screenshot:victron-config-form - Configure Smart Shunt form with example MAC address, encryption key, and device name filled in -->
![Configure Smart Shunt form](images/victron-config-form.png)

## Troubleshooting

### The Victron tab is not visible

Enable it in **Config → Feature Management → Victron Smart Shunt**. If the tab is visible but shows "Victron Monitoring Disabled", that toggle is still off — click **Go to Config**.

### Cannot connect

- Verify the MAC address is correct (check VictronConnect under Settings → Product Info → Address).
- Ensure the encryption key is exactly 32 hex characters.
- Confirm Bluetooth is enabled on the Smart Shunt in VictronConnect.
- Move the Raspberry Pi closer to the Smart Shunt (typical BLE range: 10–15 m in open air).
- Make sure no other device is connected to the Smart Shunt at the same time (BLE allows only one connection).

### Intermittent or dropped connection

- Check RSSI — values weaker than −80 dBm indicate a marginal link; move the Pi closer.
- Walls, metal enclosures, and other Bluetooth devices all reduce range.
- If the connection drops and does not auto-recover, click **Reconnect** or **Restart Bluetooth**.

### Bluetooth Unavailable badge

Use **Restart Bluetooth** first. If the badge persists after recovery, click **View Logs** to identify the error. A device reboot resolves most hardware-level Bluetooth failures.

### Wrong readings

- Ensure the Smart Shunt is properly calibrated in VictronConnect.
- Verify the shunt is installed with the correct polarity and all loads pass through it.
- Check that battery capacity is correctly configured in VictronConnect.

### Status shows "Stale" after device restart

After the Signal Booster restarts, it replays telemetry history from disk. Any reading saved before the restart is marked "Stale" until a fresh BLE reading arrives. This is expected and resolves automatically once a new data point comes in.

## Related Pages

- [[Config-Tab]] — Enable Victron monitoring under Feature Management
- [[Dashboard-Tab]] — The Victron BLE service row in the service status grid
- [[Network-Modes]] — AP vs Client mode (Bluetooth operates in both modes)
