# What's New in 3.0

DroidNet 3.0 turns the Signal Booster into the hub for the whole droid. It adds tabs for the HCR vocalizer, CHiRP, the SHADOW controller and the HoloFan, a Droid tab that shows every board in the droid, a media editor for your videos and sounds, and a rebuilt interface that works on a phone.

If your Booster already runs DroidNet 2.x, you update in place from the web interface: see [[Updating]]. For a fresh SD card, see [[Installation]].

## All tabs

- The interface works on phones and applies dark mode before the page first paints. Dialogs and messages appear inside the page instead of as browser pop-ups.
- The address keeps the current tab, and the tab bar stays in view as you scroll. See [[Web Interface|Web-Interface]].
- The header is rebuilt. It shows whether the Booster is online, a link to Comlink View, and a battery icon for the droid's controller.
- A tab that is switched off tells you so and links straight to its switch in Config.
- When a page is older than the Booster it is talking to, a bar asks you to reload. See [[Updating]].

## Dashboard

- A **This booster** card and a **Features** card sum up the Booster and what is switched on. See [[Dashboard|Dashboard-Tab]].

## Droid

- The Droid tab gains a **WDP** card with one card per WCB: its Booster, its firmware, whether it is live and what each serial port has, followed by the other devices on the mesh. See [[Droid|Droid-Tab]].
- Boosters show their own names, and a **Name in use** badge appears when another device answers to a Booster's name. See [[Installation]].
- Actions that change other Boosters ask for confirmation first, and **Stop tracking** hides update progress without stopping an update that already started.
- The Droid tab checks for updates itself and updates every Booster in the droid. See [[Multi-Booster Droids|Multi-Booster-Droids]].

## Config

- Config is split into four sections: Network, Remote Access, Features and System. See [[Config|Config-Tab]].
- **Features → Optional Features** has a switch for each piece of hardware: WCB Management, Comlink Remote Control, Maestro Servo Controller, Victron Smart Shunt, CHiRP Audio Trigger, HCR Vocalizer, SHADOW Button Map and HoloFan.
- The **Device Name** card sets the name the Booster answers to, and the Booster now puts its name back by itself if the network software renames it. See [[Installation]].
- The **Droid WiFi role** card lets one lead Booster save its hotspot on the other Boosters in the droid, and keeps them in sync. A Booster rejoins WiFi when a hotspot disappears and comes back. See [[Network Modes|Network-Modes]].
- Remembered networks are an ordered list, the hotspot works with iPhones, and a banner tells you if the WiFi driver gets stuck. **Stay in AP mode permanently** and **Retry WiFi** replace the old banner buttons.
- A **Storage** card shows space use, the revert copies the media editor keeps, and files waiting for a card.
- **System Update** has one **Check automatically** menu. See [[Updating]].

## WCB

- Each WCB keeps its own stored commands, and the command library is updated to 4.5. See [[WCB Boards|WCB-Tab]].
- A **setup check** warns when a feature needs a setting a board does not have, and offers to fix it.
- The WCB Wizard and the board firmware move to Greg Hulette's WCB 7.0.1, including updating a board over the air. See [[WCB Wizard|WCB-Wizard]].
- Commands and automation have their own page. See [[Automating with WCB Commands|Automating-with-WCB-Commands]].

## Maestro

- The editor is redesigned, and Maestro swaps are healed and hardened. See [[Maestro Servos|Maestro-Tab]].
- A WCB can start a library sequence with a stream trigger.
- **Flourish** moves the dome and pie panels along with an HCR sound, with styles you can choose, and you can lock out individual channels.
- The Maestro library can be backed up and restored.

## Cantina Studio

- The studio fits on one screen, with a session browser, playhead tools and a loading cover. See [[Cantina Studio|Cantina-Studio]] and [[Sessions & Library|Cantina-Studio-Sessions-and-Library]].
- **Load from HCR / CHiRP** brings a droid's sounds into the studio, and **Send to HCR** puts a finished sound on the HCR.

## Display

- A WCB serial command can show a video or photo, and a **Now showing** bar says what is playing.
- Video keeps time with the song. See [[Display|Display-Tab]].

## Victron

- Charts can show a longer history, and readouts add temperature and alarms.
- The Booster can answer a WCB serial request with the battery numbers. See [[Victron Battery Monitor|Victron-Tab]].

## Comlink

- The tab is now **Comlink Stats**, and **Comlink View** is a phone-friendly remote with your command buttons. See [[Comlink|Comlink-Tab]].
- Commands sync with the Comlink iOS app, and Comlink works reliably on the Booster's own hotspot.

## New tabs

- **HCR**: manage the HCR vocalizer's card, sounds and settings. See [[HCR Vocalizer|HCR-Tab]].
- **CHiRP**: find your CHiRP board and manage its sounds and settings. See [[CHiRP|CHiRP-Tab]].
- **SHADOW**: edit the droid controller's button map. See [[SHADOW Controller|SHADOW-Tab]].
- **HoloFan**: a clip library, previews, sync to the fan, and a Create studio. See [[HoloFan|HoloFan-Tab]] and [[HoloFan Create|HoloFan-Create]].

## Media Editor

- Crop, trim, fade, change the volume of, convert and split Display videos, Cantina songs and CHiRP sounds in one editor, and save to several places. See [[Media Editor|Media-Editor]].

## Serial and logs

- The Serial monitor timestamps each line on the Booster. See [[Serial|Serial-Tab]].
- Logs show warnings first and export more detail, and the whole journal is kept. Logs and Console links appear in the header only in debug mode. See [[Troubleshooting]].

## Related pages

- [[Updating]]: update an existing Booster to 3.0
- [[Installation]]: flash a fresh SD card
- [[Home]]
