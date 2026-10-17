# HoloFan Tab

The HoloFan tab keeps every clip for your droid's holographic fan on a Signal Booster, puts the clips you choose on the fan's card, and gives each clip the serial command that plays it.

## What it does

The fan can't give clips back, so the library on the Booster is the master copy of your clips. Use **Download .bin** to keep a copy off the droid.

The tab has three cards:

- **Fan** says whether the fan answers (**Connected**, or what is wrong, such as **Not answering** or **Pick the WCB**), what it is playing and its settings (model, volume, brightness, loop, angle). **Check fan** reads it again and **Pause** stops what plays.
- **Sync** says what the next Sync would do and has the **Sync** button.
- **Clips** holds the library, with a preview, a slot and an **On fan** switch for each clip.

HoloFan is **off until you switch it on** in **Config → Features → Optional Features**. See [[Config-Tab]].

<!-- screenshot:holofan-library - HoloFan tab with the Fan, Sync and Clips cards, a few clips with made-up names -->

![HoloFan tab with the Fan card playing a clip, the Sync card and four made-up clips, two of them on the fan](images/holofan-library.png)

To make a clip from your own scene, logo or text, use the Create studio: see [[HoloFan-Create]].

## What you need

- A Signal Booster and a WCB that reaches the fan over the ESP-NOW mesh (see [[What-You-Need]] and [[WCB-Tab]]).
- A Pixel Arc Atom PRO (F-S12) holofan running the **DroidNet-HoloFan** firmware: [travisccook/DroidNet-HoloFan](https://github.com/travisccook/DroidNet-HoloFan). Put it on the fan before you turn HoloFan on.
- Optional: the **HoloLifter**, which lifts the fan and switches its power: [travisccook/DroidNet-HoloLifter](https://github.com/travisccook/DroidNet-HoloLifter).

![What you need for HoloFan: Booster, WCB, HoloFan and an optional HoloLifter](images/diagram-need-holofan.png)

- **Signal Booster:** see [[What-You-Need]].
- **WCB:** see [[WCB-Tab]].
- **HoloFan:** this page.
- **HoloLifter:** optional; see the [DroidNet-HoloLifter](https://github.com/travisccook/DroidNet-HoloLifter) page.

**Already have WCBs?** Any WCB on the fan's ESP-NOW mesh can reach it, as long as it is plugged into this Booster with an always-on listener. You pick it in the HoloFan setup card.

## Set it up

Switch HoloFan on for one Booster only: any Booster whose WCB is on the fan's mesh. The C2-B5 example on [[Multi-Booster-Droids]] uses c2-superdome.

1. Open **Config → Features → Optional Features** and switch on **HoloFan**.
2. In the **HoloFan** setup card that appears below, pick the WCB that reaches the fan. When the Booster has only one WCB with an always-on listener, it is used without picking.
3. Leave the fan's mesh name as `HoloFan` and its node ID as `16` unless you changed them on the fan. The Booster talks to the fan by its node ID; the name is used in the play commands you copy.

<!-- screenshot:holofan-setup-card - Config HoloFan setup card with the WCB picker, mesh name and node ID -->

![Config HoloFan setup card with the WCB picker, the fan's mesh name and its node ID](images/holofan-setup-card.png)

There is no WiFi to set up: Sync puts the fan on the Booster's own network by itself (see [[Network-Modes]]).

## Importing clips

Use **Import** or drop files on the tab.

- **Videos** (`.mp4`, `.mov`, `.m4v`, `.webm`), for example the MP4s from the [Pixel Arc community archive](https://pixelarc.store/pages/community-archive/). The Booster turns each one into a clip for the fan: the card shows "Encoding…" with a percentage, then "Making preview…". A square video fills the fan; other shapes get black bars, and nothing is cut.
- **`.bin` clips** made for the Atom PRO. The archive's own `.bin` files are built for a different fan (the PRO+) and play as snow on this one, so the Booster refuses them: import the archive's MP4 instead.
- Files up to 100 MB, and clips from 2 to about 68 seconds. A clip under 2 seconds is refused: the fan may not list a clip that short, and an unlisted file on the card can break every later upload until the card is formatted.
- A file the Booster can't use is refused with the reason. Importing the same file twice is refused, naming the clip you already have.
- Each clip gets the lowest free slot from `00` to `89`. Slots `90` to `99` belong to the fan.

## Everyday use

**Find clips.** **All**, **On fan** and **Not on fan** show every clip or only those switched on or off. Search finds clips by name, notes or original file name, and the sort list puts them **By slot**, **By name** or **Newest first**.

**Preview a clip.** Hover over a clip (or tap it on a phone) to play its preview; click it to open it. Each clip shows its slot, a speaker when it has sound, its length and an **On fan** switch. A label appears when Sync has something to do with the clip or something is wrong:

| Label | Meaning |
| --- | --- |
| Will upload | Switched On fan: the next Sync uploads it, with a time estimate |
| Changed | On the card, but the Booster's copy is different: the next Sync updates it |
| Will remove | On the card but switched off: the next Sync removes it |
| Interrupted | An upload of it was cut short (the fan lost power or WiFi): the next Sync redoes it |
| Too short | Under 2 seconds: Sync leaves it out. Make it again at 2 seconds or more |

**Playing** marks the clip the fan is playing now, and **Studio** marks a clip made in the Create studio.

**Only on the fan** lists files on the fan's card that the library doesn't have, such as the fan's stock clips. **Play** plays one; switch on **Remove from fan** to have the next Sync delete it. Files in slots 90 to 99 say **Fan's own file**: they can be played, and Sync never deletes them.

### The clip view

Click a clip to open it. On the left is its preview, with **Play** and a position bar. On the right are its name, notes, slot, **On fan** switch, sound and play command, with **Copy** and **Play on fan**. **Delete from library**, **Download .bin** and **Save** are at the bottom; a clip made in the studio also has **Edit in studio**.

<!-- screenshot:holofan-clip-detail - Clip view with preview, name, slot, On fan switch, sound and play command -->

![Clip view with the preview, name, slot, On fan switch, Sound choice and play command](images/holofan-clip-detail.png)

**Sound** sets what an imported clip plays: **From the file** (its own sound, or none) or **Holoprojector**, the background sound of the Pixel Arc community archive clips, brightened so the fan's small speaker carries it. Choose it and **Save**. The picture doesn't change, and the file's own sound is kept on the Booster, so you can switch back. A clip that is already on the fan shows **Changed** until the next Sync.

A clip's slot can't change while it is on the fan, while an interrupted upload waits, during a Sync, or before the first Sync has read the fan's card.

### Sync

The **On fan** switch on each clip says what you want on the fan. **Sync** makes the fan match, in one go.

1. The **Sync** card shows what Sync would do and names the clips, for example "2 to upload, 1 to remove". Before the first Sync it says "Fan contents unknown": that first Sync only reads the fan's card.
2. **Sync** shows the list and asks you to confirm. **During a Sync the fan leaves the mesh**: play commands from the WCB or SHADOW don't reach it until it is back. **Don't move the dome lift during Sync.**
3. While it runs, the card shows each step, the upload's progress, its speed and the time left. When no bytes have reached the fan for 10 seconds it adds **Waiting for the fan**, because the fan may have lost power or WiFi. **Cancel** stops after the current piece; clips already finished stay on the fan.
4. At the end the card says "Done" with the counts, or what went wrong and what to do.

Sync puts the fan on the network this Booster is on (its own hotspot in AP mode, or the WiFi it joined) and writes that network into the fan's second WiFi profile over the mesh when it changes. The fan's first profile (your home WiFi) is never touched. The passphrase is sent to the fan over the WCB mesh.

<!-- screenshot:holofan-sync-card - Sync card mid-run with progress, speed and Cancel -->

![Sync card part way through uploading two clips, with the progress bar, the speed and Cancel](images/holofan-sync-card.png)

### Limits

- The fan takes clips slowly: Sync assumes about 25 KB per second until it has measured a run (measured runs were 25 to 31 KB per second), so a 10-second clip, about 15 MB, takes roughly 8 to 10 minutes. Each clip shows its estimate, and Sync learns the real speed from each run.
- Files changed on the fan by other means show only after the next Sync, which always reads the card first.
- Sync doesn't change the fan's volume or switch its power. The HoloLifter's relay command does that (see Troubleshooting).

## WCB commands

The clip view shows the command that plays the clip, with a **Copy** button. Paste it into a WCB stored command or a SHADOW button (see [[Automating-with-WCB-Commands]]). When your WCB uses its own special characters, the clip view also shows the command in that WCB's spelling.

With HoloFan firmware 0.9.3 or later on the fan, the command plays a clip by its slot, for example `;wHoloFan,#HLFT07`, and stays the same when other clips come and go. With older firmware it plays by position in the fan's list, for example `;wHoloFan,#HLFG2`, which **changes when clips are added or removed**; the clip view warns about it.

A clip that isn't on the fan has no play command yet: switch it On fan and Sync.

**Play on fan** sends the command through this Booster's WCB and checks that the fan started the clip.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| Fan not answering | If the fan is powered through the HoloLifter's fan relay, turn the relay on (`;wHoloLifter,#HLF1`), give the fan a few seconds, then Sync again |
| The fan is busy; try again in a moment | The fan does one thing at a time. Wait a few seconds and try again |
| This WCB hasn't met the fan yet | The WCB only reaches boards it has heard from. Power the fan within range of that WCB, wait a minute, then try again. If it stays, check the node ID in the HoloFan setup card |
| The fan couldn't join … | The fan couldn't reach this Booster's WiFi. Sync again and check the fan is in range |
| The fan dropped out during the upload | It lost power or WiFi. That clip shows **Interrupted**; the next Sync uploads it again |
| The fan couldn't create the file | The card may be full, or a file cut short by a power loss may be stuck on it. Remove clips and Sync again, or use **Format the fan's card and upload everything again**: it erases every clip on the card, files only on the fan included, then uploads every clip switched On fan |
| DroidNet restarted during the Sync | The Booster brings the fan back to the mesh by itself. Sync again |
| Still on the fan's card: … | The fan couldn't remove a file (this can happen to the clip it is playing). Pause the fan, then Sync again |
| Not uploaded: … The fan's card may still hold an old copy | The fan couldn't confirm it had removed a clip's old copy. Pause the fan, then Sync again |

## Related pages

- [[HoloFan-Create]]
- [[Config-Tab]]
- [[WCB-Tab]]
- [[Network-Modes]]
- [[Automating-with-WCB-Commands]]
- [[What-You-Need]]
