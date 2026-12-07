# Troubleshooting

Common problems with a Signal Booster and how to fix them. Problems that belong to one feature are on that feature's
page, and each section below says where.

---

## Connection issues

### Can't find the WiFi network

**Symptoms:** `DroidNet-XXXX` does not appear in your WiFi list.

**Solutions:**

1. Wait 2 to 3 minutes after you power on. First boot takes longer.
2. Check that the Pi has power.
3. Move closer to the Booster.
4. Power-cycle the Booster and wait again.

A Booster that is set to client mode only makes its hotspot when it cannot join your WiFi, so you will not see it while
it is on your network. See [[Network-Modes]].

### Can't connect to the Booster's WiFi network

**Symptoms:** the connection fails or times out.

**Solutions:**

1. Check the password. It is `droidnet123` unless you changed it in **Config → Network → Access Point Settings**.
2. Forget the network on your phone or computer and join it again.
3. Try a different device.

### The web interface won't load

**Symptoms:** the browser shows an error or times out.

**Solutions:**

1. Check you are on the right network.
2. Use the right address for the mode:
   - AP mode: `http://192.168.4.1`
   - Client mode: `http://droidnet.local`, or `http://<name>.local` if you named the Booster
3. Clear the browser cache or try a private window.
4. Try a different browser.

### Lost access after switching to client mode

**Symptoms:** the Booster is unreachable after you switched modes.

**Solutions:**

1. Look for the Booster's IP address in your router's list of connected devices.
2. Try `http://droidnet.local`, or `http://<name>.local` if you named it.
3. If the Booster could not join a remembered network within the connection timeout (60 seconds by default; a Droid WiFi role changes it), it started its own hotspot again. Join `DroidNet-XXXX` and open `http://192.168.4.1`. A **Temporary
   access-point mode** banner offers **Stay in AP mode permanently** and **Retry WiFi**. [[Network-Modes]] explains
   both.

### Switch to Client Mode says there are no saved networks

**Symptoms:** _No saved Wi-Fi networks. Add one under Wi-Fi Networks first, or the device will fall back to AP mode._

**Solution:** in **Config → Network → Wi-Fi Networks**, click **Scan**, pick your network and connect to it. Then
**Switch to Client Mode** has a network to join.

### A banner says "WiFi driver crashed"

The Booster's WiFi driver has crashed and cannot recover by itself. Power-cycle the droid to restore its hotspot. The
[[Droid-Tab]] shows a **WiFi crashed** badge on the affected Booster.

### A bar says "This page is out of date"

**Symptoms:** a bar at the bottom of the page says this Booster now runs a different DroidNet version than the page you have open.

**Solution:** click **Reload now**. A browser tab left open across an update, or restored from the browser's cache, can
call features that no longer match the Booster. The page never reloads by itself, because it may hold work you have not
saved.

### Several Boosters: some are unreachable or missing

**Symptoms:** after you put several Boosters on one network, some are unreachable, or the [[Droid-Tab]] lists fewer than
you expect.

**Solutions:**

1. Give every Booster its own name in **Config → Network → Device Name**. Two Boosters with the same name get in each
   other's way. The Droid tab marks a Booster **Name in use** when another device answers to its name; hover over the
   badge to see the other device's address.
2. Check each Booster is on the same network. Boosters find each other with mDNS, so they must share your WiFi, or the
   lead Booster's hotspot (see [[Multi-Booster Droids|Multi-Booster-Droids]]). A Booster on its own hotspot, with no
   other Booster joined to it, is not found by the others.
3. A Booster that cannot join any remembered network falls back to its own hotspot, and is not at its `.local` address
   until it is back in client mode.

### A Booster answers as `<name>-2.local`

Sometimes, just after a Booster joins your WiFi, its network software renames it to `<name>-2.local` even though nothing
else uses the name. DroidNet watches for this and sets the name back by itself within two minutes, usually about a minute. If
another device really does answer to the same name, DroidNet leaves it alone, the Booster keeps the `-2` name, and the
Droid tab shows **Name in use**. Rename one of the two devices to clear it. [[Installation]] has more.

### A tab is missing

- A feature tab is hidden until you switch the feature on in **Config → Features → Optional Features**. In the header's
  **Settings** (the gear), the tab is listed as _Off – turn on in Config → Optional Features_.
- You may have hidden the tab yourself. Open **Settings**, tick the tab, and click **Save Changes**.
- **Display** shows only on a Pi model that supports it. If it is missing, Settings lists it as _Not supported on this
  booster_. See [[Display-Tab]].

---

## Serial Monitor issues

### No serial output

**Solutions:**

