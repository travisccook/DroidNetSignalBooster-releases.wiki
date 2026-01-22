# Comlink Tab

The Comlink tab displays remote command activity received via UDP, commonly used for R2 droid builders and remote control integration.

> **Note:** This tab is an optional feature. Enable it in [[Config-Tab]] → Feature Management.

## Overview

Comlink is a UDP-based remote command system that allows external applications to send commands to devices connected to DroidNet Signal Booster. It's particularly useful for:

- R2 builders using remote control apps
- Integrating with automation systems
- Receiving commands from custom control software

## Connection Status

The status card shows:

| Field | Description |
|-------|-------------|
| **Command Port** | UDP port listening for commands (default: 2000) |
| **Discovery Port** | UDP port for device discovery (default: 2001) |
| **Device Name** | This device's name on the network |
| **IP Address** | Current IP address |
| **Commands Received** | Total commands received this session |

## Command Statistics

The statistics table shows recent command activity:

| Column | Description |
|--------|-------------|
| **Time** | When the command was received |
| **Source** | IP address that sent the command |
| **Command** | The command that was received |
| **Target** | Target device for the command |
| **Status** | Success or error status |

The table updates in real-time as commands arrive.

## How Comlink Works

1. External applications broadcast UDP packets to discover DroidNet devices
2. DroidNet responds with its device name and capabilities
3. Applications send commands to the Command Port
4. DroidNet forwards commands to the configured output (USB serial or GPIO)
5. Command activity is logged in the statistics table

## Configuration

Comlink output settings are configured in [[Config-Tab]] → Comlink Settings:

- **Output Target** - Where commands are forwarded (USB Serial or GPIO)
- **Serial Port** - Which serial port receives commands
- **GPIO Pin** - Which GPIO pin receives commands
- **Default Baud Rate** - Serial communication speed
- **Add CR Termination** - Append carriage return to commands

## Use Cases

### R2-D2 Droid Building

Comlink is commonly used with R2-D2 droid control systems:

1. Control app sends commands via UDP
2. DroidNet receives and forwards to sound/motor controllers
3. Commands trigger sounds, lights, and movements

### Automation Integration

Connect DroidNet to home automation or custom systems:

1. Automation system sends UDP commands
2. DroidNet forwards to connected microcontrollers
3. Microcontrollers execute the actions

## Troubleshooting

### No Commands Appearing

- Verify Comlink is enabled in [[Config-Tab]]
- Check that the sending device is on the same network
- Verify firewall isn't blocking UDP ports 2000/2001
- Ensure the correct ports are configured in your sending application

### Commands Not Forwarded

- Check Comlink Settings in [[Config-Tab]]
- Verify the target serial port or GPIO is correctly configured
- Ensure the receiving device is connected and powered

## Related Pages

- [[Config-Tab]] - Comlink settings configuration
- [[Serial-Tab]] - Monitor serial output
- [[WCB-Tab]] - WCB device management
