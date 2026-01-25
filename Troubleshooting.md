# Troubleshooting

Common issues and solutions.

## Connection Issues

### Can't find the WiFi network

**Symptoms**: `DroidNet-XXXX` doesn't appear in WiFi list

**Solutions**:

1. Wait 2-3 minutes after powering on
2. Check that the power LED is on
3. Try moving closer to the device
4. Power cycle the device

### Can't connect to WiFi network

**Symptoms**: Connection fails or times out

**Solutions**:

1. Verify password is `droidnet123`
2. Forget the network and reconnect
3. Try a different device (phone, laptop)
4. Check if another device is connected (limit may apply)

### Web interface won't load

**Symptoms**: Browser shows error or timeout

**Solutions**:

1. Verify you're connected to the right network
2. Try `http://192.168.4.1` (AP mode) or `http://droidnet.local` (client)
3. Clear browser cache
4. Try incognito/private browsing mode
5. Try a different browser

### Lost access in client mode

**Symptoms**: Can't reach device after switching to client mode

**Solutions**:

1. Check router's DHCP list for the device IP
2. Try `http://droidnet.local`
3. Use emergency AP mode recovery (see [[Network Modes]])
4. Connect monitor/keyboard to Pi if available

## Serial Monitor Issues

### No serial output

**Solutions**:

1. Verify correct port is selected
2. Check baud rate matches your device
3. Ensure device is powered and running
4. Try disconnecting and reconnecting USB

### Garbled serial output

**Solutions**:

1. Check baud rate setting
2. Verify serial settings (8N1 is default)
3. Try a lower baud rate

### Can't send commands

**Solutions**:

1. Check that you're connected to the serial port
2. Verify the device is ready to receive
3. Try pressing Enter after the command

## Update Issues

### Update check fails

**Solutions**:

1. Verify internet connection (client mode)
2. Check DNS resolution
3. Try again later (GitHub may be down)

### Download fails

**Solutions**:

1. Check available disk space (`df -h`)
2. Verify internet connection
3. Try manual download and upload

### Installation fails

**Solutions**:

1. Check update log for specific error
2. Verify package wasn't corrupted
3. Ensure sufficient disk space
4. System will auto-rollback on failure

## Hardware Issues

### Device runs hot

**Solutions**:

1. Ensure adequate ventilation
2. Consider a heatsink
3. Check for runaway processes

### USB devices not detected

**Solutions**:

1. Try a different USB port
2. Use a powered USB hub
3. Check USB cable
4. Verify device works on another computer

## Getting Help

If you can't resolve your issue:

1. **[Ask on Discord](https://discord.gg/SV9N6MX7xR)** - The Bluegrass Droidworks community is happy to help troubleshoot
2. Check the [GitHub Issues](https://github.com/travisccook/DroidNetSignalBooster-releases/issues) for known problems
3. Collect logs: **Header** → **Logs**
4. Note your version: **Config** → **System Update**
5. Create a new issue with details

> **Tip**: The Discord is often the fastest way to get help. Many builders have solved similar problems and can offer quick solutions.
