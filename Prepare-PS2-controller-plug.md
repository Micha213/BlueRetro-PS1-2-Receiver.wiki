### Removing the plug:

The plug from the controller must be removed from the housing. The easiest method I found: you clamp the housing on the long side in a vise. You have to exert some pressure on the housing. Then you push the plug back and forth at 90° to the clamping direction. The retaining lugs should detach easily and you can remove the plug without damaging it.

![](https://github.com/Micha213/BlueRetro-PS1-2-Receiver/blob/main/Images%20for%20wiki/Prepare%20PS2%20controller%20plug/p01.jpg)
![](https://github.com/Micha213/BlueRetro-PS1-2-Receiver/blob/main/Images%20for%20wiki/Prepare%20PS2%20controller%20plug/p02.jpg)
![](https://github.com/Micha213/BlueRetro-PS1-2-Receiver/blob/main/Images%20for%20wiki/Prepare%20PS2%20controller%20plug/p03.jpg)
![](https://github.com/Micha213/BlueRetro-PS1-2-Receiver/blob/main/Images%20for%20wiki/Prepare%20PS2%20controller%20plug/p04.jpg)

***


### New wire for power:

If you look closely at the stripped individual wires on the plug, you will see that they are very thin. Only the wires for GND (and Shield) are a lot thicker.
The diameter of the wire is sufficient to supply the controller with power. However, the ESP32 consumes much more power and the wire is too thin for that. It is highly recommended to replace the wire!

![](https://github.com/Micha213/BlueRetro-PS1-2-Receiver/blob/main/Images%20for%20wiki/Prepare%20PS2%20controller%20plug/p05.jpg)
![](https://github.com/Micha213/BlueRetro-PS1-2-Receiver/blob/main/Images%20for%20wiki/Prepare%20PS2%20controller%20plug/p06.png)

In order to solder a new wire to the power pin (8V), you should remove the pin. To do this, first remove the plastic bar that holds the pins in place. You can carefully pry it up with a flat screwdriver.
**If your plug does not have such a plastic bar, see Type 2 plugs: *link***


![](https://github.com/Micha213/BlueRetro-PS1-2-Receiver/blob/main/Images%20for%20wiki/Prepare%20PS2%20controller%20plug/p07.jpg)
![](https://github.com/Micha213/BlueRetro-PS1-2-Receiver/blob/main/Images%20for%20wiki/Prepare%20PS2%20controller%20plug/p08.jpg)

Then the pin must be pulled out backwards. The easiest way for me was to fix the plug. Then pull on the wire at the back and at the same time push it from the front with a blunt object. It can be a bit difficult to remove the pin.
If the pin breaks off, you still have a spare pin at 3.6V, as we don't need it.

![](https://github.com/Micha213/BlueRetro-PS1-2-Receiver/blob/main/Images%20for%20wiki/Prepare%20PS2%20controller%20plug/p09.jpg)
![](https://github.com/Micha213/BlueRetro-PS1-2-Receiver/blob/main/Images%20for%20wiki/Prepare%20PS2%20controller%20plug/p10.jpg)

When the pin is out, the hardest thing is done. Now remove the old wire, solder on a 6-8cm long piece of new wire, reinsert the pin and reattach the plastic strip.

![](https://github.com/Micha213/BlueRetro-PS1-2-Receiver/blob/main/Images%20for%20wiki/Prepare%20PS2%20controller%20plug/p11.jpg)
![](https://github.com/Micha213/BlueRetro-PS1-2-Receiver/blob/main/Images%20for%20wiki/Prepare%20PS2%20controller%20plug/p12.jpg)

The wire only has to be exchanged for the 8V power pin. The wires for GND + Shield (also GND) are thick enough and the thin wires are not a problem for the data lines.
A cable cross-section of 0.14 mm² should be sufficient for the new cable.


### Type 2 plug:

There are different variants of the plug. If your plug doesn't have a plastic bar like this, pulling the pin out is a little more difficult since you have no way of releasing the latch. The pin therefore sits a lot tighter.

![](https://github.com/Micha213/BlueRetro-PS1-2-Receiver/blob/main/Images%20for%20wiki/3d%20printed%20case/plug.jpg)

I pulled the pin out by placing a small flat head screwdriver on the back of the pin and then edging it up. Pulled the cable at the same time. It takes a lot of force and the plastic will bend. That's not too bad, just press it down again afterwards.

![](https://github.com/Micha213/BlueRetro-PS1-2-Receiver/blob/main/Images%20for%20wiki/Prepare%20PS2%20controller%20plug/t1.jpg)
![](https://github.com/Micha213/BlueRetro-PS1-2-Receiver/blob/main/Images%20for%20wiki/Prepare%20PS2%20controller%20plug/t2.jpg)
![](https://github.com/Micha213/BlueRetro-PS1-2-Receiver/blob/main/Images%20for%20wiki/Prepare%20PS2%20controller%20plug/t3.jpg)
