You have two options to order the PCB. As an unpopulated PCB or as a partially populated PCB.

The unpopulated PCB is the cheapest option. For this (of course) all components have to be assembled by yourself. On the board I use 0805 as well as 0603 components. The 0603 components are already very small, but should still be easy to solder by hand.

I also prepared the board so that it can be partially assembled by JLCPCB. This saves you having to solder the small SMD parts. Then only the ESP32, two THT 3mm LEDs, a THT button and a SMD button have to be soldered.
The service is not that expensive either.


***

### Order unpopulated circuit board:

The circuit board can of course be ordered from the manufacturer of your choice. In this example I use JLCPCB.

Download the “Gerber_PCB_BlueRetro vXXX.zip” file from the “Gerber” folder.

*Image 1*

Go to JLCPCB and upload the Gerber file.
Most settings can be left as they are. But make sure that the PCB thickness is 1.6mm!
At the bottom under “Remove Order Number” click on “specify a location”. This tells us where JLCPCB should place its order number (on the back of the front panel). This way you make sure that it doesn't accidentally end up on the front of the front panel.
You can choose the color of the PCB. I recommend black.
Click on “add to cart” and complete the order.

![](https://github.com/Micha213/BlueRetro-PS1-2-Receiver/blob/main/Images%20for%20wiki/How%20to%20order%20PCB/pcb1.png)


***


### Order board with partial assembly:

I modified the board according to JLCPCB's specifications for the assembly service. The three tooling holes at the corners of the board are intended for this.

![](https://github.com/Micha213/BlueRetro-PS1-2-Receiver/blob/main/Images%20for%20wiki/How%20to%20order%20PCB/holes.png)

In the "Gerber" folder you will find the actual Gerber file "Gerber_PCB_BlueRetro vXXX.zip" as well as the two files "BOM_PCB_BlueRetro vXXX.csv" and "PickAndPlace_PCB_BlueRetro vXXX.csv". Download all three files.

*Picture 2*

Go to JLCPCB and upload the Gerber file.
Most settings can be left as they are. But make sure that the PCB thickness is 1.6mm!
At the bottom under “Remove Order Number” click on “specify a location”. This tells us where JLCPCB should place its order number (on the back of the front panel). This way you make sure that it doesn't accidentally end up on the front of the front panel.
You can choose the color of the PCB. I recommend black.

![](https://github.com/Micha213/BlueRetro-PS1-2-Receiver/blob/main/Images%20for%20wiki/How%20to%20order%20PCB/pcb1.png)

Next, click the switch below under the item "SMT Assembly" to activate it. Now you choose that the top should be equipped.
Important: under “Tooling holes” mark “Added by Customer”. This tells JLCPCB that the tooling holes are already on the PCB and no new ones will be drilled. (We don't want any in the front panel).

![](https://github.com/Micha213/BlueRetro-PS1-2-Receiver/blob/main/Images%20for%20wiki/How%20to%20order%20PCB/pcb2.png)

On the next page, upload the BOM and PickAndPlace files.

![](https://github.com/Micha213/BlueRetro-PS1-2-Receiver/blob/main/Images%20for%20wiki/How%20to%20order%20PCB/pcb3.png)

Now you can see the list of components to be assembled. Make sure that all components with C (capacitor), R (resistor) and U (voltage converter) are selected. The rest of the items in the list are just the solder pads and the programming interface.
You should also make sure that all components are listed as "Basic". If they are listed as "Extended", the assembly will be more expensive. If this is the case, you can click on the small magnifying glass and look for a suitable “Basic” component. Make sure that the value and footprint match the old one.

![](https://github.com/Micha213/BlueRetro-PS1-2-Receiver/blob/main/Images%20for%20wiki/How%20to%20order%20PCB/pcb4.png)

On the last page, a picture of the circuit board is shown again. Check once again whether all components are seated correctly. If everything fits, you can click “add to shopping cart” and complete the order.

![](https://github.com/Micha213/BlueRetro-PS1-2-Receiver/blob/main/Images%20for%20wiki/How%20to%20order%20PCB/pcb5.png)