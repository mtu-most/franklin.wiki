- **How do I know which pins are used on my board?**  
If you don't use a board for which an ini file is available in the calibrate directory, you need to find the electronic schematics.  On those, you can find which pins of the AVR microcontroller are connected to each piece of hardware.  It almost certainly uses Atmel's naming scheme of a port and bit, not Arduino's scheme of digital pins.  Write down the ports and bits of all the components (for example, A3 or D7) and look at pins_arduino.h for your board (most likely /usr/share/arduino/hardware/*/variants/*/pins_arduino.h; the values of the *s depend on the board).  There is a schematic in there linking those port+pin codes to Arduino pins.  Franklin needs the Arduino pins.

- **Even after calibrating, the extruder does not move in a straight line**
Most likely you have your max v in the top section of the settings set to Infinity.  It is acceptable for this to be so high that it cannot be reached (due to motor limits), but if the difference is too large, there will be problems.  Infinity is much too large.

- **Motors only move in one direction**
If you enable limit switches without having them plugged in, they look like they are triggered and the motor will refuse to move in that direction.  Disable the pins where no switch is connected by unchecking the valid box.

- **My problem is not in this list**
Please open an issue in [the tracker](https://github.com/mtu-most/franklin/issues) 