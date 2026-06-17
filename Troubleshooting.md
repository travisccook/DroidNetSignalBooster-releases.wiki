# Troubleshooting

Common issues and solutions for DroidNet Signal Booster 2.0.

---

## Connection Issues

### Can't find the Wi-Fi network

**Symptoms:** `DroidNet-XXXX` does not appear in the Wi-Fi list.

**Solutions:**

1. Wait 2–3 minutes after powering on — first boot takes longer.
2. Check that the power LED is on.
3. Move closer to the device.
4. Power-cycle the device and wait again.

### Can't connect to the DroidNet Wi-Fi network

**Symptoms:** Connection fails or times out.

**Solutions:**

1. Verify the password is `droidnet123` (the default — change it in **Config → Access Point Settings** if you have modified it).
2. Forget the network on your phone/computer and reconnect.
3. Try a different device.

### Web interface won't load

**Symptoms:** Browser shows an error or timeout.

**Solutions:**

1. Verify you are connected to the correct network.
2. Use the correct address for the mode:
   - AP mode: `http://192.168.4.1`
   - Client mode: `http://droidnet.local` (or your device's custom name)
3. Clear the browser cache or try incognito/private mode.
4. Try a different browser.

### Lost access after switching to Client Mode

**Symptoms:** Device is unreachable after switching modes.

**Solutions:**

1. Check your router's DHCP lease table for the device's IP address.
2. Try `http://droidnet.local` (or `http://<your-device-name>.local`).
3. If the device cannot join the saved network within the connection timeout (default 60 seconds), it falls back to AP mode automatically. Reconnect to `DroidNet-XXXX` and the interface will show a **Temporary AP Mode** banner with **Make AP Mode Permanent** and **Retry WiFi Connection** options.
4. Connect a monitor and keyboard to the Pi if available.

### Running multiple Signal Boosters — devices unreachable or flapping

**Symptoms:** One or more devices are unreachable after connecting all of them to the same network. A device reboots repeatedly. The Droid tab shows fewer devices than expected.

**Root cause:** Two devices with the same hostname (e.g. both named `droidnet`) will collide on the network, causing reboot loops and mDNS de-duplication.

**Solutions:**

1. Give every device a unique name in **Config → Device Settings → Device Identity** before deploying. Examples: `c2-body`, `c2-dome`, `r2-utility`.
2. On first boot, the device automatically checks for hostname conflicts and appends a number if needed (e.g. `droidnet-02`). This number is saved and persists across reboots. Check **Config → Device Settings** to see the assigned name and rename it to something meaningful.
3. Devices in AP mode are not visible on the home network and will not appear in the Droid tab's device list. Switch those devices to Client Mode first.
4. The AP SSID (`DroidNet-XXXX`) is always based on the device MAC address and does not change when the hostname changes — it is safe to have multiple devices with different SSIDs on the same network.

> **Note:** A device that cannot join any remembered network falls back to AP mode. It will not appear at its `.local` address until it is back in Client Mode.

See [[Network-Modes]] and [[Droid-Tab]] for more on multi-device setup.

---

## Serial Monitor Issues

### No serial output

**Solutions:**

1. Verify the correct port is selected in the device dropdown.
2. Check that the baud rate matches your device (the last used baud rate is auto-saved per device and shown in the dropdown label).
3. Ensure the device is powered and running.
4. Disconnect and reconnect the USB cable.

### Garbled serial output

**Solutions:**

1. Check the baud rate — wrong baud produces garbled characters.
2. Verify 8N1 framing (the default).
3. Try a lower baud rate.

> **Note:** Connecting to an Arduino over serial triggers a hardware reset (DTR toggle). You will see boot messages or garbage bytes immediately on connect — this is expected.

### Can't send commands / "Use the WCB tab" message

**Symptoms:** A message appears saying to use the WCB tab instead of the Serial Monitor.

**Root cause:** When a WCB Always-On listener is active on a port, the Serial tab blocks direct access to prevent data corruption. Both connections competing for the same port would garble incoming data.

**Solutions:**

1. Use the **WCB tab** to send commands to that device.
2. To use the Serial Monitor on that port, go to **Config → Feature Management → WCB Always-On Monitoring**, disable the listener for that port, save, and restart the device.

### Serial output is garbled when a WCB listener is running

**Root cause:** An always-on WCB listener and a direct serial connection compete for the same port, corrupting each other's data.

**Solution:** Never open a raw serial connection to a port that has an active always-on listener. See [[WCB-Tab]] for the correct way to interact with those devices.

---

## Firmware and WCB Flashing Issues

### "ESP32 communication error" when flashing

**Symptoms:** Flashing fails with an `ESP32 communication error` or `Failed to connect to ESP32`.

**Root cause:** The most common cause is an open Serial Monitor session or an active WCB Always-On listener on the same port. Either one keeps reading the port and prevents esptool from syncing with the chip.

**Solutions:**

1. **Close the Serial Monitor** on that port before flashing — click **Disconnect** in the Serial tab, then flash.
2. **Stop the WCB Always-On listener** — go to **Config → Feature Management → WCB Always-On Monitoring**, disable the listener for the target port, save configuration, and restart the device. Then retry the flash.
3. The firmware flasher attempts to close open sessions automatically, but a race condition can still occur if the port is not released in time. Retry the flash once.
4. Try a different USB cable or port on the Pi.
5. Verify the device works when connected directly to a PC.

> **Tip:** Check **WCB → Always-On Monitoring** (via Config → Feature Management) to see which ports have active listeners before you flash.

### WCB Wizard — chip mismatch brick guard

**Symptoms:** The WCB Wizard refuses to flash and shows a chip mismatch warning.

**Root cause:** The Hardware Version selected in the Wizard does not match the physical chip on the board. Flashing the wrong firmware can permanently damage the bootloader on classic `ESP32-PICO-V3-02` boards.

**Solutions:**

1. Select the **correct Hardware Version** before flashing. The versions are:
   - **1.0** — LilyGo T7 V1.5
   - **2.1 / 2.3 / 2.4** — Custom Board
   - **3.1 / 3.2** — ESP32-S3
2. When in doubt, use **Update FW** (app-only update) instead of **Flash / Factory Reset**. App-only update preserves the bootloader and is safe on all supported hardware versions.
3. If you have a classic `ESP32-PICO-V3-02` board (Hardware Version 2.x), always use **Update FW** — a full flash or factory reset with the wrong bootloader will brick the board.

See [[WCB-Tab]] for full flashing guidance.

---

## Tailscale Remote Access Issues

### Tailscale shows "Not connected" or won't connect

**Symptoms:** The Remote Access card in Config shows "Not connected" even after clicking Connect, or the connection never completes.

**Solutions:**

1. **Check the network mode** — Tailscale requires **Client Mode** with a working internet connection. In AP mode, Tailscale correctly shows "Not connected"; this is expected and not a bug. Switch the device to Client Mode first (see [[Network-Modes]]).
2. **Approve the device** — after clicking Connect, a QR code and auth URL appear. You must approve the device from a phone or computer already signed in to your Tailscale account at [tailscale.com](https://tailscale.com). The page updates automatically once approved.
3. Verify the device has internet access in Client Mode — try loading the web interface at `http://droidnet.local` from another device on the same network.

<!-- screenshot:config-remote-access-tailscale - Remote Access (Tailscale) card in disconnected state with Connect button -->
![Remote Access Tailscale card showing disconnected state with Connect button](images/config-remote-access-tailscale.png)

<!-- screenshot:config-tailscale-connected - Remote Access card in connected state showing Tailscale IP, name, and Disconnect/Forget buttons -->
![Remote Access Tailscale card in connected state with Tailscale IP and Name](images/config-tailscale-connected.png)

### Tailscale disconnected after reconnect / Disconnect vs Forget

| Button | What it does |
|--------|--------------|
| **Disconnect** | Runs `tailscale down` — temporarily stops the Tailscale connection. The device's signed-in identity is kept on the device. To reconnect, use **Forget** and re-approve, or use the Tailscale CLI. |
| **Forget** | Runs `tailscale logout` — signs the device out fully and removes it from your tailnet. You will need to approve it again to reconnect. |

Use **Forget** to fully remove the device from your tailnet or to re-register it under a different Tailscale account.

### Tailscale says it's not installed

**Symptoms:** The Remote Access section shows an "Unavailable" state rather than a Connect button.

**Root cause:** Tailscale is not installed on the device image. It ships with DroidNet 2.0 images by default, but may be absent on a device that has not been updated from an older image.

**Solution:** Update to DroidNet 2.0 via **Config → System → Check for Updates**, or flash a fresh 2.0 image. See [[Updating]] and [[Installation]].

See [[Remote-Access-Tailscale]] for the full Tailscale setup walkthrough.

---

## Cantina Studio Issues

### Analysis won't start / falls back to browser engine

**Symptoms:** After uploading audio, the beat detection spins for a long time or a notice appears that analysis is running in the browser instead of on the device.

**Root cause:** The beat detection engine is set to **Signal Booster** but the device cannot reach the Pi's analysis endpoint (slow boot, wrong URL, or standalone mode), so Cantina Studio falls back to the **On-Device** browser-side engine automatically.

**Solutions:**

1. Check the **Engine** selector in the audio info bar. Options are **On-Device** (browser), **Signal Booster** (Pi), and **Auto** (tries On-Device first, falls back to Signal Booster). "On-Device" is the browser-based engine and will work without a Pi.
2. If you are running Cantina Studio directly from `http://<device>.local/studio` and analysis still fails, try a hard reload (Cmd+Shift+R or Ctrl+Shift+R) to clear cached module state.
3. On **Pi 3** (32-bit armhf), the on-device madmom analysis is slower than on Pi 4. Cantina Studio may default to, or fall back to, the browser-side engine. The browser engine produces equivalent results — let it finish.
4. Verify the device is in Client Mode with a valid IP if you are trying to use the Signal Booster engine remotely.

### Maestro missing from the device dropdown in Cantina Studio

**Symptoms:** The Maestro / device dropdown in the Cantina Studio header shows only "Standalone" or is empty even though a Maestro is connected.

**Root cause:** Cantina Studio detects the device by calling `/api/status` on load. If that call times out (e.g. the Pi is under load), the UI enters standalone mode and the Maestro dropdown stays empty.

**Solutions:**

1. Do a **hard reload** of the Studio page (Cmd+Shift+R / Ctrl+Shift+R). The device detection now retries up to 3 times with a 4-second timeout per attempt, so a temporary slow response should recover on reload.
2. Check that the device is reachable at `http://<device>.local/studio` — a DNS or mDNS issue could prevent the API from responding.
3. If the Maestro was plugged in after Studio loaded, reload the page so the updated device list is fetched.

### Servos don't move during Cantina Studio playback

**Symptoms:** Playback runs and the timeline advances, but servos do not move.

**Solutions:**

1. Verify the device and Maestro are selected in the Studio header (not "Standalone").
2. Check **Config → Feature Management** and confirm **Maestro Servo Controller** is enabled.
3. Open the Maestro tab in the main console and confirm the Maestro is detected and servos respond to manual control.
4. Check whether a Dual-Port serial conflict exists — go to **Config → Feature Management → WCB Always-On Monitoring** and look for a warning on the Maestro's TTL port.

### Session won't restore / audio missing after reload

**Symptoms:** A saved Cantina Studio session opens but the audio waveform is missing, or beats are not shown.

**Root cause:** Sessions are stored on the device (not in the browser). If the session was saved without audio (e.g. the device restarted mid-session), the audio file may not have been committed.

**Solutions:**

1. Re-upload the original audio file for the session.
2. Use **Export → JSON** to back up your session data to a file before long editing sessions.

---

## WCB → Maestro `;M` Trigger Issues

### `;M` commands are sent but servos do not move

**Symptoms:** WCB `;M` Maestro trigger commands appear in the WCB output but the Maestro does not run the animation.

**Root cause:** The most common cause is a baud rate mismatch between the WCB S-port and the Signal Booster's Maestro mediator. The mediator uses **57600 baud** on the TTL link. If the WCB S-port is set to any other baud rate (e.g. the default 115200), every frame is garbled and the Maestro never receives a valid command.

**Solutions:**

1. In the WCB Wizard (or via `?MAESTRO,M<id>:W<wcb>S<port>:57600`), set the S-port baud for the Maestro connection to **57600**. This must match the mediator.
2. Confirm the Maestro mediator is running — check **Config → Feature Management → WCB Management** and look for an active Always-On entry for the Maestro TTL port.
3. Verify the sequence number — `;M<device-id><sequence-number>` uses **0-based** sequence numbering that matches the Sequence Library order. Sequence 0 must exist.
4. If the always-on entry for the Maestro TTL port shows a warning (e.g. `maestro_reserved`), the mediator may not have claimed the port. Use the **Forget** button to clear the stale entry and reconnect the Maestro.

> **Note:** Software serial ports (S3–S5) on the WCB are capped at 57600 baud in the Wizard — this matches the mediator requirement exactly. Hardware serial ports (S1–S2) can run higher speeds but must be manually set to 57600 for Maestro use.

See [[WCB-Tab]] for full WCB Maestro setup documentation.

---

## Update Issues

### Update check fails

**Solutions:**

1. Verify the device is in **Client Mode** with a working internet connection — the update server is unreachable in AP mode. Switch to Client Mode first.
2. Check DNS resolution on the device.
3. Try again later if GitHub is temporarily unavailable.

### Download fails

**Solutions:**

1. Check available disk space.
2. Verify internet connectivity.
3. Download the update package manually from the [Releases page](https://github.com/travisccook/DroidNetSignalBooster-releases/releases) and upload it via **Config → System → Manual Update**.

### Installation fails / update reported as "failed" despite success

**Solutions:**

1. Check the **Update Output** console for the specific error.
2. The device automatically rolls back to the previous version on a failed install — verify the installed version in **Config → System Update** to confirm which version is running.
3. A "failed" status can appear spuriously when an optional service (e.g. Victron BLE) is absent on your hardware. Check the current version number — if it shows the new version, the update succeeded.
4. Ensure sufficient disk space (the update package is approximately 115 MB).

---

## Hardware Issues

### Device runs hot

**Solutions:**

1. Ensure adequate ventilation around the Pi.
2. Add a heatsink if running in a warm enclosure.
3. Check the Dashboard for runaway CPU or memory usage.

### USB device not detected

**Solutions:**

1. Try a different USB port on the Pi.
2. Use a powered USB hub for devices that draw significant current.
3. Check the USB cable.
4. Verify the device enumerates on another computer.
5. Check the **USB Devices tab** — boards with identical models now appear with port-based suffixes (e.g. `CH340 (port 1-1.3)`) to distinguish them. If you see only one entry for two identical boards, one may not be enumerating correctly.

---

## Getting Help

If you cannot resolve your issue:

1. **[Ask on Discord](https://discord.gg/SV9N6MX7xR)** — the Bluegrass Droidworks community is usually the fastest way to get help.
2. Check the [GitHub Issues](https://github.com/travisccook/DroidNetSignalBooster-releases/issues) for known problems.
3. Collect logs: **Header → Logs** (or navigate to `http://<device>.local/logs`).
4. Note your version: **Config → System → System Update** shows the installed version badge.
5. For multi-device issues, the **Droid tab** shows version and status for all connected Signal Boosters at a glance.
6. Create a new issue with your version, Pi model, and the relevant log lines attached.

> **Tip:** The Discord is the fastest route for field troubleshooting. Many builders have solved the same problems and can offer quick guidance.

---

## Related Pages

- [[Network-Modes]] — AP vs Client mode, automatic AP fallback, mDNS
- [[Remote-Access-Tailscale]] — Tailscale setup and connection flow
- [[Config-Tab]] — All device settings including Feature Management and WCB Always-On
- [[Serial-Tab]] — Serial Monitor and WCB listener interaction
- [[Firmware-Tab]] — Firmware flashing and WCB Wizard
- [[WCB-Tab]] — WCB management, always-on listeners, Maestro triggers
- [[Droid-Tab]] — Managing multiple Signal Boosters in one droid
- [[USB-Devices-Tab]] — USB device detection and disambiguation
- [[Updating]] — Software update process and manual install
- [[Cantina-Studio]] — Cantina Studio beat detection and animation editor
