# Multi-Booster Droids

A droid can carry more than one Signal Booster. This page explains why you might do that, how the Boosters find each other, how they share one WiFi hotspot, and how their WCBs work together. The worked example is C2-B5, a droid with three Boosters.

## Why more than one Booster

One Booster is enough for most droids. A second or third helps when the droid is big:

- **Distance.** A body and a dome are far apart. A Booster in each keeps USB cables short.
- **WCB capacity.** A Booster listens to up to 4 WCBs on a Pi Zero 2 W, and up to 8 on a Pi 3 or Pi 4. Each extra Booster adds more room.
- **One place to look.** The [[Droid-Tab]] shows every Booster in the droid together, so you can check health, update software and flash firmware across all of them.

## How Boosters find each other

Boosters advertise themselves on the network with mDNS, the same system that makes `droidnet.local` work. Each Booster scans the network for other DroidNet Boosters and lists them on the [[Droid-Tab]]. They also appear in the device menu at the top of every page.

So that the scan works:

- Every Booster must be on the same network: your home WiFi, or the lead Booster's hotspot (see [The Droid WiFi role](#the-droid-wifi-role)).
- A Booster that falls back to its own hotspot, with no other Booster joined to it, is not found by the others.
- [[Network-Modes]] covers connecting several Boosters to one WiFi network.

A Booster that was seen before but is not reachable now stays in the list as an offline row, with a trash button (**Remove from list**).

### Names

Give each Booster its own name. A Booster still called `droidnet` that finds another device using that name takes the next free one (`droidnet-02`, `droidnet-03`, and so on). A name you type in **Config → Network → Device Name** that is already taken becomes `<name>-02` when you rename. A Booster with a name of its own is never renumbered later: if another device then answers to its name, the Booster answers at `<name>-2.local` instead, and its Droid tab card shows **Name in use**. Rename one of the two to clear it. If the Booster is renamed to `<name>-2.local` while nothing else uses the name, DroidNet puts the name back by itself. [[Installation]] has the details.

## The Droid WiFi role

Away from home, each Booster would otherwise make its own hotspot, and your phone would have to join one hotspot per Booster. The Droid WiFi role fixes that: one Booster makes the hotspot for the whole droid, and the others join it.

- **Lead:** the Booster that makes the droid's hotspot. This is the Booster you connect your phone or laptop to.
- **Members:** the other Boosters. They join the lead's hotspot instead of making their own.
- **Standalone:** a Booster that is neither. This is the default, and it behaves as it always has.

### Set it up at home

Do this while all the Boosters are on your home network.

1. Open the [[Droid-Tab]] and make sure every Booster in the droid is listed.
2. On the Booster that should lead, open [[Config-Tab]], then Network, then **Droid WiFi role**.
3. Choose **Make this booster the droid's lead**.
4. Tick the Boosters that should be members, then confirm. Nothing is ticked to start with. The list is the Droid tab's list, which can include Boosters from other droids on the same network, so tick only this droid's Boosters. Each row shows the Booster's last address to help you tell them apart.

The lead sends its hotspot name and password to each member, so you do not type them anywhere else. To add or remove members later, choose **Change members**.

### What the lead pushes

The lead saves its hotspot on each member as a saved WiFi network, below every network you added yourself. At home, a member still joins your home WiFi first. The lead also sets the waiting times described below. It checks on its members again every few minutes and brings back any that drifted.

### What happens when the hotspot is not there

Each Booster still keeps its own fallback hotspot, so you can always reach it at `192.168.4.1` in AP mode.

- The **lead** waits 30 seconds for a known network, then starts the droid's hotspot.
- A **member** waits up to 2 minutes. By then the lead's hotspot is normally up and the member joins it. If the lead is switched off or missing, the member gives up and starts its own hotspot.
- A **standalone** Booster, or a member that pressed **Leave**, waits 60 seconds.

### Member statuses

The lead shows each member's state:

