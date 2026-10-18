# Config Tab

## What it does

The Config tab is where you set up this Signal Booster: its network, remote access, the features it runs and their boards, and software updates. It holds settings you make once; day-to-day controls live in each feature's own tab.

A row of links at the top jumps between the four sections:

- **Network**: its name, hotspot, Wi-Fi networks and the droid Wi-Fi role.
- **Remote Access**: Tailscale.
- **Features**: the switches for optional hardware, with the one-time setup for WCB boards, Comlink and the HoloFan.
- **System**: updates, storage and reboot.

<!-- screenshot:config-overview - Config tab Network section: the Current Status, Device Name, Access Point Settings and Droid WiFi role cards -->

![Config tab showing network configuration and access point settings](images/config-overview.png)

---

## Network

### Current Status

| Field      | Meaning                                                        |
| ---------- | -------------------------------------------------------------- |
| Network    | The Wi-Fi network the Booster is on, or its own hotspot's name |
| Address    | The Booster's `.local` name                                    |
| IP Address | Its current IP address                                         |
| Mode       | **Access Point Mode** or **Client Mode**                       |

A line beside the buttons explains the mode you are in. **Switch to AP Mode** or **Switch to Client Mode** changes it, after a confirmation that says what will happen. A Booster switched to AP mode stays there, even after a power cycle, until you switch it back. Switching to Client Mode needs at least one remembered network; without one, the Booster tells you to add a network first.

See [[Network-Modes]] for when to use each mode.

### Device Name

| Control           | Notes                                                                                                                        |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Name              | Letters, numbers and hyphens only. The Booster answers at `name.local`, and the Droid tab and the Comlink app show this name |
| **Update Name** | Asks you to confirm the new address and warns that the old one stops working, so other Boosters in the droid may need updating. If another device on the network already answers to that name, the Booster adds a number (for example `c2-body-02`); the message after renaming shows the address it took. Leaving the field empty resets to the automatic name |
| **Reset Default** | Goes back to the automatic name: `droidnet`, or `droidnet-02`, `droidnet-03` and so on when another device on the network already has it. The confirmation says: _Reset to the automatic device name? This Booster will be named droidnet, or droidnet-02, droidnet-03 and so on if that name is already taken on the network._ The hotspot name is separate from this name and still ends in part of the Booster's MAC address |

Give each Booster in your droid its own name.

### Access Point Settings

The Booster's own hotspot, used when it cannot join your Wi-Fi. It is how you get back in, so write the details down.

| Setting             | Notes                                                                                                                            |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Network Name (SSID) | Tick **Use the default name** for `DroidNet-XXXX` (the XXXX is different on every Booster), or type your own (up to 32 bytes) |
| Password            | 8 to 63 letters, numbers and symbols, with no accents or emoji. **Show** reveals it. A new Booster's password is `droidnet123`   |

Click **Save AP Settings**. A dialog repeats the new name and password and warns you to note them down, because a wrong password locks you out of the hotspot. The change takes effect after a restart; the message that follows has a **Reboot now** button. Change the default password before using the droid where others can reach the hotspot.

A line under the description, **Hotspot program**, says whether the Booster runs the **patched (iPhone-safe)** hotspot, which ignores the phone queries that crash the Pi's Wi-Fi driver, or the **standard** one.

### Droid WiFi role

For a droid with more than one Booster. One Booster is the **lead**: it saves its hotspot on the other Boosters you pick and sets their fallback timeouts, so in the field they all join its hotspot.

- A Booster on its own shows **Make this booster the droid's lead**. The button is disabled until the Droid tab has found other Boosters to choose from.
- The lead shows its hotspot name and each member with its state (**Synced**, **Waiting to reach it**, **Left the droid**, or why it cannot sync), plus **Sync now**, **Change members** and **Stop being the lead**.
- A member shows its lead and the lead's hotspot, and a **Leave** button.

The lead uses a 30 second fallback timeout and its members 120 seconds; a note under the timeout field says so. See [[Multi-Booster-Droids]].

### Wi-Fi Networks

- **Remembered Networks**: the Booster tries these in order, top first, in Client mode. Each shows whether it is **Connected**, **In range** or **Not in range** (in AP mode every row shows **Saved** instead and there is no **Connect** button). Use the arrows (**Try earlier**, **Try later**) to reorder them, **Connect** to join one now, or **Forget** to remove it (after a confirmation).
- **Available Networks**: click **Scan**, pick a network, enter its password under **Connect to Network** (with a **Show** button) and click **Connect**. **Cancel** closes the form.
- **Fallback to Access Point**: **Connection timeout** (10 to 300 seconds, default 60). If no remembered network connects in this time, the Booster starts its own hotspot so you can still reach it. Click **Save Timeout**.

