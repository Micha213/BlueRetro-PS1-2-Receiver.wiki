### No power on the PS2:

I've had feedback twice from people where the BlueRetro receiver doesn't work on the PS2 (slim). The receiver is not getting any power.
The BlueRetro PS1/2 receiver is powered via the 8V line of the controller port. The 8V line is normally used for the controller rumble motors and is protected with a fuse. If the receiver does not get power, this fuse may have blown.
This can be easily tested by checking whether the rumble works with a cable controller. Or just measure it with a multimeter.
There are many fuse diagrams for all PS2 motherboard versions on the internet. Find a suitable diagram, check the fuse and try to replace it.

### PS1 random button presses:

A few users are reporting a fairly rare problem with random button presses on some PU-18 boards. The issue can be read in detail here:

https://github.com/darthcloud/BlueRetro/issues/102

I'm not sure if it's a specific revision of the PU-18 motherboard or a revision of the CPU. The main problem is probably disturbances in the 8V power line.
However, the problem seems to be quite rare. For most users with a PU-18 board, the receiver works without any problems. I myself also use a PU-18 board with ps1digital + xStation without any problems.
You can try if a 220uF capacitor directly on the 8V line of the controller port helps. Otherwise there is currently only the possibility to use another PU-18 mainboard.