# SHADOW Tab

The SHADOW tab changes what each controller button combo does on your droid, live, from the Signal Booster. SHADOW is the droid's main controller: it drives the feet and dome from PS3 Move Navigation controllers, and every other combo sends a stored command to a WCB. The tab shows every combo on a picture of the controller and lets you assign, clear or reset them while the droid runs. The controllers stay connected, and nothing is reflashed.

## What it does

- **Remaps combos.** Each combo, a button alone or with L1, L2, PS, ○ or ✕ held, runs one WCB stored command. Click a combo and pick another command from the WCB's list. The change reaches SHADOW at once and survives reboots and firmware updates.
- **Single tap, double tap and long press.** Every combo (except the stick click, L3) can run a different command for each: press it, press it twice within 0.35 seconds, or hold it for 0.6 seconds.
- **Raw commands.** A press can send a short line of text instead of a stored command.
- **Shows what you pressed.** **Find by pressing** jumps to the combo you press on either controller.
- **Prints and backs up the map.** Print a cheat sheet, export the map to a file and import it again.
- **Shows controller batteries.** Each PS3 controller's level appears in the tab, in the Booster's header on every tab, and in Comlink View (see [[Comlink-Tab]]).

The Booster talks to SHADOW **only through a WCB serial port**. The SHADOW tab and the Booster's other features never open SHADOW's own USB port, because opening that port resets SHADOW and drops the controllers. The USB port is for one-off setup only (see **Set it up**).

SHADOW is **off until you switch it on** in **Config → Features → Optional Features**: switch on **SHADOW Button Map**. The **SHADOW** tab then appears. See [[Config-Tab]].

<!-- screenshot:shadow-map - SHADOW tab with the link line reading Live, the Foot controller's layer tabs and combo cards -->

