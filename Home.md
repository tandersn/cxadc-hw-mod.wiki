# Welcome to the cxadc-hw-mod wiki!
## This is a "work in progress".  

The reason for HW modification is because we are using the devices for something other than the intentions they were designed for. 

The CX card was designed to capture CVBS signals, so probably somewhere around 8mhz max frequency expectations, and the input filtering is designed around that. That's a fine frequency for VHS, but it is way too low for laserdisc, and possibly for some other tape formats (like SVHS).

The pre assembled amplifier boards like the opa657 and ad8367 i have been using, it isn't 100% clear what they are assembled for and used for, i think maybe SDR application? If so, then they are designed to work optimally at much higher frequencies than baseband.


Currently, working with this (my preferred) setup:
* CARD:    White PCIe CX23883 card (pic to identify: https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/cxcard4ad8367/stockCXwhite.jpg)
* AMP:     RMS mode configured AD8367 board (pic to identify: https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/ad8367_RMS/stockAD8367_RMS.jpg)
* FILTER:  Mini Circuits SXLP-13+
* CRYSTAL: 40MHz - ABRACON ABLS2-40.000MHZ-D4YF-T 18pF 30ppm HC-49/US 
* POWER:   3x AAA battery holder with switch: https://www.amazon.com/LUORNG-Battery-Holder-Switch-Cover/dp/B09MLRNC6N
* MISC:    resistors, capacitors, small project box, SMA/BNC/RCA adapters and connectors, small zip ties, double sided foam tape







 
