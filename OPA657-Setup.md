It goes without saying, but i'm going to say it anyway, you should double check each connection after each mod, with your multimeter. It can save you trouble later...  

This modification procedure uses 0603 SMD components, for alternates using "big" components, see other modification pages.

### This OPA657 setup works best with 50 ohm load / termination. Note that this is NOT the optimal value for use with AD8367 boards.  **This mod is for use with OPA657 only.

### Picture of stock card for reference: https://raw.githubusercontent.com/tandersn/cxadc-hw-mod/main/X_Pictures/cxcard4ad8367/stockCXwhite.jpg

***

### Picture of stock card with important components marked: ![marked up card](https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/cxcard4ad8367/stockCXwhite_markup.jpg?raw=true)

* It's easier to do the mods if you remove the bracket temporarily, so do that first.
* Remove the crystal Y1 (in GREEN) and replace with the 40mhz crystal product listed on main page.
* If using a BNC or SMA to RCA adapter: https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/sma2rca.jpg or https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/bnc2rca.png , modify vmux 1 (RCA) input to remove components annotated in RED: C59, C31, L8, R24

* > Solder a "0" ohm resistor in position L8
* > Solder a "50" ohm resistor in position R24
* > Leave C59 unpopulated
* > Leave C31 unpopulated
* If using an SVIDEO to BNC breakout dongle: https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/svid2bnc.jpeg?raw=true modify vmux 2 (svideo) input to remove components annotated in BLUE: C61, L3, R1
* > Solder a "0" ohm resistor in position L3
* > Solder a "50" ohm resistor in position R2
* > Leave C61 unpopulated
* Personally, i prefer to remove the RCA jack and mount a BNC jack in its place (in conjunction with the vmux 1 mod from above)
https://github.com/tandersn/cxadc-hw-mod/wiki/CX-CARD:--Replace-RCA-jack-with-BNC-jack
* there is no detriment to modifying both inputs, other than you won't be able to use the card for regular CVBS capture.
* once the you are done, replace the bracket.

### Here's a picture of my crystal and vmux 2 mod:
![vmux2 mod](https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/cxcard4ad8367/IMG_20221009_120825_199.jpg)




