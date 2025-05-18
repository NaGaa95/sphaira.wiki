# Dumping

sphaira supports the option to dump games via the Games menu.

for adding your own custom locations, see the [locations page on the wiki](https://github.com/ITotalJustice/sphaira/wiki/Locations).

---

## Selecting content to dump.

- All: Dumps all content (see below for more info).
- Application: Dumps the base game ONLY.
- Patch: Dumps the update ONLY.
- AddOnContent: Dumps the dlc ONLY.
- DataPatch: Dumps dlc update ONLY.

---

## microSD card

dumps the game to `/dumps/NSP/`.

## USB transfer

Creates a usb client in which another application can connect to in order to install the game (sphaira, awoo, tinleaf).

The below are some example setups.

### Dock + USB-C cable

Insert switch A into the dock and navigate to the games menu and select the game you wish to dump. Next, on switch B, launch the USB install menu and connect your USB-C cable to switch B and to the dock. The install should begin immediately.

### USB-C to USB-C

On switch B, launch the USB install menu and connect the USB-C cable to both consoles. Ensure you see the message on switch B `Connected, waiting for file list...`. If you do not see this message, re-insert the cable to switch B until you see this message (it may take 1-3 attempts). Finally, on switch A select the games that you wish to dump.

## /dev/null

this is used for benchmarking, no data is actually dumped.

---

## Limitations / Notes

- Currently, sphaira can only dump titles that use common tickets.
- Sphaira does not modify the data it is dumping. It is dumped exactly as it's stored on the switch.