1. Check the right device is selected in the **Device** list.
2. Check the baud rate matches your board. The device list shows each device's last working baud rate next to its name,
   and choosing the device selects it.
3. Check the board is powered and running.
4. Unplug the USB cable and plug it in again.

### Garbled serial output

**Solutions:**

1. Check the baud rate. The wrong one produces garbled characters.
2. Pick the device again so its last working baud rate is selected, if it has one.

> **Note:** opening a serial connection to an Arduino resets it, because the connection toggles the board's DTR line. You
> will see boot messages or stray bytes right after you connect. That is expected.

### Serial says the port is monitored by an always-on listener

**Symptoms:** a dialog titled **Port monitored by always-on WCB listener** says the Serial Monitor can't open the port,
and offers **Open in WCB tab**.

**Cause:** a WCB's always-on listener is already reading that port. A second connection on the same port would garble
both, so the Serial tab will not open it.

**Solutions:**

1. Click **Open in WCB tab** and work with the WCB there.
2. If you really need the Serial tab on that port, open **Config → Features → WCB Boards**, switch **Always-on** off for
   that board, and reboot the Booster (the row says **Stops after a restart**, and **Reboot now** is in the card). While
   always-on is off, the features that need it stop working. See [[Automating-with-WCB-Commands]].

Never open a raw serial connection to a port with an always-on listener from your own tools either. See [[WCB-Tab]].

---

## Firmware and WCB flashing issues

### "ESP32 communication error" when flashing

**Symptoms:** the flash fails with _Flash failed - ESP32 communication error_.

**Cause:** the flasher couldn't talk to the chip. Something may be holding the port (an open Serial Monitor or an always-on WCB listener), the cable may be bad, or the board didn't answer.

**Solutions:**

1. Click **Disconnect** in the Serial tab so nothing has the port open, then flash again.
2. The flasher closes open sessions and stops an always-on listener on that port by itself. If it did not release the port
   in time, flash once more.
3. If it still fails, switch **Always-on** off for that board in **Config → Features → WCB Boards**, reboot the Booster,
   and flash again.
4. Try a different USB cable or port on the Pi.
5. Check the board works when plugged directly into a computer.

### Firmware says a board is marked as a WCB

**Symptoms:** flashing a WCB from the Firmware tab asks _This board is marked as a WCB. The WCB Wizard keeps its
settings and firmware channel; flashing here does not. Continue anyway?_

**Solution:** for a WCB, use **WCB Wizard → Update FW** instead. It keeps the board's settings. See [[WCB-Wizard]].

### The WCB tab or a feature says it is paused for the WCB Wizard

While the WCB Wizard is connected to a board, that board's always-on features (Live Output, stream triggers, the
Victron responder, Comlink) pause, and the tab shows **Paused (WCB Wizard)**. Disconnect the Wizard when you are done,
and they resume. See [[WCB-Wizard]].

---

## Banners and setup checks

### "WCB setup needs attention"

**Symptoms:** a banner on every tab says there are problems or warnings in your WCB configuration, and that some
DroidNet features will not work until they are fixed.

**Solution:** click **Review and fix**. The **WCB setup check** lists each finding with the fix options. A fix tells you
what it will send to the WCB and asks you to confirm, then reads the board's configuration again to check the change
took. **Ignore** stops a warning for a setting you chose on purpose. Ignored findings stay listed under **Ignored**, so
you can bring one back.

### "WCB always-on attention needed"

**Symptoms:** a banner says one or more always-on listeners couldn't bind their configured device. It may be unplugged,
moved to a different USB port, or the port now belongs to the Maestro.

**Solution:** click **Fix always-on settings**. Rows that need attention come first in **Config → Features → WCB Boards**.
Plug the board back in, or click **Forget** to clear an entry you no longer use. Always-on is tied to the USB port, so if
you move a WCB to another port, switch always-on on again for the new port, **Forget** the old one, and reboot the Booster.

### "HCR in File Access mode" or "Do not power off the droid"

The HCR is in a maintenance session and is silent until you switch back, or DroidNet is working on its SD card. Keep the
droid powered when the banner says **Do not power off**. **Open HCR tab** takes you to the controls. See [[HCR-Tab]].

---

## Remote access (Tailscale) issues

The Tailscale card is in **Config → Remote Access**. For "Not connected", a Connect button that shows no QR code, the
**Unavailable** badge, **Disconnect** and **Forget**, see [[Remote-Access]].

---

## Problems with a feature

Each feature page has its own troubleshooting section.

- **Servos don't move, or `;M` and other WCB commands do nothing:** [[Automating-with-WCB-Commands]] covers the
  commands and the setup they share, and [[Maestro-Tab]] covers the Maestro side.
