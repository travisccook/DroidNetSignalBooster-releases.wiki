# Updating Your Device

DroidNet Signal Booster checks for updates automatically and can install them in one click — no Pi
terminal access required. Updates are cumulative packages delivered as `.zip` files over your
device's internet connection.

## How Versions Work

The version number follows `MAJOR.MINOR.PATCH` format and is displayed as, for example, `v2.0.x`
in the System Update card.

- **MAJOR** version bumps (for example, 1.x → 2.0) represent significant new features or
  architecture changes. These are delivered as full disk images that must be flashed to a new SD
  card — or, if offered through the normal update flow, installed as a comprehensive update package.
- **MINOR** and **PATCH** releases are delivered as standard update packages through the web
  interface. No re-flashing required.

### Upgrading from 1.x to 2.0

**No re-flashing required.** If you are running a 1.x device, the 2.0 update arrives
through the same in-place web interface flow as any other update. Your device must be in
**Client Mode with internet access** (the update downloads from GitHub):

1. Open the web interface at `http://droidnet.local` and go to **Config → System Update**.
2. Click **Check for Updates**.
3. When the 2.0 update is shown, click **Update Now** and confirm.

The device downloads the full 2.0 package, applies it in place, and reboots. Your SD card
does not need to be removed or re-flashed. After the reboot you will be running DroidNet 2.0.

> **No internet on the device?** You can still update offline: download the
> `droidnet-update-2.0.60.zip` package from the release and upload it via
> **Config → System Update → Manual Update** (this works in AP mode too).

## Automatic Update Checks

By default, the device silently checks for updates **daily** in the background (requires Client
Mode with internet access). When a new version is found:

1. An amber **Update** badge appears in the page header. Clicking it jumps directly to the System
   Update section.
2. An **Update Available** banner appears inside the System Update card showing the new version
   number, your current version, and an inline **What's new** changelog pulled from the published
   release.
3. Two buttons appear: **Update Now** and **Dismiss**.

> **Note:** The device must be in Client Mode with an active internet connection for automatic or
> manual checks to reach the update server. In AP Mode the check will report that the update server
> could not be reached — this is expected, not an error. Connect the device to your home WiFi
> first (see [[Network-Modes]]).

## Checking for Updates Manually

1. Open the **Config** tab.
2. Scroll to **System Update**.
3. Click **Check for Updates**.

The card shows your current version as a badge (for example, `v2.0.x`) next to the card title at
all times.

## Installing an Update

### From the Internet (Recommended)

When an update banner is showing:

1. Review the **What's new** changelog in the banner.
2. Click **Update Now**.
3. Confirm the dialog — it warns that the device will restart automatically after installation.
4. A **progress bar** appears showing the download percentage. For large packages where the server
   does not report a file size, the bar shows the downloaded megabytes instead.
5. An **Update Output** console expands below the card. It shows live log lines as the package is
   downloaded, verified, backed up, applied, and services restarted. Use **Copy** to grab the full
   log or **Clear** to reset it.
6. When installation is complete, the console shows a success message with the new version number.
   Refresh the page to load the updated interface.

The entire process — download, verification, backup, apply, and service restart — happens on the
device. You do not need to stay on the page, but leaving it will stop the live console output (the
update continues in the background).

### Manual Upload

Use this path when your device has no internet access:

1. Download the update package (`.zip`) from the
   [Releases page](https://github.com/travisccook/DroidNetSignalBooster-releases/releases).
2. In **Config** → **System Update**, click the **Manual Update** disclosure to expand it.
3. Click **Upload Package** and select the `.zip` file.
4. Click **Upload Update**.
5. Confirm the dialog — the device will restart after the update is applied.

The same progress bar and Update Output console appear during a manual upload.

## Dismissing an Update Notification

The **Dismiss** button in the update banner hides the notification for the specific version that
was offered. Dismissal is passive: the header badge clears and the banner disappears, but the
update is still available. The dismissed state is saved on the device, so background checks after
a restart will continue to respect it and will not re-show the banner. If you later click
**Check for Updates** manually, the banner reappears because an explicit check always bypasses
the dismissed state.

## Update Settings

Expand **Update Settings** inside the System Update card to configure automatic checking:

| Setting | Options | Default |
|---------|---------|---------|
| Automatically check for updates | On / Off | On |
| Check Interval | Every 6 hours / Every 12 hours / Daily / Weekly | Daily |

Click **Save Settings** after making changes.

## Rollback on Failure

Before applying any update the device creates a backup of the current installation. If the update
fails partway through, the system automatically restores the backup and restarts services. The
Update Output console shows the rollback progress.

If the installed files are applied successfully but services do not return to a healthy state after
restart, the update is reported as **failed** and the backup is retained for manual recovery. In
this case the device may still be running the new code — check the version badge to confirm which
version is actually running. See [[Troubleshooting]] for further guidance.

## Troubleshooting Updates

| Symptom | Likely cause | What to do |
|---------|-------------|------------|
| Check returns "Failed to connect to update server" | Device is in AP Mode or has no internet | Switch to Client Mode and connect to WiFi before checking. See [[Network-Modes]]. |
| "You are running the latest version" shown | You are on the latest release | No action needed. |
| Download fails partway | Insufficient disk space or intermittent connection | Check available disk on the Dashboard, then retry. |
| Update Output shows "Services unhealthy after update" | A required service did not start | The backup is retained. Check the full Update Output log for the failing service name, then contact support. |
| Banner reappears after Dismiss | You clicked **Check for Updates** manually — explicit checks always bypass the dismissed state | Either install the update or leave it dismissed; it will not install without your confirmation. |

## Related Pages

- [[Config-Tab]] — full Config tab reference, including the System Update card location
- [[Network-Modes]] — switching to Client Mode to reach the update server
- [[Troubleshooting]] — update and connection troubleshooting
- [[Installation]] — first-time SD card flashing
