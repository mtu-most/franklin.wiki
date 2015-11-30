Open a browser and navigate to https://localhost:8000/admin .  If that doesn't load, your installation is broken.

If there are any printers connected to your USB ports, they should show up as /dev/ttyUSB* for ftdi chips such as the Melzi, and as /dev/ttyACM* for clones such as the Arduino.  Click on the one that is your printer, then select your hardware and click the upload button.  (Note that you may need to wait for the autodetect process to time out before the upload button works.)  If your hardware does not automatically reset when a connection is made (for example, you have opened that jumper on your Melzi controller), you need to press the reset button on the controller and let it go when you click the upload button.  You may need to try a few times before you get the timing right.

When the upload is successful, the printer is automatically detected (you do not need to press the detect button) and a screen with settings is shown.

The first thing you should do is name your printer profile.  Profiles are an easy way to switch between settings.  At first, you will only want to create one profile and give it the name you like for your printer.  Type the name after the "Save (as)" button, than click that button.  When you want to save changes, you can also click the button without entering a name; in that case it will save over the current profile name.

If you have an ini file for your controller, upload it.  It will set all the pins to their correct values.  If you have an ini file from a similar printer, upload that.  It will copy the configuration so you can work from there.

You can right click on the export link and save it to disk so you have a copy of the profile to restore if your settings are somehow lost.

# General interface notes
Most settings are in tables.  For every table, some information on the meaning of fields is shown when hovering the pointer over the title of the column.

Most settings are numbers.  Every number has an entry to enter a new value.  Next to the entry is the current value.  When the current value is changed by any browser connected to the server, it will automatically update in all others as well.  The target angle is local to the browser and not shared with other browsers.

