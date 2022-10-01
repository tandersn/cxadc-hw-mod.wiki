# Welcome to the cxadc-hw-mod wiki!

Currently, my recommended setup is:
* CARD:    White PCIe CX23883 card
![Stock White PCIe CX card](https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/cxcard4ad8367/stockCXwhite.jpg)
* AMP:     RMS mode configured AD8367 board
![AD8367 RMS board](https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/ad8367_RMS/stockAD8367_RMS.jpg)
* FILTER:  Mini Circuits SXLP-13+
* CRYSTAL: 40MHz - ABRACON ABLS2-40.000MHZ-D4YF-T 18pF 30ppm HC-49/US 
* POWER:   3x AAA battery holder with switch: https://www.amazon.com/LUORNG-Battery-Holder-Switch-Cover/dp/B09MLRNC6N
* MISC:    resistors, capacitors, small project box, SMA/BNC/RCA adapters and connectors, small zip ties, double sided foam tape

It goes without saying, but i'm going to say it anyway, you should double check each connection after each mod, with your multimeter. It can save you trouble later...

##  Modify the card to work with AD8367 (RMS or otherwise):
The AD8367 (RMS or otherwise) works best with 200 Ohm load / termination per the datasheet. Note that this is NOT the optimal value for use with OPA690 or OPA657. **This mod is for use with AD8367 only.**
1. It's easier to do the mods if you remove the bracket temporarily, so do that first.
2. Remove the 5 components annotated in RED, C59, C31, L8, R24, Y1:
![Marked up white CX23883 card](https://raw.githubusercontent.com/tandersn/cxadc-hw-mod/main/X_Pictures/cxcard4ad8367/stockCXwhite_markup.jpg)
3. The card should look like this after the removal:
![Components Removed](https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/cxcard4ad8367/whiteCX_components_removed.jpg)
4. Solder a 22 ohm resistor at position L8, and a 181 ohm resistor at position R24, and the 40mhz crystal to Y1:
![Modded Card](https://raw.githubusercontent.com/tandersn/cxadc-hw-mod/main/X_Pictures/cxcard4ad8367/whiteCXcomponents_added.jpg)
5. Re - attach the bracket and install in computer.

## Modify the AD8367 RMS board
The amp boards sold on ebay and aliexpress are most assuredly not configured for optimal use at base band, so some modifications are required. The AD8367 has internal 200 ohm termination, which works well with the laserdisc players i have tested. To prevent and DC issues, we install a capacitor on the input signal path. 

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

 