- **Cantina Studio** (beat detection, the Maestro list, playback, sessions): [[Cantina-Studio]]
- **WCB boards, stored commands, backups:** [[WCB-Tab]] and [[WCB-Wizard]]
- **HCR Vocalizer:** [[HCR-Tab]]
- **CHiRP, including sounds waiting for the card:** [[CHiRP-Tab]]
- **HoloFan, including Sync:** [[HoloFan-Tab]]
- **Display videos and images:** [[Display-Tab]]
- **Victron battery monitor:** [[Victron-Tab]]
- **SHADOW button map:** [[SHADOW-Tab]]
- **Comlink:** [[Comlink-Tab]]
- **Media Editor:** [[Media-Editor]]
- **Several Boosters in one droid:** [[Multi-Booster-Droids]] and [[Droid-Tab]]

---

## Update issues

### Update check fails

**Solutions:**

1. Check the Booster is in client mode with a working internet connection. Checking needs the internet, and a Booster in
   AP mode has none. See [[Network-Modes]].
2. Try again later, in case GitHub is not reachable.

### Download fails

**Solutions:**

1. Check the Booster's internet connection.
2. Download the update package yourself from the
   [Releases page](https://github.com/travisccook/DroidNetSignalBooster-releases/releases) and upload it in **Config →
   System → System Update → Manual Update → Upload Package**, choose the `.zip` and click **Upload Update**.

### Installation fails, or the update is reported as failed

**Solutions:**

1. Read the **Update Output** console in **Config → System** for the specific error. **Copy** copies it.
2. If an update cannot be applied, the Booster rolls back to the previous version. Check the version badge on the
   **System Update** card to see which one is running.

See [[Updating]].

---

## Hardware issues

### The Booster runs hot

**Solutions:**

1. Give the Pi room to breathe.
2. Add a heatsink if it lives in a warm enclosure.
3. Check the [[Dashboard-Tab]] for CPU or memory use that stays high.

### The Booster is dark and its SD card slot is hot

**Symptoms:** the Pi's LED is off (a Pi Zero 2 W has only a green one), the SD card slot is hot to the touch, and the
Booster can't be reached. Boards on the Booster's USB hub may still show their power lights.

A hot card slot on a dark Pi usually means the SD card has failed and is shorting the Pi's power.

**Solutions:**

1. Unplug the Booster's power straight away.
2. Once it has cooled, put the card in a computer's card reader. A failed card often doesn't show up at all.
3. Power the Pi with no card in it. If it stays cool and its LED lights or blinks, the Pi survived.
4. Flash a new high-endurance card ([[Installation]]) and set the Booster up again. Settings kept on the boards
   themselves, such as a WCB's stored commands and the sequences saved on a Maestro, are still there.

### A USB device isn't detected

**Solutions:**

1. Try a different USB port on the Pi.
2. Use a powered USB hub for devices that draw a lot of current.
3. Check the USB cable.
4. Check the device shows up on another computer.
5. Look at the **USB Devices** tab and click **Refresh**. Two identical boards are told apart by the USB port they are
   plugged into, for example `<board name> (port 1-1.3)`. If you see only one entry for two identical boards, one may not be
   enumerating.

See [[USB-Devices-Tab]].

---

## Getting help

If you cannot fix the problem:

1. **[Ask on Discord](https://discord.gg/SV9N6MX7xR).** The Bluegrass Droidworks community is usually the quickest way
   to get help.
2. Check the [GitHub issues](https://github.com/travisccook/DroidNetSignalBooster-releases/issues) for known problems.
3. Note your DroidNet version. It is the badge on the **System Update** card in **Config → System**.
4. For a droid with several Boosters, the [[Droid-Tab]] shows each Booster's Pi model, version and status at a glance.
5. If you open an issue, include your DroidNet version, your Pi model and what you did just before the problem.

> **Tip:** the Discord is the fastest route for help in the field. Many builders have run into the same problems.

---

## Related pages

- [[Network-Modes]]: AP and client mode, fallback, remembered networks
- [[Remote-Access]]: Tailscale setup and troubleshooting
- [[Config-Tab]]: all Booster settings
- [[Serial-Tab]]: the Serial Monitor
- [[Firmware-Tab]]: flashing boards
- [[WCB-Tab]]: WCB management and always-on listeners
- [[Automating-with-WCB-Commands]]: commands sent over the WCB bus
- [[Droid-Tab]]: managing several Boosters
- [[USB-Devices-Tab]]: USB device detection
- [[Updating]]: software updates and manual install
