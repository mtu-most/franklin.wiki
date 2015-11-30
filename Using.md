* If the printer isn't selected, select it by clicking the tab label at the top.
* Select your profile from the drop down list in the tab label.
* Add a G-code file to the list by selecting it (Browse) and then clicking the Add button.
* Remove it from the list by clicking the cross left of the list while it is selected.  Use the arrows to reorder the list.
* Select a file by clicking on it in the list.  To select multiple files, use Shift or Ctrl.
* Click Print Selected to print the selected file(s).  If Probe is checked, it will first probe.  It uses the probe pin if available, otherwise it will request manual probing.
* Dragging the pointer over the map on the bottom will make the nozzle move (if the motors are not sleeping).  When using the left button, only the nozzle moves; when using the middle button, both the nozzle and the target move.  Note that you need to disable middlemouse.contentLoadURL in about:config if you are using Firefox (it is enabled by default on GNU/Linux systems), otherwise it leaves the page when doing that with a non-empty clipboard.
* Feedrate is a multiplier for all speeds.
* The Extruder multipliers work only on that axis, to compensate for under/overextrusion.
* Manual temperature setting is done above the temperature graph.
* The z target is special: when changing it, the nozzle immediately moves.  It can be used to adjust the position while printing.  The x and y target are only used when a job is started, changes while it is running do not affect the machine.

The background is green when no job is printing, yellow when a job is paused and can be resumed and red when it is running.

# Movement
The position and target can be moved by changing the values in their text boxes, or with several key combinations:
* Ctrl and cursor keys make the tool move in steps of 10 mm at a time.  With shift it moves in steps of 1 mm.
* Alt and cursor keys make both the tool and the target move similarly; the position of the tool within the target does not change when using this.  Shift can also be used.
* Ctrl and a number moves the tool to corners and mid points on the bounding box.  The idea is to enable num lock and use the number pad.  Ctrl-0 moves to the target's origin (the open circle).  Ctrl-1 through Ctrl-9 move to corners and mid points.
* When changing the Angle, the target will rotate around its origin.  The tool will move with it, so its position within the target does not change.