plotbot
cnc writer

PlotBot is a desktop pen plotter I built for Hack Club Fallen. It's basically a little machine that draws for you — two NEMA 17 stepper motors pull a pen carriage around on X and Y using GT2 belts, and a small servo handles lifting the pen up and setting it back down between strokes. The brain of it is just an Arduino Uno sitting on a CNC shield so it reads G-code the same way any basic CNC machine would. You generate that G-code from an SVG using Inkscape, and from there it's just a matter of sending it over.

Right now the drawing area is targeting somewhere around 200mm by 250mm, though that number's still a placeholder until I confirm it off the final CAD. It moves on a standard cartesian setup, X and Y driven off belts, with two NEMA 17 motors at 12V running through a pair of TMC2208 drivers on the CNC shield. The pen itself gets raised and lowered by an SG90 micro servo. Everything talks to the computer over USB serial, and the whole thing runs off a 12V, 2A+ supply.

Using it is pretty straightforward once it's built. You mount the frame somewhere flat, tape your paper down inside the drawing area, and slot a pen into the holder, adjusting the height so the tip just barely touches the paper when the servo's down. Power the CNC shield with 12V, plug the Uno into your computer, and you're ready to send it work. Open or make an SVG in Inkscape, export it to G-code (there are notes on the Inkscape extension and GRBL config inside the firmware folder), then send that G-code over with something like Universal G-code Sender and let it run. It's worth homing the machine first using the limit switches on X and Y so the origin stays the same every time instead of drifting.

The reason I built this in the first place is honestly just that I've never been great at keeping up with writing notes and assignments by hand, so I figured I'd offload that to a machine instead.

There's no custom PCB in this build — it's an Arduino Uno paired with a CNC shield, and the wiring diagram in the images folder shows exactly how everything connects.but everything eldse is hand made!!!!