- **Synced:** the member has the lead's hotspot and is up to date.
- **Waiting to reach it:** the lead could not reach that member yet. It keeps trying, so power the member on and put it on the same network.
- **Can't sync**, with a reason: the member refused or could not take the change. For example, it follows a different lead, or it needs a DroidNet update first.
- **Left the droid:** you pressed **Leave** on that member. The lead does not add it back unless you tick it again in **Change members**.

### Stopping

- **Stop being the lead** (on the lead) releases every member. If a member could not be reached, you are told which ones. Open each of those Boosters and choose **Leave** on its Droid WiFi role card.
- **Leave** (on a member) takes it back to standalone. It stops joining the lead's hotspot and goes back to waiting 60 seconds before it starts its own.

## Field networking essentials

- **Set up at home first.** The lead can only reach the members while they are on the same network.
- **Switch to AP Mode** and **Stay in AP mode permanently** both stay in effect after the power is cycled. **Retry WiFi**, in the banner shown when a Booster has fallen back to its hotspot, tries your WiFi again and also ends a permanent AP choice.
- **Updates need internet.** Each Booster checks for and downloads its own updates, and the lead's hotspot has no internet, so an update fails there. Update while the Boosters are on a WiFi network with internet, or upload the update package to each Booster under **Config → System → System Update → Manual Update**, which works on the hotspot too. See [[Updating]].
- **WiFi crashed.** If a Booster says its WiFi driver has crashed, its WiFi hardware has stopped and cannot restart itself. Power-cycle the droid. The Droid tab shows a **WiFi crashed** badge on the affected Booster.

[[Network-Modes]] has the full AP and client mode story.

## Each Booster has its own WCB

Every Booster talks to its own WCB over USB, and the WCBs mesh with each other over ESP-NOW, so they behave as one network whichever Booster you are connected to. Any WCB can describe the whole mesh. The [[Droid-Tab]] has a card, "WDP: the droid's boards", that shows each WCB in the droid, its firmware, whether it is live, and what is announced on each of its serial ports, followed by the mesh clients. It is read-only and is read when the tab opens or when you press Refresh.

For the boards themselves, see [[WCB-Tab]]. If you are planning a droid, [[What-You-Need]] lists the hardware and [[Adding-DroidNet-to-Your-Droid]] walks through adding a Booster. [[Automating-with-WCB-Commands]] covers commands that act across the mesh.

## Example: C2-B5

C2-B5 is the owner's own droid, with three Boosters: c2-body, c2-superdome and c2-domeplate. It is one working example, not a layout you need to copy. Your droid can have fewer Boosters, more, or different boards.

![C2-B5's three Signal Boosters, their WCBs and the boards on them](images/diagram-multi-booster.png)

- **c2-superdome** is the lead. It makes the droid's hotspot, and has a Maestro, a screen on HDMI and WCB 2. WCB 2 serves the dome boards: an R-Series logic engine, a PSI Pro and FlthyHPs, running DroidNet-RSeriesLogics, DroidNet-PSIPro and DroidNet-FlthyHPs. [[What-You-Need]] lists the forks.
- **c2-body** and **c2-domeplate** are Droid WiFi members. They join c2-superdome's hotspot. c2-body has a Maestro and WCB 1, which serves SHADOW on port S2, the HCR on port S3 and a CHiRP on port S4. It also reads a Victron SmartShunt over Bluetooth LE. c2-domeplate has a Maestro and WCB 3.
- **The HoloFan and its HoloLifter** are wireless. They are on the ESP-NOW mesh as a whole, so any of the three WCBs can reach them. Neither is wired to a particular WCB. HoloFan is switched on only on c2-superdome.

Whichever Booster you open, the [[Droid-Tab]] lists all three, and any of the three WCBs can describe the whole mesh.

### Key to the diagram

- Booster: [[Droid-Tab]], [[Network-Modes]]
- WCB: [[WCB-Tab]]
- Pololu Maestro: [[Maestro-Tab]]
- SmartShunt, screen, SHADOW, HCR, CHiRP, dome boards, HoloFan, HoloLifter: see [[What-You-Need]]
- WCB commands across the mesh: [[Automating-with-WCB-Commands]]
