# What's New in 3.0

DroidNet 3.0 turns the Signal Booster into the hub for the whole droid. Its headline features are HCR management, which backs up and edits your HCR's SD card from the browser without opening the droid; flourishes, which move the dome and pie panels along with HCR sounds; and DroidNet forks of community firmware for SHADOW, R-Series logic engines, PSI Pro and FlthyHPs. The forks are what tie those boards into DroidNet: the SHADOW tab edits the button map only on DroidNet-SHADOW-C2B5, and the logic engines, PSI Pro and holoprojectors appear on the Droid tab only with DroidNet's builds. It also adds tabs for CHiRP, the SHADOW controller and the HoloFan (with DroidNet's firmware on the fan), a WDP card on the Droid tab that maps the droid's WCBs, a media editor for your videos and sounds, and a rebuilt interface that works on a phone.

If your Booster already runs DroidNet 2.x, you update in place from the web interface: see [[Updating]]. For a fresh SD card, see [[Installation]].

**Update your WCBs to 7.0.1.** 3.0 ships Greg Hulette's WCB firmware 7.0.1, which covers every DroidNet feature. Back each board up on the [[WCB tab|WCB-Tab]], then update it in the [[WCB Wizard|WCB-Wizard]]. On its first boot, 7.0.1 moves the board's stored commands into a new store that older firmware can't read: see [Moving a board to WCB 7.0.1](Adding-DroidNet-to-Your-Droid#moving-a-board-to-wcb-701).

**Some features need extra hardware or DroidNet firmware**, among them the HCR tab, flourishes, SHADOW, the HoloFan, and R-Series, PSI Pro and FlthyHPs boards announcing themselves on the WDP card. See [[What-You-Need]].

## All tabs

- The interface works on phones and no longer flashes light while a page loads in dark mode. Dialogs and messages appear inside the page instead of as browser pop-ups.
- The address keeps the current tab, and the tab bar stays in view as you scroll. See [[Web Interface|Web-Interface]].
- The header is rebuilt. It shows whether the Booster is online, a link to Comlink View, and a battery icon for the droid's controller.
- A tab that is switched off tells you so and links straight to its switch in Config.
- When a page is older than the Booster it is talking to, a bar asks you to reload. See [[Updating]].

## Dashboard

- A **This booster** card and a **Features** card sum up the Booster and what is switched on. USB rows show a baud rate only when one is remembered, and the chart tooltips read **Last 15 min**. See [[Dashboard|Dashboard-Tab]].

## Droid

- The Droid tab gains a **WDP: the droid's boards** card with one card per WCB: its Booster, its firmware, whether it is live and what each serial port has, followed by the other devices on the mesh. See [[Droid|Droid-Tab]].
- Boosters show their own names, and a **Name in use** badge appears when another device answers to a Booster's name. See [[Installation]].
- Actions that change other Boosters ask for confirmation first, and **Stop tracking** hides update progress without stopping an update that already started.
- The Droid tab checks for updates itself and updates every Booster in the droid. Its Version marks compare each Booster with the newest release, so an older Booster no longer shows as up to date. See [[Droid|Droid-Tab]].

## Firmware

- Flashing is safer: Auto-detect talks only to the board you selected, and the HCR's USB port is refused with a message. See [[Firmware|Firmware-Tab]].

## Config

- Config is split into four sections: Network, Remote Access, Features and System. See [[Config|Config-Tab]].
- Tailscale: **Connect** after a **Disconnect** brings the Booster back without a new approval, and the card says plainly when Tailscale needs you to sign in again or did not reconnect. See [[Remote Access|Remote-Access]].
- **Features → Optional Features** has switches for WCB Management, Comlink Remote Control, Maestro Servo Controller, Victron Smart Shunt, CHiRP Audio Trigger, HCR Vocalizer, SHADOW Button Map and HoloFan.
- The **Device Name** card sets the name the Booster answers to, and the Booster now puts its name back by itself if the network software renames it. See [[Installation]].
- The **Droid WiFi role** card lets one lead Booster save its hotspot on the other Boosters in the droid, and keeps them in sync. When its WiFi network disappears (for example the lead's hotspot is switched off), a Booster rejoins another saved network or starts its own hotspot instead of staying offline. See [[Multi-Booster Droids|Multi-Booster-Droids]] and [[Network Modes|Network-Modes]].
- Remembered networks are an ordered list, the hotspot works with iPhones, and a banner tells you if the WiFi driver crashes. **Stay in AP mode permanently** and **Retry WiFi** replace the old banner buttons.
- A **Storage** card shows space use, the revert copies the media editor keeps, and files waiting for a card, with each folder's size matching its bar.
- **System Update** has one **Check automatically** menu, and automatic update checks now follow it: **Never** turns them off, the interval is honoured, and a version you dismissed stays dismissed. See [[Updating]].

## WCB

- The Stored Commands table loads from the board you pick and names it, so one board's commands are never written to another. The command library is updated to 4.6. See [[WCB Boards|WCB-Tab]].
- A **setup check** warns when a feature needs a setting a board does not have, and offers to fix it.
- The WCB Wizard and the board firmware move to Greg Hulette's WCB 7.0.1, including updating a board over the air. See [[WCB Wizard|WCB-Wizard]].
- Commands and automation have their own page. See [[Automating with WCB Commands|Automating-with-WCB-Commands]].

## Maestro

- The editor is redesigned, and swapping one Maestro for another no longer needs a reboot: the Booster picks up the new board. See [[Maestro Servos|Maestro-Tab]].
- A WCB can start a library sequence with a stream trigger.
- **Flourish** moves the dome and pie panels along with an HCR sound, with styles you can choose, and you can lock out individual channels.
- The Maestro library can be backed up and restored.

## Cantina Studio

- The studio fits on one screen, with a session browser, playhead tools and a loading screen until the studio is ready. See [[Cantina Studio|Cantina-Studio]] and [[Sessions & Library|Cantina-Studio-Sessions-and-Library]].
- **Load from HCR / CHiRP** brings a droid's sounds into the studio.
- The section editor's Pattern, Mood, Speed and Range show what the section's groups play, or **Mixed** when they differ, and a change applies to every group that isn't locked, and locked groups keep theirs. See [[Generating Animations|Cantina-Studio-Generating-Animations]].
- In older saved sessions, a section whose groups all agree on a pattern or mood plays that pattern and mood after the next Generate. See [[Generating Animations|Cantina-Studio-Generating-Animations]].
- **Ctrl/Cmd+Shift+Z** (Redo) and **Ctrl/Cmd+Shift+S** (Save as) work. See [[Timeline & Editing|Cantina-Studio-Timeline-and-Editing]] and [[Sessions & Library|Cantina-Studio-Sessions-and-Library]].

## Display

- A WCB serial command can show a video or photo, and a **Now showing** bar says what is playing.
- A video started by a WCB command lines up with the song and servos that the same command starts. See [[Display|Display-Tab]].

## Victron

- Charts can show a longer history, and readouts add temperature and alarms.
- The Booster can answer a WCB serial request with the battery numbers. See [[Victron Battery Monitor|Victron-Tab]].

## Comlink

- The tab is now **Comlink Stats**, and **Comlink View** is a phone-friendly remote with your command buttons. See [[Comlink|Comlink-Tab]].
- Commands sync with the Comlink iOS app, and Comlink works reliably on the Booster's own hotspot.

## New tabs

- **HCR**: manage the HCR vocalizer's card, sounds and settings. See [[HCR Vocalizer|HCR-Tab]].
- **CHiRP**: find your CHiRP board and manage its sounds and settings. See [[CHiRP|CHiRP-Tab]].
- **SHADOW**: edit the droid controller's button map. It needs DroidNet-SHADOW-C2B5 on SHADOW. See [[SHADOW Controller|SHADOW-Tab]].
- **HoloFan**: a clip library, previews, sync to the fan, and a Create studio. It needs DroidNet-HoloFan on the fan. See [[HoloFan|HoloFan-Tab]] and [[HoloFan Create|HoloFan-Create]].

## Media Editor

- Crop, trim, fade, change the volume of, convert and split Display videos, Cantina songs and CHiRP sounds in one editor, and save to several places. It also crops sounds from an HCR backup. **Add to HCR Sounds** and **Send to CHiRP** add a sound to the HCR tab's Sounds list or the CHiRP tab's **Waiting for the card** list. See [[Media Editor|Media-Editor]].

## Serial and logs

- A **Timestamps** checkbox shows when each line arrived, timed on the Booster. See [[Serial|Serial-Tab]].
- The header no longer shows Logs and Console links, which only work on debug builds.

## Related pages

- [[Updating]]: update an existing Booster to 3.0
- [[Installation]]: flash a fresh SD card
- [[Home]]
