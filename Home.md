# Welcome to the cxadc-hw-mod wiki!

Currently, my recommended setup is:
* CARD:    White PCIe CX23883 card
![Stock White PCIe CX card](https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/cxcard4ad8367/stockCXwhite.jpg)
* AMP:     RMS mode configured AD8367 board
![AD8367 RMS board](https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/ad8367_RMS/stockAD8367_RMS.jpg)
* FILTER:  Mini Circuits SXLP-13+
* CRYSTAL: 40MHz - ABRACON ABLS2-40.000MHZ-D4YF-T 18pF 30ppm HC-49/US 

##  Modify the card to work with AD8367 (RMS or otherwise):
The AD8367 (RMS or otherwise) works best with 200 Ohm load / termination per the datasheet. Note that this is NOT the optical value for use with OPA690 or OPA657. This mod is for AD8367 only.
1. It's easier to do the mods if you remove the bracket temporarily, so do that first.
2. Remove the 5 components annotated in RED, C59, C31, L8, R24, Y1:
![Marked up white CX23883 card](https://raw.githubusercontent.com/tandersn/cxadc-hw-mod/main/X_Pictures/cxcard4ad8367/stockCXwhite_markup.jpg)
3. The card should look like this after the removal:
![Components Removed](https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/cxcard4ad8367/whiteCX_components_removed.jpg)
4. Solder a 22 ohm resistor at position L8, and a 181 ohm resistor at position R24, and the 40mhz crystal to Y1:
![Modded Card](https://raw.githubusercontent.com/tandersn/cxadc-hw-mod/main/X_Pictures/cxcard4ad8367/whiteCXcomponents_added.jpg)
5. Re - attach the bracket and install in computer.

