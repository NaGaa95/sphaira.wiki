# Dumping

sphaira supports the option to dump games via the Games menu.

for adding your own custom locations, see the [locations page on the wiki](https://github.com/ITotalJustice/sphaira/wiki/Locations).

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