# Adding DroidNet to Your Droid

Your droid already runs. This page is for adding a Signal Booster to it: where the Booster plugs in, which WCB to connect it to, what turning on each DroidNet feature asks of your WCBs, and what moving a board to WCB firmware 7.0.1 does. Building a droid from scratch? Start with [[What-You-Need]].

## What changes and what stays the same

**What stays the same**

- Your wiring. The Booster adds one USB cable to a WCB.
- The devices on your WCBs' serial ports, and the commands your WCBs already run. The Booster itself asks nothing of those devices. Two features need DroidNet firmware on their device: the SHADOW button map (DroidNet-SHADOW-C2B5 on SHADOW) and HoloFan (DroidNet-HoloFan on the fan). See [[What-You-Need]].
- Your stored commands, as long as the board is not sent back to older firmware (see [Moving a board to WCB 7.0.1](#moving-a-board-to-wcb-701)).

**What changes**

- The Booster joins the droid as one more device on the WCB's USB port, which the WCB treats as its S0.
- A few DroidNet features need a setting on the WCB the Booster is plugged into. You choose which features to turn on, and the Booster tells you what each one needs.
- Boards on older firmware need an update for some features. The [[WCB-Wizard]] does that.

## Where the Booster plugs in

Plug a USB cable from the Raspberry Pi into the USB port of a WCB. The WCB treats that port as its S0, so the Booster talks to the WCB over that port.

Nothing else on the WCB moves. Your other devices stay on their serial ports, S1 to S5.

## Choosing which WCB

A Booster can listen to up to 4 WCBs on a Pi Zero 2 W and up to 8 on a Pi 3 or Pi 4, one USB cable each. Most droids need only one. Pick the WCB by what the Booster should do for you:

- **The WCB Comlink sends to.** Comlink's output goes to one USB device, usually the WCB plugged into the Booster, or to a GPIO pin, and a Comlink command reaches only that one output. Pick the WCB you want your phone to command.
- **The WCB a device must talk to directly.** The SHADOW button map and the Victron stats responder both read and answer on a WCB serial port of the WCB plugged into the Booster. A board that asks for Victron stats belongs on that WCB: the reply only reaches that WCB's own ports.
- **Each WCB you want to watch or back up.** The [[WCB tab|WCB-Tab]] only shows WCBs that are plugged into this Booster.

You can plug in more than one WCB, and with several Boosters in one droid each can host its own WCB. Several Boosters in one droid are covered in [[Multi-Booster Droids|Multi-Booster-Droids]].

Keep each WCB in the same Pi USB port. The always-on setting is tied to the port, so if you move a cable, turn always-on on again for the new port and reboot the Booster.

## Telling the Booster which USB device is a WCB

1. Open **Config** and go to **Features**. Switch on **WCB Management**: the **WCB Boards** card only shows while it is on. Under **WCB Boards**, tick each USB device that is a WCB. It then shows in the WCB tab and in the [[Maestro tab|Maestro-Tab]]'s serial-command targets. See [[Config-Tab]].
2. Switch on **Always-on** for each WCB and pick its baud rate. Changes save as you make them.
3. Reboot the Booster. Listeners start at boot, and the card offers **Reboot now**.

An always-on listener keeps the Booster's serial link to the WCB open in the background. Stream triggers, display triggers, flourishes, lockout tokens, the Victron responder, the SHADOW button map and the HoloFan link need it. Once it runs, don't open that port yourself in the [[Serial tab|Serial-Tab]]: the listener and a direct connection would compete for the same data. Use the [[WCB-Tab]] instead.

The [[WCB Wizard|WCB-Wizard]] pauses a listener while it is connected to a board, so disconnect it when you are done.

## What each feature asks of your WCBs

Features that don't read lines from a WCB ([[Cantina Studio|Cantina-Studio]], Display, the [[Victron tab|Victron-Tab]], HCR and CHiRP file work, and the Comlink app and Comlink View) need no setting on your WCBs. The features below read WCB lines, so they do.

| Feature | What it needs | Minimum WCB firmware |
| --- | --- | --- |
| Stored commands and HCR commands | A WCB running at least this firmware | 6.2.0 |
| Maestro commands (`;M`) | A WCB running at least this firmware | 6.1 for a subroutine trigger (`;M<id><subroutine>`); 6.2.0 for the comma form, servo commands and get-queries |
| Sequence triggers (`@A`), Display triggers (`@D`) and flourishes (`@F`) | An always-on listener, and the broadcast echo on the WCB plugged into the Booster | 6.2.1 |
| Victron stats for your own board (`?VSTATS`) | An always-on listener, and the board's serial port mapped raw to USB. The broadcast echo works instead only once you rename the request token to one that doesn't start with `?` or `;`, such as `@VSTATS` | 6.2.1 for the echo |
| SHADOW button map | SHADOW running DroidNet-SHADOW-C2B5, wired to the WCB plugged into the Booster, with an always-on listener | 6.2.1 |

WCB 7.0.1, the version the [[WCB-Wizard]] installs, covers every row.

### The broadcast echo

The WCB only passes lines to the Booster when something tells it to. The broadcast echo does that: it sends every broadcast the WCB handles to its USB port, including broadcasts that arrived over the mesh. Without it, a trigger sent from a controller button, another WCB's stored command, the [[Serial tab|Serial-Tab]] or Comlink never reaches the Booster. Turn it on with this command, sent to the WCB the Booster is plugged into:

```text
?BCAST,OUT,S0,ON
```

The WCB saves the setting. `?BCAST,OUT,S0,OFF` turns it back off. (`?BCAST,RESET` does too, but it also puts every port's broadcast settings back to the defaults, so a port you had kept out of broadcasts takes part in them again.) You can also turn it on without typing the command: in the [[Maestro tab|Maestro-Tab]], the Flourish triggers group has a **Turn on broadcast echo** button.

The echo has a price: every broadcast on the mesh now reaches the Booster. If you cannot use it, a trigger sent as `;S0@A<name>` makes the WCB print the token to the Booster. Details on these tokens are on [[Automating with WCB Commands|Automating-with-WCB-Commands]].

### The WCB setup check

DroidNet checks your WCBs for you. When a feature you turned on needs a setting that a board lacks, a banner at the top of every tab says what is wrong and offers a fix, such as turning the echo on. It checks the wiring before it calls anything wrong, because the same setting is right on one droid and wrong on another. See [[WCB-Tab]].

## Moving a board to WCB 7.0.1

WCB 7.0.1 is Greg Hulette's current release, and DroidNet flashes his firmware unmodified. The [[WCB-Wizard]] installs it from the Booster, with no internet needed.

On a board's first boot with 7.0.1, the board moves its stored commands out of its NVS storage into a larger store of its own, and deletes them from NVS. Firmware older than 7.0.1 reads only NVS, so a board sent back to 6.2.1 shows no stored commands.

If the Booster put 7.0.1 on a board and you then flash older firmware onto it, the Wizard asks first: it warns that the board's stored sequences (its stored commands) will disappear, tells you when the Booster last backed the board up, and gives you the chance to cancel. It cannot tell for a board that got 7.0.1 some other way, so it does not ask about that one.

Before you move a board:

1. Open the [[WCB-Tab]] and press **Backup Now** in **Configuration Backups**.
2. Flash the board from the Wizard.
3. If you ever go back, restore the backup from Configuration Backups afterwards. Anything you changed after the backup is not in it.

## Adding DroidNet step by step

1. Install DroidNet on the Pi and join its network: [[Installation]] and [[Getting-Started]].
2. Plug the Pi into a WCB by USB.
3. Mark the WCB and turn on its always-on listener in **Config**, then reboot.
4. In the [[WCB-Tab]], press **Backup Now** to save the board as it is.
5. If the board runs firmware older than 7.0.1, update it in the [[WCB-Wizard]].
6. Turn on the features you want, one at a time. When a feature needs the echo or another setting, the setup check says so.

## Related pages

- [[What-You-Need]]: the hardware each feature adds
- [[WCB-Tab]]: commands, stored commands and backups
- [[WCB-Wizard]]: firmware and board settings
- [[Config-Tab]]: Features and WCB Boards
- [[Maestro-Tab]], [[Display-Tab]], [[Victron-Tab]], [[Comlink-Tab]]
- [[Automating with WCB Commands|Automating-with-WCB-Commands]], for `@A`, `@D`, `@F`, `@LOCK`, `@UNLOCK`, `?VSTATS` and `;M`
- [[Multi-Booster Droids|Multi-Booster-Droids]], for several Boosters in one droid
