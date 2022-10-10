# Welcome to the cxadc-hw-mod wiki!

The reason for HW modification is because we are using the devices for something other than the intentions they were designed for. 

The CX card was designed to capture CVBS signals, so probably somewhere around 8mhz max frequency expectations, and the input filtering is designed around that. That's a fine frequency for VHS, but it is way too low for laserdisc, and possibly for some other tape formats (like SVHS).

The pre assembled amplifier boards like the opa657 and ad8367 i have been using, it isn't 100% clear what they are assembled for and used for, i think maybe SDR application? If so, then they are designed to work optimally at much higher frequencies than the RF we are capturing.

The information below, is just what i've done, found, discovered, thus far. I make no claim that it is perfection, and actually, welcome and encourage others to take what has been found here, and perform your own experiments. Do your own modifications and tweaks, to move the progress forward. I probably have done _something_ wrong or sub-optimal. 😄 

One issue here, is that some of the parts, the cost of shipping is high, but is the same for a large number of parts. It would make economical sense, if someone were to buy in quantity, assemble, and sell fully made kits. The crystals and low pass filters fall into this category. At around $1 for the crystal, and $14 for the filter, it's pretty inexpensive.  The shipping (USA to USA) is like $8 for the crystals and $12 for the filter!

### A note about filtering:

At a certain point, things start to be subjective and relative to personal preference. I've seen this echoed in the community, some people prefer a sharp image, which tends to show the noise a little more (which results in a slightly lower ld-analyse SNR), and some people prefer a softer image that masks the noise(which results in a higher ld-analyse SNR). The placement of the components in the filter setup can change the result, i will document both ways, where i can. **NOTE** the soft/sharp filtering configuration is different per card + amp set up, and some cases, even OPPOSITE of each other. 

## The PCIe CX Card
The reason this is all based around the PCIe CX cards, is because they are all relatively the same schematically, and they are readily available to purchase new from various places. The PCI cards, have too much variation to adequately instruct everyone on how to modify it. 


## AD8367 RMS Setup: Probably the most convenient and economical setup: "That'll do pig, that'll do..."  (or if you're younger: "That'll do donkey...")

* CARD:    White PCIe CX23883 card (pic to identify: https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/cxcard4ad8367/stockCXwhite.jpg)
* AMP:     RMS mode configured AD8367 board (pic to identify: https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/ad8367_RMS/stockAD8367_RMS%20.jpg)
* FILTER:  Mini Circuits SXLP-13+
* CRYSTAL: 40MHz - ABRACON ABLS2-40.000MHZ-D4YF-T 18pF 30ppm HC-49/US 
* POWER:   3x AAA battery holder with switch: https://www.amazon.com/LUORNG-Battery-Holder-Switch-Cover/dp/B09MLRNC6N
* MISC:    resistors, capacitors, small project box, SMA/BNC/RCA adapters and connectors, small zip ties, double sided foam tape

With this setup, and the mods detailed in the pages to the right, i've achieved very good results. 

### The pros of this setup, and the reasons i put it first are:
* 5v single supply voltage (easy power configuration)
* RMS mode means easy capture of CAV discs (no need to use cxlvlcavdd script or 16 bit)
* overall, less expensive than opa657 setup.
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
* Mod card for BNC (optional): https://github.com/tandersn/cxadc-hw-mod/wiki/CX-CARD:--Replace-RCA-jack-with-BNC-jack
* Mod AD8367 RMS board: https://github.com/tandersn/cxadc-hw-mod/wiki/AD8367:-RMS-amp-board-modification
* Assemble SXLP13+ LPF: https://github.com/tandersn/cxadc-hw-mod/wiki/Low-Pass-Filter-for-AD8367-set-up

***



I'd note that the vectorscope readout fromm ggv1069 color bars comes closer to the right level with the sharper filter setup, and this is also the setup i personally prefer:
![my ia vectorscope](https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/myia_vectorscope.PNG?raw=true)

Here are a few comparison shots (same decode and ld-analyse settings):
* https://imgsli.com/MTA1MDMw
* https://imgsli.com/MTA1MDMy
* https://imgsli.com/MTA1MDMz

All my shots in the above links are from the capture i uploaded to IA: https://archive.org/details/4300-d-rf-tap-100-in-out-100it-opa-657-13lpf-grn-54c-2-8x-54-bi-50t-dxvx-2-fan-5  using opa657 amplifier, sxlp-13+ low pass filter, and the gain changing capture script. 


(for historical reference, this older document is provided: https://github.com/tandersn/cxadc-hw-mod/blob/main/The_Historical_Documents/CX_(cxadc)_card_notes.pdf) 
