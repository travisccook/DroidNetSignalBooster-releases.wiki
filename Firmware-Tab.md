# Firmware Tab

## What it does

The Firmware tab flashes firmware to an Arduino or an ESP32 board plugged into the Signal Booster's USB port. Pick the board, pick a firmware file, and click **Flash Firmware**. The console below shows what the flasher is doing.

- **Arduino** boards take a `.hex` file: Uno, Nano, Mega, Leonardo and Micro.
- **ESP32** boards take a `.bin` file: ESP32, ESP32-S2, ESP32-S3 and ESP32-C3.

> **Flashing a WCB?** Use **WCB Wizard → Update FW** (see [[WCB-Wizard]]) instead. It keeps the board's configuration and firmware channel; this tab does not look after them, and a merged ESP32 image erases the board's stored settings. The Firmware tab warns you if you try (see [A WCB target](#a-wcb-target) below).

<!-- screenshot:firmware-overview - Firmware tab showing device dropdown, file selector, board type, and flash button -->

![Firmware flashing interface with device selection and board type options](images/firmware-overview.png)

## Flash a board

1. Plug the board into the Booster's USB port.
2. Choose it under **Target Device**. Each entry shows the device's name (its maker and model) with its USB port, then its serial port, for example `QinHeng Electronics CH340 serial converter (port 1-1.3) (/dev/ttyUSB0)`. A name you gave it on the [[USB-Devices-Tab]] replaces the first part. A device that a VirtualHere client is using shows **(in use remotely)**.
3. Under **Firmware File**, pick the `.hex` or `.bin` file.
4. Set **Board Type** (see below).
5. For an ESP32 `.bin`, read the **ESP32 Binary Analysis** card. If it shows a warning, tick **I understand the risks and want to proceed**.
6. Click **Flash Firmware**.

While it flashes, the page disconnects the Serial tab (and the WCB tab, if it is on the same board) so the flasher can use the port, and locks this tab's controls until the flash ends. **Flash Progress** shows "Flashing firmware… Don't unplug the board." with the seconds elapsed (an ESP32 can take up to a minute), then **Flash complete** or the failure message, and the time taken. **Flash Output** holds the full log: **Copy** copies it and **Clear** empties it.

### Board Type

| Option                                                                                       | Use for                            |
| -------------------------------------------------------------------------------------------- | ---------------------------------- |
| **Auto-detect**                                                                              | Let the Booster identify the board |
| **Arduino Uno**, **Arduino Nano**, **Arduino Mega**, **Arduino Leonardo**, **Arduino Micro** | The matching Arduino               |
| **ESP32**, **ESP32-S2**, **ESP32-S3**, **ESP32-C3**                                          | The matching ESP32 chip            |

**Choose the board type yourself when you know it.** Choosing Uno, Nano or Mega skips the probing. Auto-detect talks only to the selected board, but it restarts that board while it checks, and it is slower: it tries to read the board's signature (on a `/dev/ttyUSB` port at several baud rates), which tells an Uno from a Nano, including a Nano with the old 57600 baud bootloader, and, failing that, tries Uno, Nano, Mega and Leonardo in turn. A Leonardo or Micro needs its board type chosen; with Auto-detect the flash is expected to fail. For flashing an ESP32, Auto-detect is fine.

For example, flash the Mega on SHADOW with **Arduino Mega** chosen (see [[SHADOW-Tab]]).

### Detect Board Only

**Detect Board Only** identifies the selected board without flashing it, and fills **Board Type** with the result. Use it only when you are not sure what is plugged in, and bear in mind that it restarts the selected board while it checks, and that it starts with the Arduino check even for an ESP32. The console shows an Arduino's board type, chip, programmer and baud rate, or an ESP32's chip, flash size and flash mode. On the HCR's port, Detect Board Only is refused, and the console shows "<port> is the HCR vocalizer's USB port. It is managed from the HCR tab and cannot be flashed from here." Any other refusal or error shows in the console as the text the Booster sent back.

### A WCB target

When WCB Management is on and you have ticked a board as a WCB in Config → Features → WCB Boards (see [[Config-Tab]]), its entry in **Target Device** ends with **(WCB)** and a warning appears: "This board is a WCB. Use WCB Wizard → Update FW instead: it keeps the board's configuration and firmware channel." If you click **Flash Firmware** anyway, the Booster asks "Flash a WCB from the Firmware tab?"; choose **Flash anyway** to continue.

### The HCR's USB port

The HCR vocalizer's USB port cannot be flashed from this tab. **Target Device** does not list it: the Booster leaves out ports it knows belong to the HCR, to a Maestro (both of its ports) or to a Raspberry Pi Pico or CHiRP, in the main list and in the fallback list of every USB serial port. If the HCR's port is somehow chosen anyway, the Booster refuses to flash it and the progress card and console show "Flash failed: <port> is the HCR vocalizer's USB port. It is managed from the HCR tab and cannot be flashed from here." The HCR is managed from the HCR tab (see [[HCR-Tab]]).

## ESP32 binary analysis

When you pick a `.bin` file, the **ESP32 Binary Analysis** card shows:

- **Binary Type**: Application, Bootloader, Partition Table, OTA Data, Merged Binary or Unknown.
- **Flash Address**: where the file will be written.
- **Partitions**: the partition table, when the file is one.

Some types carry a warning, and **Flash Firmware** will not start until you tick **I understand the risks and want to proceed**:

- **Bootloader**: a wrong bootloader can brick the board. It is written at the connected chip's bootloader address: 0x1000 on ESP32 and S2, 0x0 on S3 and C3.
- **Partition Table**: a wrong table stops the board booting.
- **OTA Data**: only needed for firmware that updates itself over the air.
- **Merged Binary**: a full-flash image written at 0x0. It replaces the bootloader, the partition table and the settings area, so **the board's stored configuration is erased**. You must acknowledge this before it flashes.

An ordinary **Application** image is written at 0x10000. The Booster refuses to write an application anywhere lower, because that would overwrite the bootloader, partition table and saved settings.

### Advanced ESP32 Options

Tick **Advanced ESP32 Options (Multi-file flashing)** to flash several files in one go. Each is optional:

- **Bootloader**: written at 0x1000 on ESP32 and S2, 0x0 on S3 and C3, chosen from the connected chip.
- **Partition Table**: usually at 0x8000.
- **OTA Data**: `boot_app0.bin`, for OTA-enabled apps, usually at 0xE000.

A **Binary Analysis** list names each file's type. When the main file is not a merged image, a note appears if the bootloader or partition table is missing, saying the Booster will try to use a system default.

## Troubleshooting

### Board not in the list

- Try a different USB cable; some are charge-only.
- Try a different USB port, or a powered USB hub for boards that draw a lot of power.
- Check the board is powered, then look for it on the [[USB-Devices-Tab]].
- **Target Device** lists only Arduino-type devices: boards on an Arduino, CH340, FTDI, CP210x or Prolific USB chip, or with "Arduino" in the product name. A board on another USB chip shows on the USB Devices tab but not here, unless no Arduino-type board is plugged in. The list then shows every USB serial port except those of the HCR, a Maestro, or a Raspberry Pi Pico or CHiRP, each named **Serial Device** with its port, for example `Serial Device (/dev/ttyACM0)`.

### Flash fails

- Read the Flash Output for the error message.
- If you chose a board type by hand, check it is the right one.
- Do not unplug the board while it flashes.
- For an ESP32, put the board in bootloader mode (hold BOOT while pressing RESET) and try again.

### Auto-detect could not identify the board

Choose the board type by hand, or run **Detect Board Only** and read the console. For a Leonardo or Micro, choose its board type: Auto-detect is expected to fail on these.

### The Leonardo or Micro did not come back

The flash fails with "Couldn't reach the Arduino Leonardo on <port> in its bootloader, so nothing was flashed. Click Flash Firmware again; if it fails the same way, press the board's reset button once straight after clicking." (or "Micro" for a Micro). Nothing was written to the board. Do as the message says. Other boards on the Booster do not need to be unplugged.

### Garbled output after a flash

The baud rate in your firmware does not match the one the Serial tab is using. Open the [[Serial-Tab]] and try other baud rates.

### The board is unresponsive after a flash

An Arduino can be flashed again straight away. An ESP32 may need bootloader mode: hold BOOT while connecting the USB cable.

## Related pages

- [[WCB-Wizard]] - Update a WCB's firmware without losing its settings
- [[USB-Devices-Tab]] - See and rename connected devices
- [[Serial-Tab]] - Test communication after flashing
- [[Config-Tab]] - Mark a board as a WCB
- [[SHADOW-Tab]] - Flashing SHADOW's Mega
- [[HCR-Tab]] - The HCR's own USB port
- [[Troubleshooting]] - General troubleshooting
