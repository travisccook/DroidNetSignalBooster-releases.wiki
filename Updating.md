# Updating Your Device

DroidNet Signal Booster checks for updates automatically and can install them in one click — no Pi
terminal access required. Updates are cumulative packages delivered as `.zip` files over your
device's internet connection.

## How Versions Work

The version number follows `MAJOR.MINOR.PATCH` format and is shown, for example, as `v3.0.0` in the badge on the
System Update card.

- **MAJOR** releases, such as 3.0, bring significant new features. Fresh SD cards are flashed from the images on the
  major release (see [[Installation]]), but a Booster that is already running DroidNet does not need a new image.
- **MINOR** and **PATCH** releases are delivered as standard update packages through the web interface.

### Updating from 2.x to 3.0

**No re-flashing required.** If you are running a 2.x Booster, the 3.0 update arrives through the same in-place web
interface flow as any other update. Your Booster must be in **Client Mode with internet access** (the update downloads
from GitHub):

1. Open the web interface at `http://droidnet.local` (or your Booster's own name) and go to
   **Config → System → System Update**.
2. Click **Check for Updates**.
3. When the 3.0 update is shown, click **Update Now** and confirm.

The Booster downloads the full package, applies it in place, and restarts. Your SD card does not need to be removed or
re-flashed, and you will be running DroidNet 3.0 after the restart. See [[What's New in 3.0|Whats-New-in-3.0]] for what
changed.

> **No internet on the Booster?** You can still update offline: download the `droidnet-update-3.0.0.zip` package from
> the release and upload it via **Config → System → System Update → Manual Update** (this works in AP mode too).

A droid with several Boosters can update them all from one place: see [[Droid-Tab]].

## Automatic Update Checks

The Booster checks for updates by itself, silently, as the **Check automatically** menu says (**Every 6 hours**,
**Every 12 hours**, **Daily** or **Weekly**; see [Update Settings](#update-settings)). It looks in the background
every hour, starting 5 to 10 minutes after it starts up, and checks only when one is due. Opening the web interface in
a new browser tab also checks only when one is due. **Never** means no automatic checks at all. Checking needs Client
Mode with internet access. After the in-place 3.0 install, the first automatic check is due within about 5 minutes and,
like every later one, follows your setting. When a new version is found:

1. An amber badge with the new version number (for example, **Update v3.0.0**) appears in the page header. Clicking it
   jumps directly to the System Update card.
2. An **Update Available** banner appears inside the System Update card showing the new version
   number, your current version, the download size and release date when known, and an inline **What's new**
   changelog pulled from the published release.
3. Two buttons appear: **Update Now** and **Dismiss**. A link in the banner takes you to the Droid tab to update
   every Booster in the droid.

When you open the web interface while an update is waiting, a message also appears for a few seconds (for example,
**Update available: v3.0.0**), once per browser session, whichever check found the update. It does not appear
for a version you dismissed, or when **Check automatically** is set to **Never**. The banner and the header badge are
not affected.

> **Note:** The device must be in Client Mode with an active internet connection for automatic or
> manual checks to reach the update server. In AP Mode the check will report that the update server
> could not be reached — this is expected, not an error. Connect the device to your home WiFi
> first (see [[Network-Modes]]).

## Checking for Updates Manually

1. Open the **Config** tab and choose **System** in the section bar.
2. Find the **System Update** card.
3. Click **Check for Updates**.

The card shows your current version as a badge (for example, `v3.0.0`) next to the card title at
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
device. Stay on the page until the download finishes and Update Output shows "Installation started". After
that the update carries on even if you leave.

### Manual Upload

Use this path when your device has no internet access:

1. Download the update package (`.zip`) from the
   [Releases page](https://github.com/travisccook/DroidNetSignalBooster-releases/releases).
2. In **Config** → **System** → **System Update**, click the **Manual Update** disclosure to expand it.
3. Choose the `.zip` file in the **Upload Package** field.
4. Click **Upload Update**.
5. Confirm the dialog — the device will restart after the update is applied.

The same progress bar and Update Output console appear during a manual upload.

## Dismissing an Update Notification

The **Dismiss** button in the update banner hides the notification for the version that was offered: the header
badge clears and the banner disappears, but the update is still available.

A dismissed version stays dismissed for automatic checks: the badge and the banner stay away. They come back only
when you press **Check for Updates** or when a newer version comes out. Opening the Droid tab does not bring them back;
it still marks that Booster with the up-arrow, and **Update All** includes it. Nothing is installed until you click
**Update Now**.

## Update Settings

Next to **Check for Updates** on the System Update card is the **Check automatically** menu, with the choices
**Never**, **Every 6 hours**, **Every 12 hours**, **Daily** (the default) and **Weekly**. It is saved as soon as you
change it.

This menu sets how often the Booster checks by itself: the background check, and the check when the web interface or
the Droid tab opens (see [Automatic Update Checks](#automatic-update-checks)). **Never** turns those off. **Check for
Updates** on this card, and the Droid tab's **Check for Updates** button, always check.

Checking needs an internet connection (Client mode). An update is only installed when you choose to install it.

## After an Update: Reload the Page

A browser tab can keep showing the old page after the Booster updates, for example a tab left open or restored by your
browser. When a page is older than the Booster, a bar appears at the bottom of the page: **This page is out of date**,
with a **Reload now** button. It never reloads by itself, because the page may hold unsaved work. Click **Reload now**
when you are ready. After a successful update, the System Update card also offers **Reload now**.

## Rollback on Failure

Before applying any update the device creates a backup of the current installation. If the update
fails partway through, the system automatically restores the backup and restarts services. The
Update Output console shows the rollback progress.

If the installed files are applied successfully but services do not return to a healthy state after
restart, the update is reported as **failed** and the backup is retained for manual recovery. In
this case the device may still be running the new code — check the version badge to confirm which
version is actually running. See [[Troubleshooting]] for further guidance.

## Troubleshooting Updates

| Symptom                                                                   | Likely cause                                                                                   | What to do                                                                                                                  |
| ------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Check says "Couldn't reach the update server" and opens **Manual Update** | Device is in AP Mode or has no internet                                                        | Switch to Client Mode and connect to WiFi before checking, or install a package under Manual Update. See [[Network-Modes]]. |
| "You are running the latest version" shown                                | You are on the latest release                                                                  | No action needed.                                                                                                           |
| Download fails partway                                                    | Insufficient disk space or intermittent connection                                             | Check available disk on the Dashboard, then retry.                                                                          |
| Update Output shows "Services unhealthy after update"                     | A required service did not start                                                               | The backup is retained. Check the full Update Output log for the failing service name, then contact support.                |
| Banner reappears after Dismiss | Dismiss holds for automatic checks. The banner comes back only after **Check for Updates**, or when a version newer than the one you dismissed comes out | Install the update, or dismiss it again; it will not install without your confirmation. |

## Related Pages

- [[Config-Tab]] — full Config tab reference, including the System Update card location
- [[Droid-Tab]] — update every Booster in a droid from one place
- [[Whats-New-in-3.0]] — what changed in 3.0
- [[Network-Modes]] — switching to Client Mode to reach the update server
- [[Troubleshooting]] — update and connection troubleshooting
- [[Installation]] — first-time SD card flashing
