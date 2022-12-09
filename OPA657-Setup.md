
* CARD:    White PCIe CX23883 card (pic to identify: https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/cxcard4ad8367/stockCXwhite.jpg)
* AMP:     OPA657 with manual gain adjusted (pic to identify: https://raw.githubusercontent.com/tandersn/cxadc-hw-mod/main/X_Pictures/opa657/th-532925870.jpg)
* FILTER:  Mini Circuits SXLP-13+ (or BLP-10.7+)
* CRYSTAL: 40MHz - ABRACON ABLS2-40.000MHZ-D4YF-T 18pF 30ppm HC-49/US 
* POWER:   
  * 3x AAA battery holder with switch: https://www.amazon.com/LUORNG-Battery-Holder-Switch-Cover/dp/B09MLRNC6N
* MISC:    resistors, capacitors, small project box, SMA/BNC/RCA adapters and connectors, small zip ties, double sided foam tape

## With this setup, and the mods detailed in the pages to the right, i've achieved very good results. PLEASE READ through all the pages before starting, as some of the _optional_ mods negate some of the steps of other mods. For example: Doing the direct wire mod negates the need to remove / replace SMD components on the cx card.

### The pros of this setup, and the reasons i put it first are:
* 5v single supply voltage (easy power configuration)
* RMS mode means easy capture of CAV discs (no need to use cxlvlcavdd script or 16 bit)
* overall, less expensive and less complex than opa657 setup.
### The cons are:
* The RMS version of the AD8367 board seems very fragile and is damaged easily
* The 200 ohm load requirement of the AD8367 amps mean you have to buy non-standard resistors (~165-170), or use them in 2 in parallel 
* The AD8367 has a "self centering" function built in, it doesn't seem to work quite right with laserdisc RF, so this is why the output capacitor is required. In the essence of "less is more", i'd rather have less overall components in the chain.


The last two bullets apply to ALL AD8367 boards. 

As mentioned earlier, the RMS board handles CAV discs nicely:
![RMS readout](https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/readouts/2x330RMS_lvl8_audacity.PNG?raw=true)
(that's an entire capture of ggv1069 test disc)

Both of the following captures were done with the same exact hardware, just with the components in different orders (soft and sharp). 

### CX CARD AD8367 RMS setup with Softer Filter Setup (similar to the DdD) will get you an SNR readout like this:
![softer filter](https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/softer_filter.PNG?raw=true)

### CX CARD AD8367 RMS setup with Sharper Filter Setup will get you an SNR readout a little lower, like this:
![sharper filter](https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/sharper_filter.PNG?raw=true)

### Directions for this mod:
* Mod card input components: https://github.com/tandersn/cxadc-hw-mod/wiki/CX-CARD:-Modify-PCIe-CX-card-to-work-with-AD8367-(RMS-or-otherwise)
* Mod card for BNC (optional but recommended): https://github.com/tandersn/cxadc-hw-mod/wiki/CX-CARD:--Replace-RCA-jack-with-BNC-jack
* > Mod card for direct wire (optional but recommended): https://github.com/tandersn/cxadc-hw-mod/wiki/CX-CARD:-Direct-Tap-Mod
* Mod AD8367 RMS board: https://github.com/tandersn/cxadc-hw-mod/wiki/AD8367:-RMS-amp-board-modification
* Assemble SXLP13+ LPF: https://github.com/tandersn/cxadc-hw-mod/wiki/Low-Pass-Filter-for-AD8367-set-up

## Arranging the components:
### CX CARD AD8367 RMS setup with Softer Filter Setup:
AMP --> Resistor --> Filter --> CX Card
![res fil](https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/LowPassFilter/setup_ad8367_res_fil.jpg?raw=true)

### CX CARD AD8367 RMS setup with Sharper Filter Setup:
AMP --> Filter --> Resistor --> CX Card
![fil res](https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/LowPassFilter/setup_ad8367_fil_res.jpg?raw=true)

### NOTE: The "filter / resistor" placement combination with regard to sharp / soft is opposite for AD8367 setup when compared to OPA657 setup. 

## Experimental: AD8367 super sharp setup

