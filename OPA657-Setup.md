(UNDER CONSTRUCTION)


* CARD:    White PCIe CX23883 card (pic to identify: https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/cxcard4ad8367/stockCXwhite.jpg)
* AMP:     OPA657 with manual gain adjusted (pic to identify: https://raw.githubusercontent.com/tandersn/cxadc-hw-mod/main/X_Pictures/opa657/th-532925870.jpg)
* FILTER:  Mini Circuits SXLP-13+ (or BLP-10.7+)
* CRYSTAL: 40MHz - ABRACON ABLS2-40.000MHZ-D4YF-T 18pF 30ppm HC-49/US 
* POWER: The OPA657 needs a split power supply. There are few options, and the easy option is a bit more clumsy, and the more robust option is more work. I recommend the more robust option.
  * Two 3x AAA battery holder with switch: https://raw.githubusercontent.com/tandersn/cxadc-hw-mod/main/X_Pictures/opa657/3aa.jpg  (get a 4xAA if you want to use rechargeable batteries, as they are lower voltage)
  * One 6x AAA battery holder:  https://raw.githubusercontent.com/tandersn/cxadc-hw-mod/main/X_Pictures/opa657/6aa.jpg (get an 8xAA if you want to use rechargeable batteries, as they are lower voltage)
* MISC:    resistors, capacitors, small project box, SMA/BNC/RCA adapters and connectors, small zip ties, double sided foam tape

## With this setup, and the mods detailed in the pages to the right, i've achieved very good results. PLEASE READ through all the pages before starting, as some of the _optional_ mods negate some of the steps of other mods. For example: Doing the direct wire mod negates the need to remove / replace SMD components on the cx card.

### The pros of this setup, and the reasons i put it first are:
* Highly tunable
* Works better in 50ohm standard impedance values

### The cons are:
* Complex setup requiring split power source
* Requires special procedure and capture script `cxlvlcavdd` for capturing CAV disks https://github.com/happycube/cxadc-linux3/blob/master/utils/README.md
* More sensitive to battery charge state than AD8367
* Not enough empty component places on the board, so we have to create one extra. 
* The difference for sharp/soft is "with or without" a series 50 ohm resistor. So you either have to decide ahead of time what you want, or make an extra external 50ohm series resistor component. 

As mentioned earlier, using OPA657 with CAV discs requires using the cxlvlcavdd script in the cxadc utils folder:
![readout](https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/cxcard4opa657/cxlvlcavdd.png)
Above is most of a capture of ggv1069 test disc, using the cxlvlcavdd script that turns down the gain as the capture is being done.

The following captures show the difference in SNR between the two filter setups: soft and sharp.

### CX CARD OPA657 setup with Softer Filter Setup (similar to the DdD) will get you an SNR readout like this:
![softer filter](https://raw.githubusercontent.com/tandersn/cxadc-hw-mod/main/X_Pictures/cxcard4opa657/opa657soft.png)

### CX CARD OPA657 setup with Sharper Filter Setup will get you an SNR readout a little lower, like this:
![sharper filter](https://raw.githubusercontent.com/tandersn/cxadc-hw-mod/main/X_Pictures/cxcard4opa657/opa657sharp.png)

### Directions for this mod:
* Mod card input components: https://github.com/tandersn/cxadc-hw-mod/wiki/CX-CARD:-Modify-PCIe-CX-card-to-work-with-OPA657
* Mod card for BNC (optional but recommended): https://github.com/tandersn/cxadc-hw-mod/wiki/CX-CARD:--Replace-RCA-jack-with-BNC-jack
* > Mod card for direct wire (optional but recommended): https://github.com/tandersn/cxadc-hw-mod/wiki/CX-CARD:-Direct-Tap-Mod
* Mod OPA657 board: https://github.com/tandersn/cxadc-hw-mod/wiki/OPA657%20Amp-board-modification
* Assemble SXLP13+ LPF: https://github.com/tandersn/cxadc-hw-mod/wiki/Low-Pass-Filter-for-OPA657-set-up  

## Arranging the components:
Unlike the AD8367 setup, in the OPA657 setup, the difference between soft and sharp filter setup is whether there is a 50ohm resistor present after the filter or not. I chose to make use a removable 50ohm series resistor. 

### CX CARD OPA657 RMS setup with Sharper Filter Setup:
AMP --> Filter --> CX Card
![res fil](https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/LowPassFilter/setup_opa657_res.jpg)

### CX CARD OPA657 RMS setup with Softer Filter Setup:
AMP --> Filter --> Resistor --> CX Card
![fil res](https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/LowPassFilter/setup_opa657_nores.jpg)

### NOTE: The "filter / resistor" placement combination with regard to sharp / soft is opposite for AD8367 setup when compared to OPA657 setup. 

