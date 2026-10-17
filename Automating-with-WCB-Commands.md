# Automating with WCB Commands

Several things the Booster does can be started by a short line of text that travels over the WCB serial bus. A WCB stored command, a SHADOW button or a Comlink button can send it. The Booster reads the line and acts: it plays a Maestro sequence, shows a video, moves the panels to match a sound, locks a door, or answers with battery stats. This page is the one place for every one of those commands and for the setup they share.

```mermaid
flowchart LR
    A["Stored command, SHADOW or Comlink button"] --> B["WCB plugged into the Booster"]
    B -->|broadcast echo to USB| C["Booster: always-on listener"]
    C --> D["Matches the whole line"]
    D --> E["Maestro, Display, panels, lockouts, Victron stats"]
```

## Before any of these work

Every command below is read from the WCB plugged into the Booster, so every command needs the same setup. [[Adding-DroidNet-to-Your-Droid]] walks through it. In short:

1. **An always-on listener on that WCB.** Open [[Config-Tab]], go to **Features**, switch on **WCB Management**, and under **WCB Boards** tick the board as a WCB, switch on **Always-on** and pick its baud rate. Reboot the Booster so the listener starts. The row then reads **Running**. Without a listener the Booster never sees the line and nothing happens. Once it runs, don't open that port yourself in the [[Serial tab|Serial-Tab]]: the two would compete for the same data.
2. **The broadcast echo**, so a line sent from anywhere reaches the Booster. Send this once to the WCB the Booster is plugged into (the [[WCB-Tab]] can send it):

   ```text
   ?BCAST,OUT,S0,ON
   ```

   The WCB saves it. It makes the WCB print every broadcast it handles to its USB port, including broadcasts that arrived over the mesh. A trigger then fires from a stored command on any WCB, a controller button, the Serial tab or Comlink. `?BCAST,OUT,S0,OFF` turns the echo off again. (`?BCAST,RESET` does too, but it also puts every port's broadcast settings back to the defaults.) The [[Maestro tab|Maestro-Tab]]'s Flourish triggers group also has a **Turn on broadcast echo** button, and the WCB setup check (the banner at the top of every tab) offers it when a trigger is in use and the echo is off.

3. **The right WCB firmware.** The echo needs WCB firmware 6.2.1 or later. WCB 7.0.1, the version the [[WCB-Wizard]] installs, covers everything on this page.

The echo has a cost: every broadcast on the mesh now reaches the Booster, and every broadcast the Booster writes appears twice in the WCB tab's Live Output. If you can't use it, `@A` and `@D` lines still work wrapped as `;S0@AWave` (from another WCB, `;W<n>;S0@AWave`, where `<n>` is the number of the WCB plugged into the Booster).

Rules for every command that starts with `@`:

- **The command is the whole line.** Nothing before or after it except spaces and the line ending. Case does not matter. A command inside a longer line never fires, so a stored command that merely contains one, read back from the WCB, does not trigger it.
- **End the line with CR or LF.** Most serial tools add this on their own.
- **One command per line.** To start a sequence and a video together, send them as two elements of one stored command, separated by the WCB's command delimiter, `^`, for example `@AWave^@DIntro,30`.
- **Don't start with `?` or `;`, and don't contain `^`.** The WCB handles those itself instead of broadcasting them. A line starting with `{` is treated as telemetry and diverted.
- **The same command repeated within 0.3 seconds, with nothing else in between, fires once.**
- **The Booster's own writes count when the echo is on.** Typing `@Astop` into the Serial tab or a Comlink button works because the WCB echoes it back.

## @A: play a Maestro sequence

**What it does.** Streams a library sequence from the Booster to its Maestro, once, with no loop. The newest command to a Maestro wins: a trigger replaces whatever was driving that Maestro, and any later slider, Play or other command replaces the trigger in turn. Triggered sequences leave locked channels still.

**Syntax.** `@A` plus the sequence's trigger name. The name is letters and digits only, and the same name works in any case. To halt every Maestro at once, send `@Astop`: servos hold their positions and nothing is homed.

**Example.** A sequence with the trigger `ImperialMarch` plays when the WCB sends:

```text
@AImperialMarch
```

**Configure it.** In the [[Maestro-Tab]], each row of the Sequence Library has a **Trigger** field (**use name** fills it from the sequence's name). The **Stream triggers** group of the WCB Control card holds the on/off switch, the prefix (default `@A`) and the stop word (default `stop`). The stop word can't also be a sequence's trigger name.

## @D: show a video or photo on the Display

**What it does.** Shows a Display video or photo, optionally for a set number of seconds, or stops, pauses and resumes what is on screen. A new trigger replaces whatever is showing. A video started this way skips ahead by how long ago the command arrived, so it keeps time with a song started by the same command.

**Syntax.**

| Line                   | Result                                                                        |
| ---------------------- | ----------------------------------------------------------------------------- |
| `@DIntro`              | Show the file whose trigger is `Intro`, with its own time limit if it has one |
| `@DIntro,30`           | Show it, then stop after 30 seconds                                           |
| `@DIntro,2.5`          | Seconds can have decimals                                                     |
| `@DIntro,0`            | Show it with no time limit                                                    |
| `@Dstop`               | Stop and blank the display                                                    |
| `@Dpause`              | Pause the video and any running time limit                                    |
| `@Dplay` or `@Dresume` | Carry on, with the time that was left                                         |

A malformed time such as `@DIntro,30x` or `@DIntro 30` is not a command, and nothing happens. The control words take no time, so `@Dstop,5` does nothing. A time limit can be at most 86400 seconds.

**Example.** A stored command that starts a song and its video together:

```text
@A0015Golden^@D0015Golden^;H,PLAY,B,15
```

**Configure it.** In the [[Display-Tab]], every video and image has a **Trigger** field and a **Time limit** field. The **Serial Triggers** card at the top holds the on/off switch and the prefix (default `@D`). A trigger name can't be `stop`, `pause`, `resume` or `play`.

## @F: flourish the panels to a sound

**What it does.** A flourish is a short gesture of the dome and pie panels, timed to an HCR sound: happy waves, sad sighs, angry snaps, a scared tremble, an overload crackle. The token goes out ahead of the HCR sound, every Booster in the droid hears it, and each moves the panels it drives. The Booster whose WCB drives the HCR works out how long the sound is and shares it, so every Booster fits the gesture to the sound. This needs an HCR on a WCB serial port, and the echo on every Booster that should flourish.

**Syntax.**

| Line                         | Result                                                                  |
| ---------------------------- | ----------------------------------------------------------------------- |
| `@F<code>`                   | Flourish now, fitted to the HCR's sound length when it is shared        |
| `@F<code>,<seconds>`         | Flourish as if the sound lasts that long (clamped to 0.4 to 10 seconds) |
| `@F<code>:<style>`           | Play only that style in the middle, for example `@FH0:bounce`           |
| `@F<code>:<style>,<seconds>` | Both, for example `@FC1:scream,4`                                       |
| `@Fstop`                     | End the running flourish and close its panels                           |

The codes follow the HCR's stimulus: `H` happy, `S` sad, `M` angry and `C` scared, each followed by `0` for mild or `1` for strong (`H0` to `C1`), and `E` for overload. A style name is in lower case, with `_` for spaces and hyphens (`ping_pong`). A line that names a style the code cannot play does nothing.

**Example.** In a stored command, put the token first, as its own element, so every Booster hears it before the WCB writes the stimulus to the HCR:

```text
@FM0^;H,STIM,M,MOD
```

**Configure it.** In the [[Maestro-Tab]], tick **Flourish** on each panel channel in Servo Control and set **% max open**. The **Flourish triggers** group holds the switch, the prefix (default `@F`) and the stop word, and the **Flourish styles** card tunes each emotion. The prefix can't overlap the `@A` or `@D` prefix. HCR setup is covered on the [[HCR page|HCR-Tab]].

## @LOCK and @UNLOCK: keep a channel still

**What it does.** A lockout keeps a Maestro channel still against everything the Booster sends: flourishes, library sequences, `@A` triggers, [[Cantina Studio|Cantina-Studio]] shows, the Maestro tab, and servo commands that pass through the Booster. Use it for a door with a gadget deployed through it. Lockouts are saved per Maestro and survive a reboot.

**Syntax.** The id is the serial device number stored on the Maestro itself (0 to 127). It is a separate setting from the `?MAESTRO` slot a `;M<id>` command uses, and the two can differ. The [[Maestro-Tab]] shows it under Servo Control as "Device number for @LOCK / @UNLOCK tokens", once the Booster knows that Maestro's lockouts. Channels are 0-based, CH0 to CH23. The token is broadcast, and only the Booster that has that Maestro acts on it.

| Line                         | Result                                |
| ---------------------------- | ------------------------------------- |
| `@LOCK<id>,<ch>[,<ch>...]`   | Lock those channels on Maestro `<id>` |
| `@UNLOCK<id>,<ch>[,<ch>...]` | Unlock them                           |
| `@UNLOCKALL`                 | Unlock every channel on every Maestro |

**Example.** Lock channels 0 and 2 on Maestro 3, later unlock them:

```text
@LOCK3,0,2
@UNLOCK3,0,2
```

**Good to know.** A synced sequence that a WCB starts with a `;M` subroutine trigger ignores lockouts, whatever sends it. To keep a lockout, give the sequence a trigger and start it with `@A` instead. Scripts from the Script Editor or Maestro Control Center, and servo commands sent straight to a Maestro in UART mode, also ignore lockouts.

**Configure it.** In the [[Maestro-Tab]], click the lock button in a channel's Actions to lock or unlock it by hand. A library sequence's **Guard** box keeps flourishes off its Maestro while it plays.

## ?VSTATS: ask the Booster for battery stats

**What it does.** Lets your own board on the WCB bus ask "what is the battery doing?" and get one line of JSON back on the same serial port. No IP address or HTTP needed. It needs a Victron SmartShunt set up on the [[Victron-Tab]].

**Syntax.** Send the request token, `?VSTATS` by default, as a line of its own. The reply is one line:

```json
{
  "ok": true,
  "t": "vstats",
  "v": 13.24,
  "i": -4.1,
  "p": -54.3,
  "soc": 87.5,
  "ttg": 420,
  "ah": -11.2,
  "aux": 12.8,
  "temp": 24.5,
  "alarms": [],
  "age": 3,
  "stale": false
}
```

| Key                 | Meaning                                                                    |
| ------------------- | -------------------------------------------------------------------------- |
| `v`, `i`, `p`       | Battery voltage, current and power                                         |
| `soc`               | State of charge, percent                                                   |
| `ttg`               | Time to go in minutes, `null` when unknown                                 |
| `ah`, `aux`, `temp` | Consumed amp-hours, auxiliary voltage and temperature, `null` when unknown |
| `alarms`            | Active alarm names, empty when none                                        |
| `age`, `stale`      | Seconds since the reading, and whether it is older than about 120 seconds  |

With no Victron data the reply is `{"ok":false,"t":"vstats","err":"nodata"}`. Requests on the same port within 0.5 seconds of each other are dropped without a reply, so keep your board's retry timeout above 500 ms.

**Wiring.** Because the default token starts with `?`, the WCB would answer it itself, so the request needs a raw mapping from your board's S-port to USB, and the reply goes back out as a broadcast, which the mapping switches off on that port. On the WCB plugged into the Booster, run both, where `<x>` is the S-port (S1 to S5) your board is wired to:

```text
?SMS<x>R,S0
?BCAST,OUT,S<x>,ON
```

The reply reaches the WCB's own S-ports as a line ending in CR, not LF, so a board should read until `\r`. A board on a different WCB can't hear the reply, so wire it to the WCB plugged into the Booster. As an alternative, change the request token to something that doesn't start with `?` or `;`, such as `@VSTATS`, and use the broadcast echo instead of the raw mapping. To test with no board, send `;S0?VSTATS` from the [[Serial tab|Serial-Tab]]: the WCB prints `?VSTATS` back at the Booster as a received line.

**Configure it.** In the [[Victron-Tab]], the **Serial Telemetry Responder** card has the **Answer requests on the WCB serial bus** box and the **Request token** field. Click **Save**.

## ;M: trigger a Maestro through the Booster

**What it does.** Lets a WCB run a subroutine on a Pololu Maestro, or move its servos, even though the Booster is using that Maestro. The Maestro is set to USB Dual Port mode. The WCB writes its commands to the Maestro's RX pin, the Maestro hands them to the Booster over USB, and the Booster re-sends each one to the Maestro. The newest command wins: a `;M` command stops a Booster-played sequence or a running script on that Maestro.

**Syntax.** `;M<id><subroutine>` runs a subroutine, with the id and the subroutine number written together. `;M<id>,<subroutine>` is the same command with a comma between them. Subroutine numbers are 0-based: the number badge on each synced sequence in the Maestro tab's library shows it, and only sequences ticked to sync get one. `<id>` is the Maestro's `?MAESTRO` slot on the WCB, 1 to 8, set up on the [[WCB-Tab]]. `;M0…` goes to every Maestro, and `;M9…` to every Maestro on that WCB. Servo commands take the form:

| Line                                                                   | Result                                        |
| ---------------------------------------------------------------------- | --------------------------------------------- |
| `;M<id>,setTarget,<ch>,<0-16383>`                                      | Move a channel                                |
| `;M<id>,setSpeed,<ch>,<0-16383>`                                       | Set a channel's speed                         |
| `;M<id>,setAccel,<ch>,<0-255>`                                         | Set a channel's acceleration                  |
| `;M<id>,goHome`                                                        | Send every channel home                       |
| `;M<id>,stopScript`                                                    | Stop the running script                       |
| `;M<id>,getPosition,<ch>`, `;M<id>,getMovingState`, `;M<id>,getErrors` | Ask the Maestro, and the WCB keeps the answer |

A subroutine trigger in the `;M<id><subroutine>` form works on WCB firmware 6.1 and later. The comma form, the servo commands and the get-queries need 6.2.0 or later: firmware 6.1 reads any comma form as subroutine 0.

**Example.** Run subroutine 1 on Maestro 1. The digits run together, so `;M11` is Maestro 1, subroutine 1, not Maestro 11. The comma form is the same command:

```text
;M11
;M1,1
```

**Wiring and baud rate.** The WCB wiring, the `?MAESTRO` routing and the baud rate that must match on both ends are set up from the [[WCB-Tab]] (Wiring a Maestro for `;M`), and the Maestro's serial mode and link baud in the [[Maestro-Tab]]. A baud mismatch garbles every command and nothing happens.

**Good to know.** A `;M` subroutine trigger starts the Maestro's own copy of a synced sequence, which ignores channel lockouts: to keep a lockout, start the sequence with `@A` instead. `;M` servo commands and `goHome` pass through the Booster, which leaves locked channels still.

## Related pages

- [[Adding-DroidNet-to-Your-Droid]]: the WCB and listener setup in full
- [[What-You-Need]]: what each feature needs
- [[WCB-Tab]]
- [[Maestro-Tab]]
- [[Display-Tab]]
- [[Victron-Tab]]
- [[Comlink-Tab]]
- [[Config-Tab]]
