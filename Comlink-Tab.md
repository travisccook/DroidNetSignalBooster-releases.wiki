# Comlink Tab

## What it does

Comlink is the droid's remote control. The Comlink phone app (and Comlink View, the same kind of remote in any browser)
sends commands to your Booster over WiFi, and the Booster passes them to a WCB or another serial device. The Comlink
tab, called **Comlink Stats** in the navigation bar, shows what the Booster has received. This page covers all of it:

- **Comlink Stats**, the tab in the console
- **Comlink View**, the remote in your browser
- the **Droidnet Comlink** iPhone and iPad app
- **command sync** between the app and the Booster's own command list

<!-- screenshot:comlink-tab-overview - Comlink tab showing Connection Status, Statistics card, and Command History table with fabricated R2-style commands -->

![Comlink tab showing Connection Status card, Statistics card, and Command History table](images/comlink-tab-overview.png)

## What you need

- A Signal Booster (see [[What-You-Need]]).
- A phone or computer on the Booster's WiFi network: an iPhone or iPad running the [Droidnet Comlink app](https://apps.apple.com/us/app/droidnet-comlink/id6748568266), or any phone or computer with a browser, using Comlink View.
- A place for the commands to go: usually a WCB plugged into the Booster by USB. In **Config** you can send them to another USB serial device or a GPIO pin instead.

![What you need for Comlink: a phone or computer, the Booster and a WCB](images/diagram-need-comlink.png)

- **Phone or computer:** this page.
- **Signal Booster:** see [[What-You-Need]].
- **WCB:** see [[WCB-Tab]].

**Already have WCBs?** Plug one into the Booster by USB and Comlink sends it the commands. It passes them on unchanged.

## Set it up

1. Open **Config** and go to **Features**. In **Optional Features**, switch on **Comlink Remote Control** ("Take commands
   from the Comlink phone app over Wi-Fi"). The **Comlink Stats** tab appears.
2. In the **Comlink Output** card that appears below, choose where the commands go and click **Save Settings**.
   Saving restarts the Comlink service.

   | Setting                                          | What it does                                                                                            |
   | ------------------------------------------------ | ------------------------------------------------------------------------------------------------------- |
   | **Send Commands To**                             | **A USB serial device** or **A GPIO pin (software serial)**                                             |
   | **USB Device**                                   | The device to use. Shown when you send to a USB serial device                                           |
   | **GPIO Pin**                                     | The pin to use. GPIO 27 (Pin 13) is the recommended one. Shown when you send to a GPIO pin              |
   | **Fallback Baud Rate**                           | Used only when the device has no always-on listener and no baud rate it last worked at (default 115200) |
   | **End each command with a carriage return (CR)** | On by default. WCBs need it on                                                                          |

3. Connect your phone to the Booster's WiFi. In AP mode that is the **DroidNet-XXXX** network. Open the Comlink app,
   which finds the Booster by itself, or open Comlink View in a browser (below).

The **Sends To** line on the Comlink Stats tab shows the current output, with a **Change in Config** link.

## Everyday use

### Comlink Stats

The tab has three cards.

**Connection Status** has a Running or Stopped badge, **Command Port** (8080), **Discovery Port** (8081), **Device
Name**, **IP Address**, **Commands Received** and **Sends To**.

**Statistics** shows **Total**, **Today** and **Unique** command counts, the time of the **Last Command** and your
**Top Commands**. The counts come from the full history, not just the filtered view.

**Command History** lists the 100 most recent commands, newest first. The Booster keeps the last 1,000. Use the filter
(**All**, **Last Hour**, **Last 24h**, **Last Week**), **Refresh** to reload, and **Clear** to delete the history for
good. Columns:

| Column      | What it shows                                                    |
| ----------- | ---------------------------------------------------------------- |
| **Time**    | When the command arrived                                         |
| **Source**  | Where it was sent from, for example `comlink_service` for the phone app and `web` for Comlink View |
| **Command** | The command text                                                 |
| **Target**  | Where the Booster sent it (`usb` or `gpio`)                      |
| **Status**  | **success** or **error**                                         |

Comlink commands also show in the [[Serial-Tab]] with a lightning bolt in front.

If the history file is damaged (for example by a power loss), the Booster keeps the damaged copy under a new name and
starts a fresh history.

### The announcement

Every 5 seconds the Booster announces itself on the network so the app can find it. The announcement also carries
what the app shows next to your droid: the Victron battery readings when a SmartShunt is connected and its reading is
fresh (under 2 minutes old), the HCR volume, and the droid's controller batteries (SHADOW). The remote's battery chip
shows the same SmartShunt reading.

## Comlink View

Comlink View is a phone-friendly remote that runs in any browser: open `http://<your Booster's name>.local/comlink`, or
click **Open Comlink View** at the top of the Comlink Stats tab. It works even when the Comlink feature is switched off
or the phone-app service is stopped, because it sends through the Booster's web page.

<!-- screenshot:comlink-view-control - Comlink View on a phone, Control tab with category chips, command buttons and the HCR Volume card -->

![Comlink View on a phone: the HCR Volume card, category chips and command buttons](images/comlink-view-control.png)

The header shows the Booster's name and address, a dot for the Comlink service (it turns amber when the last command
sent from the page failed), the battery chip when a SmartShunt reports, and the controller batteries. Two buttons open
the Signal Booster console and the command history. A bar at the bottom switches between three tabs.

