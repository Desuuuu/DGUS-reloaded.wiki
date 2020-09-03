These steps will guide you through the process of flashing your touchscreen's firmware.

This process will require a micro SD card with a capacity under 8GB (larger micro SD cards might not work for this purpose).

## Prerequisites

1. Download the `DWIN_SET.tar.gz` archive from the [latest release](https://github.com/Desuuuu/DGUS-reloaded/releases).
2. Extract the content of the archive. You should now have a folder called `DWIN_SET`, which we'll use later.
3. *Optional* - If you are coming from a different firmware, it is recommended to replace the `T5UID1.CFG` file in the `DWIN_SET` folder with the one available [here](https://github.com/Desuuuu/DGUS-reloaded/blob/master/extras/flash_reset).

## Preparing the micro SD

1. Start by formatting your micro SD card. Select **FAT32** for the file system and **4096 bytes** sector size (these parameters are strictly required for the procedure to work).
2. Copy the `DWIN_SET` folder from the archive you previously downloaded to the root of your micro SD card.
3. Unmount and unplug your micro SD card.

⚠️ **You must use the `DWIN_SET` folder from the release archive, not the repository** ⚠️

## Flashing the touchscreen

1. Turn off and unplug your printer (both power and USB).
2. You will need to access the micro SD slot on the back of the touchscreen (not the one that could be on your mainboard). If necessary, open the printer to be able to access this slot.
3. Insert the micro SD card into the slot.
4. Plug the printer's power cable back (and only the power cable) and turn the printer on.
5. After a few second, the screen's background will turn blue and the flashing procedure will begin.
6. **Do not cut power to the printer while the flashing procedure is running!**
7. When the procedure ends, you will be back on the page with a blue background. There will be an **END** message at the top and you'll be presented with a summary of what was flashed.
8. At this point, you can turn your printer back off, remove the micro SD card from the touchscreen and reassemble your printer if you had to disassemble it previously.

You're now done with flashing your touchscreen's firmware.