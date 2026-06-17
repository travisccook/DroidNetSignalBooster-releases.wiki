# Installation

> **Note:** Full images are only published for **major versions** (e.g. v2.0). Minor and
> patch releases (v2.0.x) are distributed as update packages that install over an existing
> image — there is no new image to flash. Always download a fresh image from the **v2.0
> release** on the
> [Releases page](https://github.com/travisccook/DroidNetSignalBooster-releases/releases).

> **Pi Zero W is not supported in version 2.0.** The last image built for the original Pi
> Zero W was v1.4.0. If you are on a Pi Zero W, stay on v1.4 or upgrade to a Pi Zero 2 W.
> See [[Getting-Started]] for supported hardware.

## Supported Models

| Pi Model | Image filename |
|----------|----------------|
| Pi Zero 2 W | `droidnet-lite-zero2-w-v2.0.0.img.zip` |
| Pi 3 | `droidnet-lite-pi3-v2.0.0.img.zip` |
| Pi 4 | `droidnet-lite-pi4-v2.0.0.img.zip` |

## Step 1 — Download the Image

1. Go to the [Releases page](https://github.com/travisccook/DroidNetSignalBooster-releases/releases)
   and open the **v2.0** release.
2. Download the `.img.zip` file for your Pi model.
3. Also download the matching `.sha256` checksum file (same filename, `.sha256` extension).

## Step 2 — Verify the Checksum (Recommended)

Verifying the download ensures the file was not corrupted in transit.

**macOS / Linux:**

```bash
# Replace the filename with the one you downloaded
shasum -a 256 -c droidnet-lite-zero2-w-v2.0.0.img.zip.sha256
```

You should see `OK`. If it says `FAILED`, re-download the image before continuing.

**Windows:** Use [CertUtil](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/certutil) or [7-Zip](https://www.7-zip.org/) to verify the SHA-256 hash.

## Step 3 — Flash the Image

### Using Raspberry Pi Imager (Recommended)

Raspberry Pi Imager opens `.img.zip` files directly — no manual unzip required.

1. Download and install [Raspberry Pi Imager](https://www.raspberrypi.com/software/).
2. Click **Choose OS** → **Use custom** → Select the downloaded `.img.zip` file.
3. Click **Choose Storage** → Select your SD card.
4. Click **Write** (or the gear icon first to set any advanced options).

<!-- screenshot:rpi-imager-custom-image - Raspberry Pi Imager showing custom image selection -->
![Raspberry Pi Imager with a DroidNet custom image file selected](images/rpi-imager-custom-image.png)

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
unzip -p droidnet-lite-zero2-w-v2.0.0.img.zip | sudo dd of=/dev/diskN bs=4M status=progress

# Eject safely
diskutil eject /dev/diskN   # macOS
sync                        # Linux
```

Replace `diskN` / `sdX` with your actual SD card device. Replace the filename with the
model you downloaded (`zero2-w`, `pi3`, or `pi4`).

## Step 4 — First Boot

Insert the SD card into your Pi and power it on.

The first boot takes longer than normal because the device:

- Expands the root filesystem to fill the SD card
- Generates a unique device identifier
- Checks for a hostname collision (see below)
- Configures and starts all services

**Allow 2–3 minutes** before attempting to connect.

## Step 5 — Connect and Verify

1. On your phone or computer, open the WiFi settings and connect to the network named
   **DroidNet-XXXX** (where XXXX is unique to your device, derived from its MAC address).
2. Use the password **`droidnet123`** (the default — you can change it later in Config).
3. Open **`http://192.168.4.1`** in a browser.
4. You should see the DroidNet Signal Booster dashboard.

<!-- screenshot:first-connect-dashboard - DroidNet dashboard as seen on first connection -->
![DroidNet dashboard after first connection showing AP mode and system health](images/dashboard-overview.png)

## Multiple Devices

If you are running more than one Signal Booster on the same network, the second device
automatically detects the hostname collision and renames itself. For example, a second device
named `droidnet` becomes `droidnet-02`, and the third becomes `droidnet-03`. This affects
the mDNS address (e.g. `droidnet-02.local`) but not the AP SSID, which is always the
MAC-derived `DroidNet-XXXX`.

> **Tip:** Give each device a unique name in **Config → Device Settings → Device Identity**
> so the auto-assigned hostnames are predictable and meaningful. See [[Network-Modes]] for
> more detail.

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
- **Device becomes `droidnet-02.local`** — A second device on the same network claimed the
  `droidnet` hostname first; see the Multiple Devices section above.

See [[Troubleshooting]] for more help.

---

## Related Pages

- [[Getting-Started]] — Hardware selection and first-time onboarding
- [[Network-Modes]] — AP mode, Client mode, and Tailscale remote access
- [[Config-Tab]] — Change the AP name and password, rename the device
- [[Updating]] — Installing updates after the initial flash
- [[Troubleshooting]] — Common problems and solutions