### Control

Your commands are buttons. Tap one to send it: it shows a sending state, then flashes green on success or red on a
failure, with a message saying why. Category chips at the top filter the buttons (**All**, or any mix). Each button has
a small pencil that opens its editor. Two icons in the title bar sort the buttons and open a **full-screen** grid.

When this Booster's WCB handles the HCR, an **HCR Volume** card appears with **Vocalizer**, **WAV A** and **WAV B**
sliders (0 to 99). The **HCR volume** section of [[HCR-Tab]] says what that needs and when the card can read the levels
back.

### Commands

The list of every command, with a search box and category filter.

- **+** adds a command. Give it a **Name**, pick its **Categories**, and build the command with the WCB Command Builder,
  or type it in the **Raw command** field, which overrides the builder.
- The **...** menu has **Import** and **Export**. Import reads a Comlink export file and offers **Add New Only**
  (recommended), **Merge Intelligently** or **Replace Existing**.

### Settings

- **Grid layout:** portrait and landscape columns and button heights, with a preview.
- **Sort defaults:** for Control and for Commands, group by category and sort A-Z, by created or by modified.
- **Categories:** add, edit, delete and reorder. A command's first category colours its button.
- **Appearance:** Light, Dark or System.
- **History:** **Clear history**.
- **About:** the version and a link back to the console.

<!-- screenshot:comlink-view-settings - Comlink View Settings tab scrolled to the end of Sort defaults, Categories and the Sync with Comlink section -->

![Comlink View Settings tab with the end of Sort defaults, Categories and the Sync with Comlink section](images/comlink-view-settings.png)

## Command sync with the Comlink app

The Comlink app and Comlink View each keep their own command list. Command sync makes one list a copy of the other, in one
direction, so you can build your buttons in one place. Only commands and categories are copied: grid layout, sort
settings and history are not.

- **This iPhone → Web** replaces the Booster's list with the phone's.
- **Web → This iPhone** replaces the phone's list with one Booster's list, and iCloud carries it to your other
  devices.

You set sync up on the phone, because the Booster cannot reach the phone. In the app open **Settings → Web Sync**,
choose the direction and the Booster (or Boosters, for phone to web), give the phone a name, and tap **Sync Now**.
**Keep in Sync** repeats the copy about every 30 seconds while the app is open on the droid's WiFi. The name you give
the phone shows on the Booster's page.

On Comlink View, the **Settings** tab shows the state:

- While a sync keeps running, a **Sync with Comlink** section says which phone is syncing and in which direction, and has a **Stop
  syncing** button.
- When it is not running, a line under **Categories** says when the list was last synced.

If you edit a list that a phone keeps replacing, Comlink View first asks **Synced from your phone**, because the next
sync replaces your change. Choose **Edit anyway**, **Stop syncing** or **Cancel**. It asks once per visit.

The list refreshes by itself about every 30 seconds, so a push from the phone shows up without a reload. If someone
else changed the list while you were editing, your save is refused with a message and nothing is lost: make the change
again.

## Comlink on Apple Watch

By default Apple Watch goes back to the watch face 2 minutes after you lower your wrist, so you have to open Comlink
again (for example from its complication) before your buttons are back. Consider letting Comlink stay up longer:

1. On the Watch, open **Settings** → **General** → **Wake Screen** → **Return to Clock**.
2. Scroll down to the list of apps and choose **Droidnet Comlink**.
3. Choose **After 1 hour**.

Raise your wrist within the hour and Comlink is still there, buttons ready. One hour is the longest watchOS allows, and
only this setting can change it: the app cannot. On a Watch with Always On, Comlink also stays on screen, dimmed, while
your wrist is down.

## Troubleshooting

### No commands appear in the history

- Check that **Comlink Remote Control** is on in **Config → Features → Optional Features**.
- Check that the phone is on the Booster's network, and that nothing blocks UDP ports 8080 and 8081 (a router firewall
  or a VLAN, for example). In AP mode the phone must be on **DroidNet-XXXX**.

### Commands arrive but go nowhere

- Open the **Comlink Output** card in Config and check **Send Commands To** and the device. The device must be plugged
  in and visible in the [[USB-Devices-Tab]].
- Check the baud rate. If the WCB has an always-on listener, Comlink uses its settings; the **Fallback Baud Rate**
  matters only without one.
- If you get no serial output at all, a baud-rate mismatch is the most common cause.

### Comlink View says it cannot reach the Booster

Check that you are on the droid's WiFi, then tap **Retry**.

### The dot in Comlink View is amber

The last command sent from that page failed. It clears after the next command that works.

### A command ran twice

Check the history before you send it again. The Booster does not retry after a timeout, so a command that timed out
may still have run.

### My edits in Comlink View keep disappearing

A phone is syncing its list to this Booster. Open **Settings** in Comlink View and tap **Stop syncing**, or turn off
**Keep in Sync** in the app.

## Related pages

- [[Config-Tab]]: switch Comlink on and set the output
- [[Serial-Tab]]: Comlink commands show with a lightning bolt
- [[WCB-Tab]]: boards and the always-on listener
- [[Victron-Tab]]: the battery readings in the announcement
- [[USB-Devices-Tab]]: see and name connected serial devices
