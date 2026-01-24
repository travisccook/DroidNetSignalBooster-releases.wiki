# Updating Your Device

DroidNet Signal Booster supports automatic update checking and one-click installation.

## Automatic Updates

By default, your device checks for updates daily. When an update is available:

1. A notification badge appears in the header
2. The System Update section shows details
3. Click **Update Now** to install

## Manual Update Check

1. Go to **Config** tab
2. Scroll to **System Update**
3. Click **Check for Updates**

## Installing Updates

### From GitHub (Recommended)

1. When an update is available, click **Update Now**
2. Confirm the installation
3. Wait for download and installation
4. Device will restart automatically

### Manual Upload

If your device doesn't have internet access:

1. Download the update package from [Releases](https://github.com/travisccook/DroidNetSignalBooster-releases/releases)
2. Go to **Config** → **System Update** → **Manual Update**
3. Select the `.zip` file
4. Click **Upload Update**

## Update Settings

Configure automatic updates in **Config** → **System Update** → **Update Settings**:

- **Automatically check for updates**: Enable/disable auto-check
- **Check Interval**: How often to check (6h, 12h, daily, weekly)

## Force Reinstall

If you need to re-apply the current version (for troubleshooting or ensuring a clean installation):

1. Go to **Config** → **System Update**
2. Enable **Force reinstall** option
3. Click **Update Now**
4. The update will be re-downloaded and applied even if you're already on the latest version

This is useful when:

- You suspect file corruption
- A previous update didn't complete cleanly
- You want to ensure all files are at their expected state

## Version Information

- Current version shown in the System Update card header
- Version format: `MAJOR.MINOR` (e.g., `1.5`)
- Major versions = new images (breaking changes)
- Minor versions = update packages (cumulative)

## Rollback

If an update fails, the system automatically rolls back to the previous version. Manual rollback is not currently supported.

## Troubleshooting Updates

- **Update check fails**: Verify internet connection
- **Download fails**: Check available disk space
- **Installation fails**: Check update log for errors

See [[Troubleshooting]] for more help.
