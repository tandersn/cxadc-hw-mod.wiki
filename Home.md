# Welcome to the cxadc-hw-mod wiki!

The reason for HW modification is because we are using the devices for something other than the intentions they were designed for. 

The CX card was designed to capture CVBS signals, so probably somewhere around 8mhz max frequency expectations, and the input filtering is designed around that. That's a fine frequency for VHS, but it is way too low for laserdisc, and possibly for some other tape formats (like SVHS).

The pre assembled amplifier boards like the opa657 and ad8367 i have been using, it isn't 100% clear what they are assembled for and used for, i think maybe SDR application? If so, then they are designed to work optimally at much higher frequencies than the RF we are capturing.

The information below, is just what i've done, found, discovered, thus far. I make no claim that it is perfection, and actually, welcome and encourage others to take what has been found here, and perform your own experiments. Do your own modifications and tweaks, to move the progress forward. I probably have done _something_ wrong or sub-optimal. 😄 

One issue here, is that some of the parts, the cost of shipping is high, but is the same for a large number of parts. It would make economical sense, if someone were to buy in quantity, assemble, and sell fully made kits. The crystals and low pass filters fall into this category. At around $1 for the crystal, and $14 for the filter, it's pretty inexpensive.  The shipping (USA to USA) is like $8 for the crystals and $12 for the filter!

### A note about filtering:

At a certain point, things start to be subjective and relative to personal preference. I've seen this echoed in the community, some people prefer a sharp image, which tends to show the noise a little more (which results in a slightly lower ld-analyse SNR), and some people prefer a softer image with less noise (which results in a higher ld-analyse SNR). The placement of the components in the filter setup can change the result, i will document both ways, where i can. **NOTE** the soft/sharp filtering configuration is different per card + amp set up, and some cases, even OPPOSITE of each other. 

## The PCIe CX Card
The reason this is all based around the PCIe CX cards, is because they are all relatively the same schematically, and they are readily available to purchase new from various places. The PCI cards, have too much variation to adequately instruct everyone on how to modify it. 

***

## AD8367 RMS Setup: Probably the most convenient and economical setup: "That'll do pig, that'll do..."  (or if you're younger: "That'll do donkey, that'll do...")
* [AD8367-RMS-Setup](https://github.com/tandersn/cxadc-hw-mod/wiki/AD8367-RMS-Setup:)
***



I'd note that the vectorscope readout fromm ggv1069 color bars comes closer to the right level with the sharper filter setup, and this is also the setup i personally prefer:
![my ia vectorscope](https://github.com/tandersn/cxadc-hw-mod/blob/main/X_Pictures/myia_vectorscope.PNG?raw=true)

Here are a few comparison shots (same decode and ld-analyse settings):
* https://imgsli.com/MTA1MDMw
* https://imgsli.com/MTA1MDMy
* https://imgsli.com/MTA1MDMz

All my shots in the above links are from the capture i uploaded to IA: https://archive.org/details/4300-d-rf-tap-100-in-out-100it-opa-657-13lpf-grn-54c-2-8x-54-bi-50t-dxvx-2-fan-5  using opa657 amplifier, sxlp-13+ low pass filter, and the gain changing capture script. 


(for historical reference, this older document is provided: https://github.com/tandersn/cxadc-hw-mod/blob/main/The_Historical_Documents/CX_(cxadc)_card_notes.pdf) 
