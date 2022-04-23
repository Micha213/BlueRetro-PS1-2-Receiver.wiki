### SOICbite:

For this project I chose the SOICbite as the programming interface. It saves a lot of space and I really like the idea.

To use these you need a SOIC8 test clip. These can be found very cheaply on ebay, aliexpress and co.
Unfortunately the clip cannot be used as is as the clip does not close far enough to make contact. Therefore, the clip has to be processed a bit by grinding away some plastic on the inside. More information can be found here: *link*

### Alternative with wires:

If you don't want to buy a SOIC8 test clip, you can also temporarily solder four Dupont cables to the contacts (VIN, RXD, TXD and GND) for programming.



### ESP32 flash mode:

The board does not have an auto program circuit like some ESP32 dev boards have. You therefore have to trigger the programming mode of the ESP32 yourself with the two buttons.
To do this, connect the board to the USB to UART converter and connect it to the PC. When the board has power, press and hold the BOOT button and then press the EN button once to reset the ESP32. Keep the BOOT button pressed for 2-3 seconds after the reset before releasing it. The ESP32 is now in programming mode and can be flashed.
The two buttons for Reset (EN) and BOOT (IO0) are also connected on the other side of the SOICbite interface. You can also operate them externally or even connect them externally to an auto program circuit.

For more information on flashing the firmware please see the BlueRetro page: *link*
