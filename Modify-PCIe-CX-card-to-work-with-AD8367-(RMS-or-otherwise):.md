It goes without saying, but i'm going to say it anyway, you should double check each connection after each mod, with your multimeter. It can save you trouble later...

The AD8367 (RMS or otherwise) works best with 200 Ohm load / termination per the datasheet. Note that this is NOT the optimal value for use with OPA690 or OPA657. **This mod is for use with AD8367 only.**
1. It's easier to do the mods if you remove the bracket temporarily, so do that first.
2. Remove the 5 components annotated in RED, C59, C31, L8, R24, Y1:
![Marked up white CX23883 card](https://raw.githubusercontent.com/tandersn/cxadc-hw-mod/main/X_Pictures/cxcard4ad8367/stockCXwhite_markup.jpg)
3. The card should look like this after the removal:
![Components Removed](https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/cxcard4ad8367/whiteCX_components_removed.jpg)
4. Solder a 22 ohm resistor at position L8, and a 181 ohm resistor at position R24, and the 40mhz crystal to Y1:
![Modded Card](https://raw.githubusercontent.com/tandersn/cxadc-hw-mod/main/X_Pictures/cxcard4ad8367/whiteCXcomponents_added.jpg)
5. Re - attach the bracket and install in computer.