A lot of basic teardown information can be found in
[this post](https://community.openglow.org/t/reverse-engineering-pr0n/242)
from Scott.

The power supply is a custom unit which provides several voltages
required by the machine:

 * 3.3v for logic and control board.
 * 12v for various accessories (pump, fans, motors, etc)
 * 40v for higher power components (more fans, peltier perhaps?)
 * 12-22kV for the laser tube.

It also has some control signals which communicate over the ribbon
cable. The 12v, 40v, and HV outputs are only enabled when the right
control signals are set.

Contrary to some rumours, the power supplies are *not* firmware locked to
specific machines - there is no data connection to the power supply so the
main board cannot interrogate the serial number, etc. It's perfectly fine
to take a PSU from one machine and transfer it to another.

The PSU is very much a bespoke unit. They are custom designed for Glowforge
and there are no aftermarket supplies manufactured. If you need to replace
it, you'll either need to get one from Glowforge, or their only authorised
repairer (Wiregrass). Second hand ones are also available from a few people.

Repair of the supply is possible (depending on the nature of the fault), and
this repo documents some info that can assist (which also depends on your own
experience and abilities).

## Removing the supply

The power supply is quite difficult to get out, as it wedged into a tight
corner and attached using cables with very little slack.

Ken S has made [two](https://www.youtube.com/watch?v=dVIbavUEy1M)
[videos](https://www.youtube.com/watch?v=0B0-IHG0M_s) of the removal
process which is very involved and will probably take an hour.
At one point the machine is flipped upside down - take great care
to ensure the gantry is secure as you dont want it crashing to
one side during the flip.

## Opening the supply

Remove the screws attaching the top lid (the side where the ribbon cable and HV red
wire are).

Remove the panel on the side by undoing the 4 screws holding it on.

In that panel you can access two cable bundles between the top and bottom
boards. Unplug these from the bottom board.

Remove the top cover and attached board. Take care with the red and white
wires. The red HV wire has a grommet that splits apart when the cable tie
is removed.

The top board is screwed into the lid with 8 Phillips head screws. You will
need to use a driver with a thin shaft to remove the center one as there
is not much space. Be careful not to damage or crack the core of the
flyback transformer.

