The main idea when calibrating is to instruct the printer to go to a certain position which can be confirmed and then change the settings until it physically is at that position.

This page is about calibrating a Delta printer.  Calibrating a Cartesian printer is easy, but not explained  here.

# Assumptions
* All guide rods are parallel.  This direction is considered vertical in this document, regardless of whether it physically is.
* The bed is flat and horizontal.  If your machine has adjustments for the bed tilt, you can use a spirit level to make it horizontal (after using it to make the guide rods really vertical).
* Tie rods are pairs of equal length.  It's even better if all of them are equal length, but differences in the lengths between the pairs can be compensated for, differences within the pairs cannot.

# Notes
* Changes to some settings can be almost compensated by changes to a combination of other settings.  Don't change values to numbers which cannot be correct.
* If your machine is properly constructed, the radii should differ very little from each other.
* Limit switch positions may usually differ more, and are also easier to calibrate.

# Individual limit switches
1. Set the Switch Pos of all motors to 0.
1. Home the machine.
1. Set Angle to 0 if it wasn't.  Note: this is the Angle in the settings of the Delta printer, not the Angle of the Target position at the bottom of the page.
1. Increase the "Switch Pos" of all motors until the nozzle touches the bed.
1. Move the nozzle to Z=30 mm.
1. Increase Y until one of the tie rod pairs is vertical.  If it doesn't reach, increase the Radius of all motors (increase it in small steps, it may make the machine move unpredictably).
1. Move back in small steps to Z=0 if possible; if it hits the bed before it gets there, decrease the Switch Pos of the w motor and retry.
1. Increase the Switch Pos of W until the nozzle touches the bed.
1. Move up a large amount (100 mm).
1. Set the Angle to 120.  The nozzle will move to a different apex, but it will not move in a straight line; this is why you needed to move the nozzle up, otherwise it would have crashed through the bed.
1. Move the nozzle back down and adjust the Switch Pos like you did the first one.  Look at the map on the bottom for which one to change; the blue dot is the tool; it is next to one of the motors.
1. Move the nozzle back up, set the Angle to -120 and adjust the switch position of the third motor.

# Radius
1. Move the nozzle to the center of the bed.
1. At Z=0, make sure the nozzle is touching the bed by adjusting all Switch Positions at once (use the text box in the red bar).
1. Move the nozzle to something near Y=radius-rodlength.  This is a negative number.  Watch out that you don't crash through the bed; if you would, increase the radius so the nozzle lifts up.
1. Adjust the radius of all motors until the nozzle touches the bed.
1. As with the previous setup, lift the nozzle and change the Angle to move to a different Apex.
1. For the other two radii, don't change all at once, but only the value for the apex that is furthest from the effector.

# Done
If large changes were required, repeat the entire process to improve it.