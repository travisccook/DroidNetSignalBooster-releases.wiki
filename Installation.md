# Installation

> **Note:** Full images live on the **v3.0.0** release. Later minor and patch updates are distributed as update
> packages that install over an existing image, so there is no new image to flash. A Booster that already runs
> DroidNet does not need a new image at all: see [[Updating]].

> **Pi Zero W and Pi 5 are not supported.** DroidNet does not run on the original Pi Zero W or on the Pi 5. Use a
> **Pi Zero 2 W**, Pi 3 or Pi 4. See [[What You Need|What-You-Need]] for supported hardware.

## Supported Models

| Pi Model    | Image filename                         |
| ----------- | -------------------------------------- |
| Pi Zero 2 W | `droidnet-lite-zero2-w-v3.0.0.img.zip` |
| Pi 3        | `droidnet-lite-pi3-v3.0.0.img.zip`     |
| Pi 4        | `droidnet-lite-pi4-v3.0.0.img.zip`     |

## Step 1 — Download the Image

1. Go to the
   [**v3.0.0 release**](https://github.com/travisccook/DroidNetSignalBooster-releases/releases/tag/v3.0.0)
   on the Releases page.
2. Download the `.img.zip` file for your Pi model.

## Step 2 — Flash the Image

> **Use a high-endurance microSD card.** A Booster writes to its card all the time, for logs, settings, backups and
> media, and it runs for hours whenever the droid is on. Ordinary cards are made for cameras and phones and can wear out
> or fail in a Booster, which takes the Booster down with them. Choose a card sold as **High Endurance** or
> **Endurance**, such as SanDisk High Endurance or Samsung PRO Endurance.

### Using Raspberry Pi Imager (Recommended)

Raspberry Pi Imager opens `.img.zip` files directly — no manual unzip required.

1. Download and install [Raspberry Pi Imager](https://www.raspberrypi.com/software/).
2. On the **Device** tab, select your Pi model, then **Next**.
3. On the **OS** tab, select **Use Custom** and choose the downloaded `.img.zip` file, then **Next**.
4. On the **Storage** tab, select your SD card, then **Next**.
5. If Imager opens the **Customisation** tab, choose **Skip customisation**. DroidNet sets the Booster's name and
   starts its own hotspot on first boot.
6. Select **Write**, then **I understand, erase and write**.

Raspberry Pi's own guide, [Install using Imager](https://www.raspberrypi.com/documentation/computers/getting-started.html#imager-install),
shows each Imager screen.

### Using balenaEtcher

[balenaEtcher](https://www.balena.io/etcher/) also opens `.img.zip` files directly.

1. Click **Flash from file** → Select the `.img.zip` file.
2. Click **Select target** → Choose your SD card.
3. Click **Flash!**

### Using the Command Line (macOS / Linux)

```bash
# Find your SD card device (be careful — writing to the wrong device is destructive)
diskutil list   # macOS
lsblk           # Linux

# Unmount the card
diskutil unmountDisk /dev/diskN   # macOS
sudo umount /dev/sdX*             # Linux

# Unzip the image, then flash it
unzip -p droidnet-lite-zero2-w-v3.0.0.img.zip | sudo dd of=/dev/diskN bs=4M status=progress

# Eject safely
diskutil eject /dev/diskN   # macOS
sync                        # Linux
```

Replace `diskN` / `sdX` with your actual SD card device. Replace the filename with the
model you downloaded (`zero2-w`, `pi3`, or `pi4`).

## Step 3 — First Boot

Insert the SD card into your Pi and power it on.

The first boot takes longer than normal because the device:

- Expands the root filesystem to fill the SD card
- Checks for a hostname collision (see below)
- Configures and starts all services

**Allow 2–3 minutes** before attempting to connect.

## Step 4 — Connect and Verify

1. On your phone or computer, open the WiFi settings and connect to the network named
   **DroidNet-XXXX** (where XXXX is unique to your device, derived from its MAC address).
2. Use the password **`droidnet123`** (the default — you can change it later in Config).
3. Open **`http://192.168.4.1`** in a browser.
4. You should see the DroidNet Signal Booster dashboard.

<!-- screenshot:dashboard-first-connection - Dashboard on first connection over the Booster's own hotspot: Access Point mode at 192.168.4.1, the default name droidnet and no optional feature switched on yet (only the always-offered Display and WCB Wizard) -->

![DroidNet dashboard after first connection showing AP mode and system health](images/dashboard-first-connection.png)

## Multiple Devices and Names

A new Booster is called `droidnet`, so it answers at `droidnet.local`. If you are running more than one Signal Booster
on the same network, a Booster still called `droidnet` that finds another device using that name takes the next free
name: `droidnet-02`, then `droidnet-03`, and so on, and keeps it. This can happen on first boot, or later when the
Booster joins a network where the name is taken. The first Booster on the network keeps `droidnet`. A name you chose
yourself is never renumbered this way. The new name changes the address (`droidnet-02.local`) but not the hotspot's
name, which is `DroidNet-XXXX` unless you changed it in Config.

To give a Booster a name of your own, open **Config → Network → Device Name**, type a name (up to 32 letters, numbers
and hyphens), and click **Update Name**. A dialog tells you the new address and that the old one stops working, so
bookmarks and the other Boosters in your droid may need updating. If another device already uses that name, the Booster takes `<name>-02` instead, so read the message after renaming:
it shows the address to use. **Reset Default** goes back to the automatic name.
Give each Booster a unique name so the addresses stay predictable. See [[Network-Modes]] and
[[Multi-Booster Droids|Multi-Booster-Droids]] for more.

### If a Booster answers as `<name>-2.local`

Sometimes the Booster's network software renames the Booster itself to `<name>-2.local` (for example `droidnet-2.local`) just after it joins your
WiFi, even though nothing else is using the name. DroidNet watches for this: when the name stays wrong, it sets it back
automatically within two minutes, usually about a minute, and you do not have to do anything.

If another device on the network really does answer to the same name, DroidNet leaves it alone. The Booster keeps
answering at the `-2` name, and its card on the **Droid** tab shows a **Name in use** badge. Hover over the badge to
see the other device's address. Rename one of the two devices in **Config → Network → Device Name** to clear it.

On the Droid tab, a Booster that you saved earlier but that is now offline can show **Now answers as** and a name. That
means its address now belongs to a device with another name. If you renamed the Booster, remove the old entry with the trash button (**Remove from list**).

## SSH Access (Advanced)

SSH is enabled by default on every DroidNet image. You can connect from the same network:

```bash
ssh root@192.168.4.1
# Password: droidnet
```

This is useful for advanced configuration and troubleshooting. See [[Troubleshooting]] for
common issues.

## Troubleshooting

- **No WiFi network appears** — Wait the full 2–3 minutes, then check the power LED. A red
  LED on most Pi models means power is too low; try a different cable or power supply.
- **Can't connect to the WiFi network** — Confirm the password is `droidnet123` (case
  sensitive). Forget the network and re-enter if your device cached a wrong password.
- **Web page won't load** — Ensure you are connected to `DroidNet-XXXX` (not your home
  network), then try `http://192.168.4.1` (not HTTPS). Clear your browser cache or try an
  incognito window.
- **Device answers as `droidnet-02.local`** — A second device on the same network claimed the `droidnet` name
  first, so this Booster took the next free name.
- **Device answers as `droidnet-2.local`** — The Booster's network software renamed it briefly, and DroidNet puts the
  name back, or another device really uses the name. See
  [Multiple Devices and Names](#multiple-devices-and-names) above.

See [[Troubleshooting]] for more help.

---

## Related Pages

- [[Getting-Started]] — First boot and connecting to the web interface
- [[Network-Modes]] — AP mode, Client mode, and Tailscale remote access
- [[Config-Tab]] — Change the AP name and password, rename the device
- [[Droid-Tab]] — See every Booster on the network, and the Name in use badge
- [[Updating]] — Installing updates after the initial flash
- [[Troubleshooting]] — Common problems and solutions
