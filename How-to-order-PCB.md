You have two options to order the PCB. An unpopulated PCB or a partially populated PCB.

The unpopulated PCB is the cheapest option. For this (of course) all components have to be assembled by yourself. On the board I use 0805 as well as 0603 components. The 0603 components are already very small, but should still be easy to solder manually.

I also prepared the board so that it can be partially assembled by JLCPCB. So you don't have to solder the small SMD parts. Only the ESP32, two THT 3mm LEDs, a THT button and a SMD button have to be soldered afterwards.
The service is not that expensive either.


***

### Order an unpopulated circuit board:

The circuit board can be ordered from the manufacturer of your choice. In the following example I use JLCPCB.

1. Download the “Gerber_PCB_BlueRetro vXXX.zip” file from the “Gerber” folder.
2. Go to [JLCPCB](https://www.jlcpcb.com) and upload the Gerber file.
3. Most settings can be left as they are. But make sure that the PCB thickness is 1.6mm!
4. Choose the color of the PCB. I recommend black.
5. Click on “specify a location” in the row “Remove Order Number”. This defines where JLCPCB should place its order number. The order number will then end up on the back of the front panel at the location marked "JLCJLCJLCJLC". So it could not accidently override the text on the front panel. 
6. Click on “add to cart” and complete the order.

![](https://github.com/Micha213/BlueRetro-PS1-2-Receiver/blob/main/Images%20for%20wiki/How%20to%20order%20PCB/pcb1.png)


***


### Order a board with partial assembly:

I modified the board according to JLCPCB's specifications for its assembly service. The three tooling holes at the corners of the board are intended for this.

![](https://github.com/Micha213/BlueRetro-PS1-2-Receiver/blob/main/Images%20for%20wiki/How%20to%20order%20PCB/holes.png)

In the "Gerber" folder you will find the actual Gerber file "Gerber_PCB_BlueRetro vXXX.zip" as well as the two files "BOM_PCB_BlueRetro vXXX.csv" and "PickAndPlace_PCB_BlueRetro vXXX.csv". Download all three files.

Follow step 1 to step 5 from above.

![](https://github.com/Micha213/BlueRetro-PS1-2-Receiver/blob/main/Images%20for%20wiki/How%20to%20order%20PCB/pcb1.png)

Now select the switch below in the row "SMT Assembly" to activate it and choose "Assemble top side".
**Important:** Mark “Added by Customer” in the row “Tooling holes”. This tells JLCPCB that the tooling holes are already on the PCB and no new one need to be drilled. (We don't want any in the front panel).

![](https://github.com/Micha213/BlueRetro-PS1-2-Receiver/blob/main/Images%20for%20wiki/How%20to%20order%20PCB/pcb2.png)

On the next page, upload the BOM and PickAndPlace files.

![](https://github.com/Micha213/BlueRetro-PS1-2-Receiver/blob/main/Images%20for%20wiki/How%20to%20order%20PCB/pcb3.png)

Now you can see the list of components which will be assembled. Make sure that all components with C (capacitor), R (resistor) and U (voltage converter) are selected. The rest of the items in the list are just the solder pads and the programming interface.
You should also make sure that all components are listed as "Basic". If they are listed as "Extended", the assembly will be more expensive. In this case, you can click on the small magnifying glass and look for a suitable “Basic” component. Make sure that the value and footprint match the original one.

![](https://github.com/Micha213/BlueRetro-PS1-2-Receiver/blob/main/Images%20for%20wiki/How%20to%20order%20PCB/pcb4.png)

On the last page, a picture of the circuit board is shown again. Check once again whether all components are seated correctly. If everything fits, you can click “add to shopping cart” and complete the order.

![](https://github.com/Micha213/BlueRetro-PS1-2-Receiver/blob/main/Images%20for%20wiki/How%20to%20order%20PCB/pcb5.png)