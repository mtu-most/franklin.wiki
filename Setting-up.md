Open a browser and navigate to https://localhost:8000?setup=1 .  If that doesn't load, your installation is broken.

If there are any printers connected to your USB ports, they should show up as /dev/ttyUSB* for ftdi chips such as the Melzi, and as /dev/ttyACM* for clones such as the Arduino.  Click on the one that is your printer, then select your hardware and click the upload button.  If your hardware does not automatically reset when a connection is made (for example, you have opened that jumper on your Melzi controller), you need to press the reset button on the controller and let it go when you click the upload button.  You may need to try a few times before you get the timing right.

When the upload is successful, the printer is automatically detected (you do not need to press the detect button) and a screen with settings is shown.

The first thing you should do is name your printer profile.  Profiles are an easy way to switch between settings.  At first, you will only want to create one profile and give it the name you like for your printer.  Type the name after the "Save (as)" button, than click that button.  When you want to save changes, you can also click the button without entering a name; in that case it will save over the current profile name.

If you have an ini file for your controller, upload it.  It will set all the pins to their correct values.  If you have an ini file from a similar printer, upload that.  It will copy the configuration so you can work from there.

# General interface notes
Most settings are in tables.  For every table, some information on the meaning of fields is shown when hovering the pointer over the title of the column.

Most settings are numbers.  Every number has an entry to enter a new value.  Next to the entry is the current value.  When the current value is changed by any browser connected to the server, it will automatically update in all others.  Note that the nozzle position does not update on move, but only when an action is performed with it.  The target position is local to the browser and not shared with other browsers.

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
* Timeout: after this time, the printer will shut down.  Note that recovery from shutdown is not working yet.  Set to 0 to disable the timeout.
* Max Probe Distance: When probing, use approximately this distance between probe points.
* Probe Safe Retract Distance: When probing, retract this distance from the surface before moving to the next point.
* ID of Bed Temp: If you have a heated bed, connect it to the first non-extruder temp.  Enter the value here.  If you don't have a heated bed, enter 255.
* Number of spaces.  Space 0 is the tool position.  Space 1 is the extruder(s).  Spaces higher than 1 cannot be controlled through G-code, but only from the API.  If you have no extruder, set this to 1.  Otherwise set it to 2.
* Temps: Number of controlled temperatures.  Normally, this is the number of extruders, plus one if you have a heated bed.
* Gpios: Number of general purpose output pins (inputs are only supported though the API).  If you have a fan that you don't want to use as an extruder cooler, make it a Gpio.  If you have a different output, create but don't use number 0, because that will be triggered by the Fan commands from G-code.
* Space Name: Choose a name for each space, such as "Position" and "Extruders".
* Space Type: The type of hardware.  For extruders, use "Cartesian"; the "Extruder" type is broken.
* Space Max Deviation: Moves cut corners by this much to avoid slowdowns while limiting acceleration.
* Cartesian Number of Axes: Number of axes in this space.  For space 0, this will be 3.  For space 1, the number of extruders.
* Delta min/max axis distance: Limit the distance that the tool is allowed to be from any of the carriages.  Normally this is 0 (for allowing vertical rods) and Infinity.
* Delta Rod Length: measure this accurately and use tie rods of as equal length as possible on every apex.
* Delta Radius: Horizontal distance of the tie rod when the tool is in the center.  Guess this; it is calibrated later.
* Delta Angle: If this is 0, the third motor is at the back wall.  If the printer is physically rotated, use this to rotate the coordinate system to match the setup.  During setup, this can also be used to rotate the coordinate system of the printer so it is easier to position the nozzle properly.
* Axes Name: Name your axes X, Y, Z and E (or E0, E1).
* Axes Park pos: position of the tool when requested to park.
* Axes Park Order: If these numbers are different, some axes park first, then others.  For example, it may first park Z to take it up, then X and Y to take it to the side.
* Axes Max v: Maximum speed that is attempted along this axis.
* Axes Min/Max: Limits on the position of the tool.  For delta printers, you probably want to use delta limits.  Set this to high numbers in that case (plus and minus 10 times the tie rod length), except for Z (which you should limit normally).  These values must be finite for axes with limit switches.  For extruders, they should be (positive and negative) Infinity.
* Motor Name: Name your motors.  To match the electronics, you can use X, Y and Z, or to differentiate between coordinates in space and motor settings, you can use U, V and W.
* Motor Coupling: Motor steps (including microsteps) to move a motor for 1 mm of carriage movement.
* Motor Microsteps: Microstepping that is used for the motor.  If you don't know, it's probably 16.
* Motor Switch Position: Position of this motor when it engages the limit switch.  This is calibrated later, so set it to 0.  For extruders, which don't have a limit switch, set it to 0.
* Motor Home Order: Similar to Axis Park Order, which motor homes first.
* Motor Limit v/a: Limits on the speed and acceleration of a carriage.  If a request is made to exceed these limits, it will not go as fast as requested.
* Temp Name: Name for the temperature control.
* Temp Fan temp: the temperature at which the fan will be enabled.
* R0, R1: Resistors in the controller board.  R1 is 4.7 for Ramps and 10 for Melzi.  R1 is normally Infinity.
* Rc, Tc, β: Calibration values from the thermistor.  Tc is normally 20.  Rc is the number that it is called. (For example, a 100k thermistor has a Rc of 100.)
* LED pin: Pin on which a heart beat signal will be visible.  Set to invalid for no heart beat.
* Probe pin: Pin to which the probe sensor is attached, if any.
* Temp Heater pin: MOSFET that controls the heater.
* Temp Fan pin: MOSFET that controls the fan that cools the temp.
* Temp Thermistor pin: Analog pin that reads the temperature.
* Gpio Pin: The pin that is controlled.
* Motor Step, Dir, Enable pins: Motor control signals.  Note that enable is normally active low, meaning that the ''inverted'' switch needs to be set.
* Motor Min/Max limit pins: Limit switch connections.  Make sure to set limit switches that are not connected to invalid.
* Motor Sense pin: switch connection that does not limit the move.  Don't use this.

The remainder of the interface is the regular (non setup) interface, for convenience while calibrating.