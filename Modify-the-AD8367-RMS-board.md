It goes without saying, but i'm going to say it anyway, you should double check each connection after each mod, with your multimeter. It can save you trouble later...  (yes, i'm going to say this on every mod page!)

The amp boards sold on ebay and aliexpress are most assuredly not configured for optimal use at baseband, so some modifications are required. The AD8367 has internal 200 ohm termination, which works well with the laserdisc players i have tested. To prevent and DC issues, we install a capacitor on the input signal path. 

Unfortunately, the AD8367 RMS boards i have, have no indicators naming the components. So i  marked up the image directly. Remove the black jumpers that configure RMS mode for now (but make sure to put them back later!).

1. Proceed to modify the amp board as notated in this picture:
![ad8367aru markup](https://raw.githubusercontent.com/tandersn/cxadc-hw-mod/main/X_Pictures/ad8367_RMS/stockAD8367_RMS_markup.jpg)
2. Optional, but recommended, remove the power supply block (green in this picture) and solder the wires from the battery pack directly to it. I have found it to be problematic and have intermittent connectivity issues. 
3. After mods you should have something like this:
![ad8367aru mod'd](https://raw.githubusercontent.com/tandersn/cxadc-hw-mod/main/X_Pictures/ad8367_RMS/modAD8367_RMS.jpg)
4. Optional, but recommended, use foam type double sided tape to affix the amp board to the power pack, and zip tie the wires, apply tape to bottom of amp board:
![tape on board](https://raw.githubusercontent.com/tandersn/cxadc-hw-mod/main/X_Pictures/ad8367_RMS/doulbe_tape_ad8367.jpg)
Stick amp onto battery pack and zip tie wires:
![done](https://raw.githubusercontent.com/tandersn/cxadc-hw-mod/main/X_Pictures/ad8367_RMS/done_amp_ad8367.jpg)