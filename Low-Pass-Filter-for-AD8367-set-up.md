The SXLP-13+ Low Pass filter from mini-circuits works exceedingly well for Laserdisc and VHS RF capture (it is not sufficient for MUSE LD capture). It's a nice little box with a shield housing already on it. PIN 1 is annotated by a small triangle in one corner of the bottom PCB. 

***

### NOTE: the triangle itself is ground / shield. It is the pad adjacent to the triangle that is PIN #1. Do not solder your signal wire to the triangle (ask me how i found this out!).

***

Pin #1 and Pin #8 are the signal path pins, the rest are all ground (review the datasheet for clarification).  I'm not going to do step by step instructions here, as it is pretty straightforward. Connect PIN #1 and PIN #8 to the center of your connectors / cables with a 47-51 ohm resistor in series. Annotate which end has the resistor, it makes a difference in the filter performance. In this first setup, i use a simple project box and BNC panel mount connectors:
![open lpf](https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/LowPassFilter/open_ad8367_13+.jpg?raw=true)
![close lpf](https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/LowPassFilter/close_ad8367_13+.jpg?raw=true)

***

An alternate way, is to cut a BNC/SMA cable in half, and solder the cut ends to the filter inside a project box or something else. Make sure you use the zip ties **tight** to keep the cable pulling on the filter, and pulling off the pads of the filter. NOTE: in this picture the resistor is absent, but for AD8367 operation, you need it, just like the box lpf above. This picture is just an example:
![cut wire no resistor](https://raw.githubusercontent.com/tandersn/cxadc-hw-mod/main/X_Pictures/LowPassFilter/cut_cable_slxp-13%2B.png)

