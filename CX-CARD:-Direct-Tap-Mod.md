## Do this mod at your own risk! If you aren't careful, you could ruin something (but that kind of goes for all of these mods really)

### This mod is optional, but if you do this mod, you don't need to remove or add any SMD components except the big crystal. 

This mod is not for the faint of heart, however, to be honest, this is my preferred method. When not modding cards to annotate instructions, this is how i do it. The reasons are:
1. It is very quick and easy.
2. It leaves very little to none, "unknown" elements. On one of my 0603 SMD mod attempts, solder must have flowed under the component and connected between the 2 pads on the PCB, making a short, it took a while to track it down.
3. It allows the use of non SMD components for the termination, which are quicker and easier to work with (for me at least).
4. Seems to imbue a slight SNR boost (could just be from the BNC mod though).

***

## This mod requires the BNC mod: https://github.com/tandersn/cxadc-hw-mod/wiki/CX-CARD:--Replace-RCA-jack-with-BNC-jack  but don't do the last step of that mod.
### The DC blocking caps for the PCIe cx card are:
* VMUX 0 = C16 (unpopulated on white card)
* VMUX 1 = C53
* VMUX 2 = C11

* Determine which VMUX you want to mod. I prefer VMUX2 because with VMUX1 you still need to remove SMD C31 if using cards that have it. 
* Using a small drill bit, **_BY HAND_**, slowly twist in a clockwise direction over the trace just before the DC blocking cap of your desired VMUX. You may want to practice on an old broken piece of electronics before attempting the actual mod. Example VMUX 2 only:
![drill tap vmux2](https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/cxcardtobnc/drill+tap1.png?raw=true)
* Example VMUX 1 and VMUX 2 (note: i have yet to remove C31 in this picture, but i did after):
![drill tap 2](https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/cxcardtobnc/drill+tap2.png?raw=true)
* Check and make sure there is no continuity after drill bit maneuvers from the DC blocking cap to the L# of that input.
* Clean the board, i use an old toothbrush, brushing away from CX chip.
* Solder a wire from the BNC connector to the "away from the chip side" of the DC blocking cap as shown in the pictures. 
* If using an external T connector and Terminator, you're done!
* If not using external terminator, add a normal size resistor for termination, using values appropriate for your particular setup:


![Big Internal Termination](https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/cxcardtobnc/BgIntTerm.jpg?raw=true)







