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
2. Choose it under **Target Device**. Each entry shows the device's name with its USB port, then its serial port, for example `CH340 (port 1-1.3) (/dev/ttyUSB0)`. A name you gave it on the [[USB-Devices-Tab]] replaces the first part. A device that a VirtualHere client is using shows **(in use remotely)**.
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

**Choose the board type yourself when you know it, and do not use Auto-detect for an Arduino.** For an Arduino, Auto-detect can also open the USB port of another board on the Booster, which restarts that board (SHADOW's Mega, for example), and if it cannot read the board's signature it falls back to guessing Uno, Nano, Mega and Leonardo in turn. Choosing Uno, Nano or Mega skips all of that. Leonardo and Micro are the exception: the Booster resets the board you selected, but then flashes to the first `/dev/ttyACM` port it finds, which may be a different board. Every board whose port is named `/dev/ttyACM…` counts (an Uno or Mega with a USB chip, an ESP32 with built-in USB, a Teensy such as the HCR, a Pico, a Maestro); boards on a `/dev/ttyUSB…` port, such as CH340 boards, do not. No screen shows every board's port name: **Target Device** lists only Arduino-type boards, so a Maestro, the HCR or a Pico is missing from it, and the USB Devices tab and the Dashboard show USB bus addresses (`/dev/bus/usb/…`) instead. So before you flash a Leonardo or Micro, unplug every other board except the ones **Target Device** lists with a `/dev/ttyUSB…` port. For flashing an ESP32, Auto-detect is fine.

For example, flash the Mega on SHADOW with **Arduino Mega** chosen (see [[SHADOW-Tab]]).

### Detect Board Only

**Detect Board Only** identifies the selected board without flashing it, and fills **Board Type** with the result. Use it only when you are not sure what is plugged in, and with the same care as Auto-detect: for an Arduino it can open another board's port and restart that board, and it starts with the Arduino check even for an ESP32. The console shows an Arduino's board type, chip, programmer and baud rate, or an ESP32's chip, flash size and flash mode.

### A WCB target

When WCB Management is on and you have ticked a board as a WCB in Config → Features → WCB Boards (see [[Config-Tab]]), its entry in **Target Device** ends with **(WCB)** and a warning appears: "This board is a WCB. Use WCB Wizard → Update FW instead: it keeps the board's configuration and firmware channel." If you click **Flash Firmware** anyway, the Booster asks "Flash a WCB from the Firmware tab?"; choose **Flash anyway** to continue.

### The HCR's USB port

The HCR vocalizer's USB port cannot be flashed from this tab. The Booster refuses to flash it; the HCR is managed from the HCR tab (see [[HCR-Tab]]).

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
- **Target Device** lists only Arduino-type devices: boards on an Arduino, CH340, FTDI, CP210x or Prolific USB chip, or with "Arduino" in the product name. A board on another USB chip shows on the USB Devices tab but not here.

### Flash fails

- Read the Flash Output for the error message.
- If you chose a board type by hand, check it is the right one.
- Do not unplug the board while it flashes.
- For an ESP32, put the board in bootloader mode (hold BOOT while pressing RESET) and try again.

### Auto-detect could not identify the board

Choose the board type by hand, or run **Detect Board Only** and read the console. For a Leonardo or Micro, press the board's reset button and try again.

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
