# Victron Tab

The Victron tab provides real-time battery monitoring using Victron Smart Shunt devices via Bluetooth Low Energy (BLE).

<!-- screenshot:victron-overview - Victron tab showing configuration or telemetry display -->
![Victron battery monitoring interface](images/victron-overview.png)

## Overview

The Victron Smart Shunt is a battery monitor that measures:

- Battery voltage
- Current flow (charging/discharging)
- State of Charge (SoC) percentage
- Power consumption
- Time remaining

This tab displays real-time telemetry from your Smart Shunt and historical data charts.

## Prerequisites

- Victron Smart Shunt with Bluetooth enabled
- Smart Shunt encryption key (from VictronConnect app)
- Raspberry Pi with Bluetooth capability

## Device Configuration

### First-Time Setup

1. Click **Configure Device**
2. Enter the required information:
   - **MAC Address** - Your Smart Shunt's Bluetooth address (format: `AA:BB:CC:DD:EE:FF`)
   - **Encryption Key** - 32-character hex key from VictronConnect app
   - **Device Name** - Friendly name for display
   - **History Retention** - How long to keep historical data (hours)
3. Click **Save & Start**

### Finding Your Encryption Key

1. Open the VictronConnect app on your phone
2. Connect to your Smart Shunt
3. Go to Settings → Product Info
4. Find the "Encryption Key" or enable "Instant Readout"
5. Copy the 32-character hex key

### Finding Your MAC Address

1. In VictronConnect, go to Settings → Product Info
2. The Bluetooth address is listed as "Address"
3. Format: `AA:BB:CC:DD:EE:FF`

## Real-Time Telemetry

Once configured and monitoring, you'll see:

| Metric | Description |
|--------|-------------|
| **Voltage** | Battery voltage in volts (V) |
| **Current** | Current flow in amps (A) - positive = charging, negative = discharging |
| **Power** | Calculated power in watts (W) |
| **State of Charge** | Battery level percentage (%) |
| **Consumed** | Energy consumed in amp-hours (Ah) |
| **Time Remaining** | Estimated time until battery depleted (minutes) |

### Status Indicator

- **Green dot** - Connected and receiving data
- **Yellow dot** - Connecting or intermittent
- **Red dot** - Disconnected or error

The RSSI (signal strength) value shows Bluetooth connection quality.

## Historical Data

View battery trends over time with interactive charts:

### Time Ranges

Click to view different time periods:
- **5m** - Last 5 minutes
- **15m** - Last 15 minutes
- **30m** - Last 30 minutes
- **1h** - Last hour

### Available Charts

- **Battery Voltage** - Voltage over time
- **Battery Current** - Charge/discharge current over time
- **State of Charge** - Battery percentage over time

Click any chart to expand it for a detailed view.

## Header Indicator

When configured, the battery State of Charge appears in the header bar, visible from any tab. This provides at-a-glance battery status while using other features.

## Managing Configuration

### Modify Settings

1. Click **Configure Device** to edit settings
2. Make your changes
3. Click **Save & Start** to apply

### Stop Monitoring

Click **Stop Monitoring** to disconnect from the Smart Shunt. The configuration is preserved.

### Delete Configuration

Click **Delete Configuration** to remove all settings. You'll need to reconfigure to use Victron monitoring again.

## Reconnection

If the Bluetooth connection is lost:

1. The status indicator turns yellow/red
2. Click **Reconnect** to re-establish connection
3. The system automatically attempts to reconnect periodically

## Troubleshooting

### Can't Connect

- Verify MAC address is correct (check VictronConnect)
- Ensure encryption key is exactly 32 hex characters
- Check that Smart Shunt Bluetooth is enabled
- Move Raspberry Pi closer to the Smart Shunt
- Ensure no other device is connected to the Smart Shunt

### Intermittent Connection

- Bluetooth range is typically 10-15 meters
- Walls and metal objects reduce range
- Other Bluetooth devices may cause interference
- Check RSSI value - closer to 0 is better (e.g., -50 is better than -80)

### Wrong Readings

- Ensure Smart Shunt is properly calibrated in VictronConnect
- Check shunt installation (correct polarity, all loads through shunt)
- Verify battery capacity is set correctly in VictronConnect

## Related Pages

- [[Dashboard-Tab]] - System overview
- [[Config-Tab]] - Feature management