![SHADOW tab: the link line reading Live, the Foot controller's layer tabs with Hold L1 picked, the combo cards around the controller and the combo panel](images/shadow-map.png)

## What you need

- A Signal Booster and a WCB plugged into it by USB, running firmware **6.2.1 or later**. The Booster's WCB must be set up as an always-on WCB listener (**Config → Features → WCB Boards**; see [[WCB-Tab]] and [[What-You-Need]]).
- A SHADOW built on an Arduino Mega ADK with PS3 Move Navigation controllers and Sabertooth/SyRen motor drivers, running **DroidNet-SHADOW-C2B5**: [travisccook/DroidNet-SHADOW-C2B5](https://github.com/travisccook/DroidNet-SHADOW-C2B5). Download the `.hex` from its Releases. Use a current build to get double taps, long presses, raw commands and controller batteries.
- SHADOW's **Serial1** wired to one of the WCB's serial ports, S1 to S5 (see the firmware's README for the wiring).

The button map exists only in DroidNet-SHADOW-C2B5. Other SHADOW versions, including the original KnightShade SHADOW and SHADOW+MD, can't be remapped from DroidNet.

![What you need for SHADOW: Booster, WCB, SHADOW, controllers and motor drivers](images/diagram-need-shadow.png)

- **Signal Booster:** see [[What-You-Need]].
- **WCB:** see [[WCB-Tab]].
- **SHADOW:** this page.
- **PS3 Move Navigation controllers and Sabertooth/SyRen drivers:** part of your SHADOW build; see the [DroidNet-SHADOW-C2B5](https://github.com/travisccook/DroidNet-SHADOW-C2B5) page.

**Already have WCBs?** Wire SHADOW to a serial port of the WCB plugged into this Booster. That WCB needs firmware 6.2.1 or later and an always-on listener; your other WCBs need no change.

## Set it up

1. **Put the firmware on SHADOW.** Turn off the motor power and lift the drive wheels, because flashing resets the Mega. Plug SHADOW's USB (the Mega's USB-B port) into the Booster, open the **Firmware** tab (see [[Firmware-Tab]]), pick the Mega as the device, choose the downloaded `.hex`, set Board Type to **Arduino Mega** and click **Flash Firmware**. Don't use Auto-detect: it is slower and restarts the Mega while it checks. SHADOW's saved button map and controller list survive. Unplug the USB cable afterwards.
2. **Wire SHADOW to the WCB.** Connect SHADOW's Serial1 to a WCB serial port (S1 to S5) and leave that port at 9600 baud.
3. **Pair and allow your controllers.** Pair each Navigation controller with the Bluetooth dongle by following [Pair each controller with the dongle](https://github.com/travisccook/DroidNet-SHADOW-C2B5#2-pair-each-controller-with-the-dongle) in the firmware's README. Then allow each controller so SHADOW accepts it, following [Allow your controllers](https://github.com/travisccook/DroidNet-SHADOW-C2B5#3-allow-your-controllers). This is a one-off that uses SHADOW's USB port again, so plug it into the Booster for this step and unplug it afterwards. Connecting resets SHADOW, which drops the controllers and stops the motors: turn off the motor power and keep the wheels off the ground, as in step 1. In short: in the Booster's **Serial** tab (see [[Serial-Tab]]) pick SHADOW's USB port, set 115200 baud and click **Connect**; press PS on the foot controller so SHADOW refuses it and shows its address; type the matching `@SM MAC F <address>` line; press PS again. Do the dome controller the same way with `D`, after the foot controller is connected. The SHADOW tab itself never opens this port.
4. **Switch on SHADOW Button Map** in **Config → Features → Optional Features**.
5. **Find SHADOW.** The first time, the tab asks where SHADOW is. Click **Find SHADOW**: the Booster asks the WCB which devices have announced themselves (SHADOW announces about every 30 seconds) and fills in the WCB and serial port. Click **Save**. If nothing is found, check that SHADOW is powered and running DroidNet-SHADOW-C2B5, then try again, or choose the WCB and port by hand in **Route…**.

Once SHADOW answers, the link line at the top reads, for example, `DroidNet → WCB 1 → S2 → SHADOW fw <build>`, with the badge **Live**. The first read of the map takes about 12 seconds; later reads are almost instant.

## Everyday use

**Read the map.** **Foot** and **Dome** switch controllers. The layer tabs (**No modifier**, **Hold L1**, **Hold L2**, **Hold PS**, **Hold ○**, **Hold ✕**) pick which button is held. Each combo card shows its stored command, its description and a **Default** or **Custom** badge:

- **Free** means nothing runs on that combo.
- **Built into SHADOW** combos (for example PS + ✕, which turns the drive stick off) can't be remapped.
- **Not on WCB 1** means the command isn't a stored command on the WCB yet, so pressing the combo does nothing.

**All combos** shows both controllers as two tables, which is also the printed cheat sheet.

**Change a combo.** Click a combo, then in **Change to** search the WCB's stored commands and click one. The card shows **Sending**, then **Applied**, and a message offers **Undo**. **Clear** makes the combo free. **Use default** returns a custom combo to SHADOW's built-in default. **Test** runs the combo's command on the WCB without pressing anything. **Unused only** hides every stored command a button already uses. **New stored command on WCB 1…** in the picker builds a command with the [[WCB tab|WCB-Tab]]'s command builder and assigns it in one step.

<!-- screenshot:shadow-combo-editor - Combo inspector with Single tap, Double tap and Long press and the stored-command search -->

![Combo panel for Hold L1 + Up with its Single tap, Double tap and Long press, and the stored commands searched for sound](images/shadow-combo-editor.png)

**Double taps and long presses.** Select a combo and the panel shows **Single tap**, **Double tap** and **Long press**; click the one to change.

- Only the double tap's command runs on two quick taps.
- A combo with a double tap waits 0.35 seconds after the first press before it runs its single tap, so that press is that much later. Combos with neither a double tap nor a long press run at once.
- A combo with a long press runs its single tap when you let go, not when you press. The long press runs once you have held the combo for 0.6 seconds.
- L3 (the stick click) has no double tap or long press.

**Raw commands.** Above **Change to**, switch **Stored command** to **Raw command**, type the text and click **Save**. A raw command is 1 to 15 characters of plain ASCII, and SHADOW sends it to the WCB exactly as typed. What the WCB does with it depends on its first character: the WCB's command character (`;`) makes a normal WCB command, its function character (`?`) a settings command on SHADOW's own WCB, and anything else is broadcast to every serial port unless a setting blocks or routes it. **Test** sends the text from the Booster's WCB connection, not from SHADOW's port, so a line the WCB broadcasts or routes may go somewhere else than when SHADOW sends it. See [[Automating-with-WCB-Commands]].

**Find a combo by pressing it.** Click **Find by pressing**, then press a combo on either controller. The droid still runs the combo's command. The **Last press** line under the drawing always shows the latest press.

<!-- screenshot:shadow-all-combos - All combos view with both controllers as tables -->

![All combos view: the Foot and Dome controllers as tables of combos](images/shadow-all-combos.png)

**More menu.**

- **Print cheat sheet** prints both controllers, with double taps, long presses and raw commands, plus the built-in combos.
- **Export map (JSON)** and **Import map…** save the map to a file or load one. Import shows the differences first and sends only the combos that change.
- **Compare with saved copy…**: the Booster keeps a copy of SHADOW's map. If SHADOW changes elsewhere, the link line shows how many combos differ, and you choose whether to keep SHADOW's map or apply the saved copy. Nothing is applied automatically.
- **Route & command format…** sets the WCB and port, and the prefix and suffix SHADOW wraps around each key (normally `;W1;C`, so a press sends `;W1;C<key>`).
- **Reset all to built-in defaults…** puts every combo back to SHADOW's defaults. The saved copy on the Booster is kept.

**Controller batteries.** A battery icon on the **Foot** and **Dome** buttons shows each PS3 controller's level: full and grey at **OK**, one amber bar at **LOW**, a red sliver at **CRIT**, and a lightning bolt while the controller is on a USB cable. The same icons sit in the Booster's header on every tab (click one to open this tab) and in Comlink View. SHADOW sends them by itself every 30 seconds and whenever a level changes. **LOW** is about a quarter charge and **CRIT** is nearly empty: charge that controller. When a controller's battery runs out, SHADOW stops the motors, as it does whenever a controller drops. The level is the controller's own five-step reading, not a fuel gauge. A controller that isn't connected shows a dashed, empty icon.

## Troubleshooting

| What the tab says | What to do |
| --- | --- |
| **Tell DroidNet where SHADOW is** | Use **Find SHADOW**, or set the route by hand. |
| **SHADOW isn't answering** | SHADOW is off, not wired to that serial port, or not running DroidNet-SHADOW-C2B5 (any other SHADOW version never answers). The tab shows the saved copy, read-only. Fix the cause and click **Try again**. Right after a droid power-up the first request can go unanswered once; the Booster retries on its own. |
| **This Booster's WCB isn't connected** | The WCB's always-on listener isn't running. Plug the WCB in, or check **Config → Features → WCB Boards**. A listener switched on there starts only after the Booster restarts. |
| **Paused while the WCB Wizard has WCB 1** | Close the WCB Wizard session. Editing resumes by itself (see [[WCB-Wizard]]). |
| **This SHADOW can't be remapped live from here** | SHADOW speaks a newer version of the button-map protocol. Update DroidNet. |
| **Not on WCB 1** on a combo | Create the stored command (the combo's inspector has a **Create `<key>` on WCB 1…** button), or pick another command. |
| **Raw command** is greyed out | SHADOW runs firmware from before raw commands. Flash a current DroidNet-SHADOW-C2B5; your map survives. |
| **N differ from saved copy** | Open **Review** and choose which map to keep. |
| No double taps, long presses or battery icons | SHADOW runs older firmware. Flash a current DroidNet-SHADOW-C2B5 from the [Firmware tab](Firmware-Tab); your custom combos survive. |

For general problems see [[Troubleshooting]].

## Related pages

- [[What-You-Need]]
- [[Config-Tab]]
- [[WCB-Tab]]
- [[Firmware-Tab]]
- [[Serial-Tab]]
- [[Automating-with-WCB-Commands]]
- [[Comlink-Tab]]
- [[Adding-DroidNet-to-Your-Droid]]