There are several ways to change the value of a numerical setting:
* Entering a number and pressing enter sets the value to that number.
* If no number is entered, 0 is used.
* If an invalid number is entered, NaN is used.  This is a valid value for some fields (for example, a temperature of NaN means ''never turn the heater on'' and a park position of NaN means ''don't move over this axis''.
* Several settings allow a value of Infinity, which is written like that (including the capital).
* If a number is prefixed with a + sign, the value is added to the current value.
* To subtract, prefix the + sign to a negative number, as in +-30.
* Pressing up or down arrows will change the value by 1.  I.e. it is equivalent to using +1 and +-1.
* Pressing page up or page down will similarly change the value by 10.
* Holding shift while pressing those keys will change the value by .1 for arrows and 1 for page up and page down.
* Changing the value of an entry in a red bar is equivalent to changing the value of all the above fields in turn.
* When changing a value (as opposed to setting it) in a red bar, every value is changed relative to its old value, preserving differences.

# Explanation of the settings
* Timeout: after this time, the printer will shut down.  Set to 0 to disable the timeout.
* After print park/sleep/cool: go to park position, sleep the motors and/or disable heaters when successfully finishing a job.
* Max Probe Distance: When probing, use approximately this distance between probe points.  (More precisely: it makes a grid of the fewest possible cells while ensuring that the cell size is no larger than this distance.)
* Probe Safe Retract Distance: When probing, retract this distance from the surface before moving to the next point.
* SPI setup: Set up the SPI SS pin and enter the bits to send over SPI.  They are sent when this value is changed, including when the profile is loaded at startup.  The format is a semicolon separated list of packets.  Each packet starts with the number of bits, followed by a colon, and then the data to be sent, as hexadecimal bytes.  If the number of bits is not a multiple of 8, the least significant bits of the last byte are not sent.  All bytes are sent with the most significant bit first.
* Printer Type: The geometry of the machine.
* Temps: Number of controlled temperatures.  Normally, this is the number of extruders, plus one if you have a heated bed.  A temp control can also be used to measure analog inputs other than temperature.
* Gpios: Number of general purpose input or output pins.  If you have a fan that you don't want to use as an extruder cooler, a spindle, or any other pin you want to measure or control, make it a Gpio.
* Temp Scale Minimum/Maximum: The vertical range of the temperature graph.
* Max Deviation: Moves cut corners by this much to avoid slowdowns while limiting acceleration.
* Max v: Maximum speed that is attempted for the tool movement.
* Number of Axes: Number of axes in this space.  For the Position, this will be 3 (and can only be set for Cartesian robots).  For the others, set to the number of motors in that space.  Followers are motors that copy the moves of another motor (for use when you move a gantry with two motors, for example).
* Axes Name: Name your axes x, y, z and e (or E0, E1).
* Axes Park pos: position of the tool when requested to park.
* Axes Park Order: If these numbers are different, some axes park first, then others.  For example, it may first park z to take it up, then x and y to take it to the side.
* Axes Min/Max: Limits on the position of the tool.  For delta printers, you probably want to use delta limits and set the x and y values to Infinity.
* Motor Coupling: Motor steps (including microsteps) to move a motor for 1 mm of carriage movement.
* Motor Switch Position: Position of this motor when it engages the limit switch.  This is calibrated later, so set it to 0.
* Motor Home Order: Similar to Axis Park Order, which motor homes first.
* Motor Limit v/a: Limits on the speed and acceleration of a carriage.  If a request is made to exceed these limits, it will not go as fast as requested.
* Delta min/max distance: Limit the distance that the tool is allowed to be from any of the carriages.  Normally this is 0 (for allowing vertical rods) and Infinity (for allowing horizontal rods; it is automatically clipped to the rod length).
* Delta Rod Length: measure this accurately and use tie rods of as equal length as possible on every apex.  The number here is the distance between the pivot points.
* Delta Radius: Horizontal distance between the pivot points of the tie rod when the tool is in the center.  Guess this; it is calibrated later.
* Delta Angle: If this is 0, the third motor is at the back wall.  If the printer is physically rotated, use this to rotate the coordinate system to match the setup.  During setup, this can also be used to rotate the coordinate system of the printer so it is easier to position the nozzle properly.  Note that when changing this, the tool will move to the new position, but it will not move in a straight line, so lift it from the platform before making the change.
* Extruder Offset x/y/z: These values are added to the tool coordinate when the extruder is used.  For the first extruder, these are normally 0.
* Temp Name: Name for the temperature control.
* Temp Fan temp: the temperature at which the fan will be enabled.
* R0, R1: Resistors in the controller board.  R1 is 4.7 for Ramps and 10 for Melzi.  R1 is normally Infinity.
* Rc, Tc, β: Calibration values from the thermistor.  Tc is normally 20.  Rc is the number that it is called. (For example, a 100k thermistor has a Rc of 100, meaning its resistance at Tc is 100 Ω.)  β is given in the thermistor datasheet.  It is normally around 4000.
* Gpio Name: Name for the GPIO control.
* Gpio Reset State: The state the Gpio is in at reset.  If this is On or Off, it is an output; if it is Input or Disabled, it is an input (with pull up, if set to input).  There are checkboxes for all Gpios in the interface; outputs can be switched, inputs reflect the current state of the pin.
* Gpio Power: If enabled as output, Gpios are pulsed to reduce the time they are on.  Set to 100% to disable this feature.  Note that the pulse frequency is low and unstable.  This is usable for fans and heaters, not so much for lights.
* Gpio Fan and Spindle: Zero or one checkboxes can be selected in each column.  If a checkbox is selected, that pin is used for the respective control when requested from g-code.
* LED pin: Pin on which a heart beat signal will be visible.  Set to invalid for no heart beat.
* Stop pin: Emergency stop.  If active, no moves are possible.  Internally this works similar to a limit switch.
* Probe pin: Pin to which the probe sensor is attached, if any.
* SPI SS pin: Slave Select pin for SPI control.  If this is set to valid, the other SPI pins are automatically set to output and SPI setup signals are sent.
* Motor Step, Dir, Enable pins: Motor control signals.  Note that enable is normally active low, meaning that the ''inverted'' switch needs to be set.
* Motor Min/Max limit pins: Limit switch connections.  Make sure to set limit switches that are not connected to invalid.
* Temp Heater pin: MOSFET that controls the heater.
* Temp Fan pin: MOSFET that controls the fan that cools the temp.
* Temp Thermistor pin: Analog pin that reads the temperature.
* Gpio Pin: The pin that is controlled.

The remainder of the interface is the regular (non setup) interface, for convenience while calibrating.