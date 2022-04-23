# Prepare PS2 controller connector:

### Removing the plug:

The plug from the controller must be removed from the housing. The easiest method I found: you clamp the housing on the long side in a vise. You have to exert some pressure on the housing. Then you push the plug back and forth at 90° to the clamping direction. The retaining lugs should detach easily and you can remove the plug without damaging it.

### New wire for power:

If you look closely at the stripped individual wires on the plug, you will see that they are very thin. Only the wires for GND (and Shield) are a lot thicker.
The diameter of the wire is sufficient to supply the controller with power. However, the ESP32 consumes much more power and the wire is too thin for that. It is highly recommended to replace the wire!

In order to solder a new wire to the power pin (8V), you should remove the pin. To do this, first remove the plastic bar that holds the pins in place. You can carefully pry it up with a flat screwdriver.

Then the pin must be pulled out backwards. The easiest way for me was to fix the plug. Then pull on the wire at the back and at the same time push it from the front with a blunt object. It can be a bit difficult to remove the pin.
If the pin breaks off, you still have a spare pin at 3.6V, as we don't need it.

When the pin is out, the hardest thing is done. Now remove the old wire, solder on a 6-8cm long piece of new wire, reinsert the pin and reattach the plastic strip.

The wire only has to be exchanged for the 8V power pin. The wires for GND + Shield (also GND) are thick enough and the thin wires are not a problem for the data lines.
The new wire should have a diameter of ??? be enough.
