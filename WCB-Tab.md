# WCB Tab

The WCB tab is where you watch a Wireless Communication Board (WCB), send it commands, edit its stored commands and keep backups of its configuration.

## What it does

The WCB tab works with the WCBs plugged into the Signal Booster by USB. For the board you pick, it lets you:

- Watch the board's serial output live and type commands to it.
- Send a command with one click from a row of preset buttons.
- Edit the board's **stored commands**, the named command lists that live on the board.
- Back up the board's whole configuration, and restore a backup to the board.

To change a board's settings (ports, baud rates, ESP-NOW, hardware version) or to update its firmware, use the **[[WCB-Wizard]]**. The Wizard calls stored commands **Stored Sequences**.

<!-- screenshot:wcb-overview - Connected WCB showing preset buttons, the connection summary line, live output with data, command input -->

![WCB tab with connected device, preset command buttons, and live output showing WCB data](images/wcb-overview.png)

The tab is **off until you switch it on**. Turn on **WCB Management** in **Config → Features → Optional Features**. Until then the WCB tab is hidden from the navigation bar; if you open it from a link, it shows a **Turn on in Config** button. See [[Config-Tab]].

## What you need

- A Signal Booster (see [[What-You-Need]]): a Raspberry Pi 3, 3B, 3B+, Pi Zero 2 W or Pi 4.
- At least one WCB (Greg Hulette's Wireless Communication Board), hardware version 1.0, 2.1, 2.3, 2.4, 3.1 or 3.2, running Greg Hulette's WCB firmware 7.0.1. The [[WCB-Wizard]] installs that firmware.
- A USB cable from the Booster to the WCB. Your droid's own boards connect to the WCB's serial ports (S1 to S5).
- Optional: more WCBs on the same ESP-NOW mesh.

![What you need for the WCB tab: Booster, WCB, your droid's serial boards and optional extra WCBs](images/diagram-need-wcb.png)

- **Signal Booster:** see [[What-You-Need]].
- **WCB** and **More WCBs:** this page and the [[WCB-Wizard]].
- **Your droid's serial boards:** see [[What-You-Need]].

**Already have WCBs?** Keep them. Plug one into the Booster with USB; the others stay on the mesh. See [[Adding DroidNet to Your Droid|Adding-DroidNet-to-Your-Droid]]. That page also covers moving a board to WCB 7.0.1, which moves its stored commands to a new store that older firmware cannot read.

## Set it up

1. Turn on **WCB Management** in **Config → Features → Optional Features**.
2. On the **WCB Boards** card in **Config → Features**, tick each USB device that is a WCB. Only ticked devices appear in this tab's **WCB Device** list. If none is ticked, the tab shows **Mark a board in Config**.
3. Switch on **Always-on** for each board you want backed up, checked by the setup check, or used by stream triggers, Display triggers, flourishes, lockout tokens, the Victron responder, the SHADOW button map or the HoloFan link. Always-on keeps the board's serial link open in the background so they can share it. Without it, **Backup Now** and scheduled backups do not work for that board. The card, its status and its Forget button are described on [[Config-Tab]], and what each feature asks of your WCBs is on [[Adding-DroidNet-to-Your-Droid]]. Then restart the Booster, because listeners start only when it boots: the card's **Reboot now** button does it. Until then the board's row reads **Starts after a restart**.
4. In the tab, pick the board in the **WCB Device** list. The tab connects to it.

Always-on is tied to the USB port the board is plugged into. Keep each WCB in the same port; if you move one, turn always-on on again for its new port, Forget the old one, and restart the Booster so the new listener starts.

## Everyday use

### The connection

The **Device Connection** card shows a badge, and one summary line under the list with the board, its firmware version and how the tab is connected.

| Badge | Meaning |
| --- | --- |
| **Connected (always-on)** | The tab shares the board's always-on connection. There is no Disconnect button. |
| **Connected (temporary)** | The tab opened its own connection. It ends when you click **Disconnect** or close the page. A **Set up always-on in Config** link appears. |
| **Paused (WCB Wizard)** | The WCB Wizard is connected to this board. Live output, Comlink, stream and Display triggers, flourishes, lockout tokens, the Victron responder, the SHADOW button map and the HoloFan link pause for it until you disconnect in the Wizard. The banner has an **Open WCB Wizard** button. |
| **Disconnected** | Not connected. |

If you switch boards while the stored-command table holds edits that are not on the board yet, the tab asks before it throws them away.

### Live output and commands

The **Live Output** card shows everything the board sends.

- **Auto-scroll** keeps the newest line in view (on by default).
- **Timestamps** adds a time to each line. The times come from the Booster. A badge appears when the Booster's clock and your browser's clock disagree noticeably, and says by how much.
- **Copy** copies the output, and **Clear** empties it.
- Drag the handle under the output to change its height.

To send a command, type it in the box under the output and press **Enter** or click **Send**. Let a command finish before you send the next: a **BACKUP** can take up to 30 seconds.

### Preset buttons

Buttons next to the **WCB Device** list send a command with one click. Each board has its own set. Click **Edit presets** to rename a button (up to 20 characters), change its command (up to 100), add one with **+ Add Command**, remove one, or **Reset to Defaults**. A reset only takes effect when you click **Save**.

### Stored commands

The **Stored Commands** card lists the board's stored commands, loaded from the board when you connect. Each row has a **KEY** (up to 15 letters and digits) and a **VALUE**. A command such as `;C<key>` runs a stored command by its key. [[Automating-with-WCB-Commands]] shows how DroidNet's triggers use them.

Each row has these buttons:

| Button | What it does |
| --- | --- |
| **Test** | Sends the value to the board now, one command at a time, without storing it. |
| **Update** | Stores this row on the board. The row stays highlighted until the board answers that it stored it. |
| **Remove** | Deletes the key from the board, after you confirm. |
| **Builder** | Opens a guided form for the value, in place of typing raw text. The form comes from the board command library. |

At the top and bottom of the card:

- **Add** adds an empty row. Start a value with `***` to make it a comment; comments are coloured.
- **Update All** stores every row, one after another. If three rows in a row get no answer from the board, it stops there and says the rest weren't sent. A message at the end says how many the board saved, which it refused and why, and which got no answer. Rows the board did not save stay highlighted.
- **Clear All** deletes every stored command from the board, after you confirm. Export first to keep a copy.
- **Delimiter parsing** shows the board's command delimiter (`^` unless you changed it on the board) as line breaks. The stored value is unchanged.
- **Delay between commands (Update All)** is a slider from 100 to 1000 ms, 250 by default. Raise it if some commands do not stick.
- **Export** saves the rows as a `.json` file. **Import** loads one and replaces the table; imported rows are unsaved until you click **Update All**.
- **KEY** and **VALUE** have filter boxes.
- **Update Library**, with the library version beside it, downloads a newer board command library for **Builder** from the community catalog, without a system update.

A value counter turns amber above 250 characters and red above 500. A value that contains the board's command start text (`^?` by default) cannot be stored, because the firmware reads it as the start of a new command. The tab keeps that row highlighted, does not send it, and says why.

<!-- screenshot:wcb-stored-commands - Stored Commands table with filters, Delay between commands (Update All) slider, Export/Import, and Configuration Backups history -->

![Stored Commands interface with backup history and restore options](images/wcb-stored-commands.png)

## Configuration backups

The **Configuration Backups** card keeps backups of the whole board configuration on the Booster, not in your browser. Each board has its own list.

- **Backup Now** asks the selected board for its configuration and adds an entry (up to 30 seconds). It needs the board's always-on listener to be running: **Always-on** switched on for the board, and the Booster restarted since. Without it the tab reports that backups require an always-on listener.
- The **Auto** badge shows whether scheduled backups are on and how often. Scheduled backups also run only for boards whose always-on listener is running. The gear opens **Backup Settings**.
- **Delete Board's Backups** deletes every backup of the selected board and keeps other boards' backups.

**Backup Settings**:

| Setting | Range | Default |
| --- | --- | --- |
| Enable automatic backups | On or off | On |
| Backup Interval (hours) | 0.5 to 24 | 1 |
| Max Backups to Keep | 5 to 500, kept for each WCB | 50 |
| Save all backups | On or off | Off: only a changed configuration is saved |

The **Danger zone** in the same dialog has **Delete all backups (every board)**. After deleting backups, Comlink's stored-command list for a board stays empty until that board's next backup.

Each backup row shows the date and time, the board's WCB number and MAC, a checksum and a summary of what changed since the backup before. Page through a long list with **Prev** and **Next**.

- **Details** shows the backup information, the changes from the previous backup, a summary and the raw backup text, with a **Copy** button to restore on another device.
- **Delete** removes one backup.
- A failed backup shows **ERROR** with the reason and a **Retry** button.

### Restoring a backup

1. Click **Restore** on a backup row. The dialog says which board it restores **To**.
2. Choose the mode:
   - **Board is already set up** restores the exact backed-up state. Use it when the board still uses this backup's command delimiter.
   - **Board was just factory-reset** starts from the default `^` delimiter and applies the backed-up settings, including a custom delimiter.
3. Optionally click **Preview** to read the commands first.
4. Click **Restore**. The tab scrolls to Live Output so you can watch it.
5. If the backup changes the hardware version, MAC octets, WCB number, mesh channel, Kyber or Maestro remote mode or WiFi, the tab asks **Reboot the WCB?** Click **Reboot WCB**: those settings take effect only after the reboot.

Restoring overwrites the board's current configuration. If the backup came from a different board, the dialog says so and asks you to tick **I understand. Restore this backup onto this board.** The restore replaces that board's settings, including its WCB number and MAC octets.

## WCB setup check

DroidNet checks each WCB that has an always-on listener for the settings its features need. When something is missing, a **WCB setup needs attention** banner shows on every tab with a **Review and fix** button.

The **WCB setup check** dialog lists each finding as a **Problem**, **Warning** or **Note**, with the board and the features it affects. A finding can offer fix buttons. A fix shows the commands it will send, asks you to confirm, sends them, then reads the board's configuration again to check the change took. **Ignore** hides a setting you set that way on purpose, and **Stop ignoring** brings it back. **Check again** runs the check again.

<!-- screenshot:wcb-health-dialog - WCB setup check dialog with a Warning finding, its fix button and the Ignore button -->

![WCB setup check dialog with a Warning finding, its Echo mesh broadcasts to USB fix button and Ignore](images/wcb-health-dialog.png)

## WCB commands

Send commands from the **Live Output** box or the preset buttons. These are the default presets:

| Button | Command |
| --- | --- |
| **BACKUP** | `?BACKUP` |
| **CONFIG** | `?CONFIG` |
| **STATS** | `?STATS` |
| **MAESTRO LIST** | `?MAESTRO,LIST` |
| **KYBER LIST** | `?KYBER,LIST` |
| **IDENTIFY** | `?IDENTIFY` |
| **WDP** | `?WDP` |
| **WDP DUMP** | `?WDP,DUMP` |
| **WDP POLL** | `?WDP,POLL` |
| **DON** | `?DON` |
| **DOFF** | `?DOFF` |

**BACKUP** reads the whole configuration and **CONFIG** a summary. **MAESTRO LIST** shows the Maestro routing stored on the board. The **WDP** presets show the boards the WCB has heard on the mesh, give that list in machine-readable form, and make the board announce itself and ask for the others' announcements now. **DON** and **DOFF** turn the board's debug output on and off. For the rest, send `?HELP` to the board, or see the command reference in [Greg Hulette's WCB repository](https://github.com/greghulette/Wireless_Communication_Board-WCB).

DroidNet's own triggers (`@A`, `@D`, `@F`, `@LOCK`, the Victron answer and `;M`) are covered on [[Automating-with-WCB-Commands]].

### Wiring a Maestro for `;M`

A WCB runs a Maestro through the Booster with a `;M` command. That command is explained only on [[Automating-with-WCB-Commands]]. The WCB side is set up like this:

1. Wire the WCB S-port's TX to the Maestro's RX pin. To read a reply from the Maestro (the get-queries in [[Automating-with-WCB-Commands]]), also wire the Maestro's TX to the same S-port's RX. The Maestro must be in USB Dual Port mode; if it isn't, the [[Maestro-Tab]] shows a **Serial Mode Issue** with a **Fix Now** button.
2. Register the wiring on the WCB: `?MAESTRO,M<id>:W<wcb>S<port>:<baud>`. For example, `?MAESTRO,M2:W2S1:57600` puts Maestro 2 on WCB 2, S-port 1. The `<id>` is a slot from 1 to 8, and S3 to S5 do not accept more than 57600. Register one slot per S-port. On S1, give the slot the WCB's own number. Slot ids stop at 8, so on a WCB numbered 9 or higher, put the Maestro on S2 to S5 instead.
3. Use the **MAESTRO LIST** preset to confirm the routing is stored.

The baud you register must be the **WCB link baud** of that Maestro in the [[Maestro-Tab]], or every command arrives garbled and nothing happens. The default is 57600, and you can change it for each Maestro. Do not give the Maestro's TTL port an always-on listener; the Booster reserves that port.

## Troubleshooting

**The WCB Device list is empty.** No device is marked as a WCB. Tick yours on the **WCB Boards** card in Config.

**The badge says Paused (WCB Wizard).** The Wizard is connected to this board. Disconnect in the [[WCB-Wizard]].

**The tab lost the board after I moved the cable.** Always-on is tied to the USB port. Plug the board back where it was, or turn always-on on again for the new port in Config, Forget the old one, and restart the Booster.

**Rows stay highlighted after Update All.** The board refused them, did not answer, or the value cannot be stored (see Stored commands above). The message at the end of Update All names the keys and the reason. Raise the delay slider if the board did not answer.

**Backup Now says backups require an always-on listener.** Switch on **Always-on** for the board on the **WCB Boards** card in Config and restart the Booster (the row reads **Starts after a restart** until you do, and **Reboot now** is in the card), then try again.

**A backup shows ERROR.** Click **Retry**. If it keeps failing, check that the board answers `?BACKUP` in the Live Output box.

**A `;M` command does nothing.** The most common cause is a baud mismatch between the WCB S-port and the Maestro's **WCB link baud**. See Wiring a Maestro for `;M` above, and [[Automating-with-WCB-Commands]] and the [[Maestro-Tab]] for more.

**Garbled or missing output.** The [[Serial-Tab]] will not open a port that has an always-on listener; it offers **Open in WCB tab** instead. A raw connection from your own tools (a terminal program over SSH, a script) would compete with the listener and garble both. Use this tab, which shares the connection.

## Related pages

- [[Config-Tab]]: switch the WCB tab on, mark your WCBs and set up always-on
- [[WCB-Wizard]]: change a board's settings and update its firmware
- [[Automating-with-WCB-Commands]]: `;M`, `@A`, `@D`, `@F`, `@LOCK` and the Victron answer
- [[Adding-DroidNet-to-Your-Droid]]: what each feature asks of your WCBs
- [[USB-Devices-Tab]]: see connected USB devices
- [[Serial-Tab]]: the general serial monitor
- [[Comlink-Tab]]: send WCB commands from the phone app
- [[Troubleshooting]]: WCB connection and flashing problems