---

## Remote Access

### Tailscale

Tailscale lets you reach the Booster securely over the internet. It needs an internet connection, so use it in Client Mode; in AP mode a warning explains it usually only works if Ethernet is connected. It does not change AP mode or mode switching.

<!-- screenshot:config-remote-access-tailscale - Config Remote Access section, Tailscale card not connected: the Status badge and the Connect button -->

![Remote Access Tailscale card, not connected, with the Connect button](images/config-remote-access-tailscale.png)

1. Click **Connect**. A QR code and a login link appear under **Approve this device**.
2. On a phone or computer signed in to Tailscale, open the link (or scan the code) and approve the device.
3. The card updates by itself. **Status** becomes **Connected** and the card shows the **Tailscale IP** and **Tailscale Name**.

<!-- screenshot:config-tailscale-connected - Tailscale card in the Connected state: Tailscale IP, Tailscale Name, Disconnect and Forget buttons -->

![Remote Access Tailscale card in connected state with Tailscale IP and Name](images/config-tailscale-connected.png)

<!-- screenshot:tailscale-connect-qr - Approve this device panel after clicking Connect: QR code, login link, Copy button and Open login page link -->

![Tailscale login panel with QR code and copyable auth URL](images/tailscale-connect-qr.png)

| Button         | Effect                                                                                                                                    |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **Disconnect** | Pauses remote access and keeps the Booster in your tailnet. Status then reads **Disconnected (signed in)** and **Connect** and **Forget** are offered. **Connect** reconnects without approving the device again; see [Remote Access](Remote-Access) |
| **Forget**     | Removes the Booster from your tailnet. You must approve it again to reconnect                                                             |
| **Refresh**    | Reads the status again                                                                                                                    |

If Tailscale is not installed, the card says so. You can share the Booster with someone else from your Tailscale app, for example for support; sharing is optional and you can end it any time. See [[Remote-Access]] for a full walkthrough.

---

## Features

### Optional Features

Turn on the hardware this Booster works with. A feature that is off hides its tab. Most switches open a tab when on.

<!-- screenshot:config-feature-management - Optional Features card with a switch for each optional feature -->

![Optional Features card with a switch for each optional feature](images/config-feature-management.png)

| Switch                       | What it turns on                                                                                                                                              |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **WCB Management**           | Live output, stored commands and backups for your WCBs ([[WCB-Tab]])                                                                                          |
| **Comlink Remote Control**   | Take commands from the Comlink phone app over Wi-Fi ([[Comlink-Tab]])                                                                                         |
| **Maestro Servo Controller** | Pololu Maestro servo boards and their sequences ([[Maestro-Tab]])                                                                                             |
| **Victron Smart Shunt**      | Battery monitoring over Bluetooth ([[Victron-Tab]])                                                                                                           |
| **CHiRP Audio Trigger**      | Manage the CHiRP sound card over USB ([[CHiRP-Tab]])                                                                                                          |
| **HCR Vocalizer**            | Back up and browse the HCR vocalizer's SD card over USB ([[HCR-Tab]])                                                                                         |
| **SHADOW Button Map**        | Remap the droid's controller buttons from this Booster. It needs DroidNet's SHADOW firmware; KnightShade's original cannot be remapped ([[SHADOW-Tab]])       |
| **HoloFan**                  | Keep the dome HoloFan's clips here, with previews and the command that plays each one. Turn it on for the Booster whose WCB reaches the fan ([[HoloFan-Tab]]) |
| **Sabé Remote Batteries**    | Send the drive and dome remote battery levels of Sabé, Todd Word's drive controller, to Comlink. There is no tab for it                                       |

Three switches show a setup card below them while they are on, with a link beside the switch (**Set up boards**, **Set up output**, **Set up the fan**).

### WCB Boards

Shown while **WCB Management** is on.

Tick each USB device that is a WCB: it then shows in the WCB tab and in the Maestro tab's serial-command targets. Everything saves as you change it.

- **Always-on** keeps a WCB's serial link open in the background. Stream triggers, Display triggers, flourishes, lockout tokens, the Victron responder, the SHADOW button map and the HoloFan link need it. Once on, a baud rate selector appears for that board.
- Each board shows its state: **Running** (with uptime and traffic), **Paused: WCB Wizard connected**, **Listener not connected**, **Starts after a restart** or **Stops after a restart** when a change waits for the next restart, and "Running at N baud · M after a restart" when only the baud rate waits. Listeners only start and stop at boot.
- The badge at the top shows how many listeners are running; **Reload** refreshes the list.
- Always-on is tied to the USB port. Keep each WCB in the same port; if you move one, turn always-on on again for its new port, **Forget** the old one, and restart the Booster.

A listener that cannot attach to its device (unplugged, moved to another port, or a port the Maestro or HCR now uses) raises a **WCB always-on attention needed** banner at the top of every page. **Fix always-on settings** jumps here, where the problem entries are listed first with a **Forget** button.

### Comlink Output

Shown while **Comlink Remote Control** is on. It sets where Comlink sends the commands it receives from the phone app, usually the WCB plugged into this Booster.

| Setting                                      | Options                                                                                                                       |
| -------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Send Commands To                             | **A USB serial device** or **A GPIO pin (software serial)**                                                                   |
| USB Device                                   | The connected USB devices (for a USB target)                                                                                  |
| GPIO Pin                                     | GPIO 27 (pin 13, recommended), 22 (pin 15), 23 (pin 16), 24 (pin 18), 25 (pin 22), 5 (pin 29), 6 (pin 31) (for a GPIO target) |
| Fallback Baud Rate                           | 9600 to 115200, default 115200. Used only when the device has no always-on listener and no baud rate it last worked at        |
| End each command with a carriage return (CR) | On by default. WCBs need it on                                                                                                |

Click **Save Settings**.

### HoloFan

Shown while **HoloFan** is on. It sets the **WCB that reaches the fan**, the **Fan's mesh name** and the **Fan node ID** (1 to 19). Play commands, checks and Sync go through that WCB. Sync puts the fan on this Booster's Wi-Fi network by itself, so there is nothing to set up for it here. Click **Save**.

---

## System

### System Update

The card shows the installed version. Click **Check for Updates**; if a newer version exists, an **Update Available** banner shows its version, size and release date, a **What's new** list, and a link to update every Booster in the droid from the Droid tab. **Update Now** downloads and installs it (after a confirmation) with a progress bar and an **Update Output** log you can **Copy** or **Clear**; the Booster restarts when it finishes. **Dismiss** hides the notice for that version until you press **Check for Updates** or a newer version comes out. An amber badge in the page header also appears when an update is waiting.

**Check automatically** offers **Never**, **Every 6 hours**, **Every 12 hours**, **Daily** (the default) and **Weekly**, and saves when you change it. The Booster checks by itself as the menu says, and **Never** means it does not; a notice you dismissed stays dismissed. **Check for Updates** always checks. Checking needs an internet connection (Client mode), and nothing is installed unless you choose to.

**Manual Update** (expand it) takes an update `.zip` that you downloaded from the [Releases page](https://github.com/travisccook/DroidNetSignalBooster-releases/releases): choose it under **Upload Package** and click **Upload Update**. Use it when the Booster has no internet.

See [[Updating]] for the full process.

### Storage

Shows how much space is free and a bar of what is using it: **Revert copies**, **Waiting for a card**, **Display videos and photos**, **Cantina songs**, **HCR backups** and **Everything else**. After any delete here, a message says how much space it freed ("Freed …").

- **Revert copies**: when you replace a file with a cropped version in the crop editor, the original is kept here until you delete it. DroidNet never deletes one by itself, except for a Cantina Studio song: deleting the session, or saving it with a different song, removes the revert copy of the old song. Each row has **Revert** and **Delete**; **Delete all revert copies** clears them (see [[Media-Editor]]).
- **Waiting for a card**: sounds sent to CHiRP outside SD Mode, and sounds in the HCR tab's Sounds list, wait here until they go on the card. Put them on from the CHiRP tab or, in File Access mode, the HCR tab. Each row has a **Delete**. A sound's size is everything stored for it, so the row shows what deleting it frees.

### System Reboot

**Reboot Device** restarts the Booster after a confirmation. Everyone is disconnected; wait 30 to 60 seconds, then refresh the page.

## Related pages

- [[Network-Modes]] - AP and Client mode explained
- [[Remote-Access]] - Tailscale walkthrough
- [[Updating]] - The software update process
- [[Multi-Booster-Droids]] - The droid Wi-Fi role and several Boosters
- [[USB-Devices-Tab]] - VirtualHere USB sharing
- [[WCB-Tab]] - Work with the WCBs you set up here
- [[Comlink-Tab]] - The Comlink app and its commands
- [[HoloFan-Tab]] - The HoloFan
- [[Media-Editor]] - Where revert copies come from
