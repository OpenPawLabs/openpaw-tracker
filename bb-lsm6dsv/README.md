# DIY SlimeVR Tracker (Cheesecake Blueberry Variant - `BB-LSM6DSV`)
Our main OpenPaw trackers are a close variant of [Sorakage033's SlimeVR Cheesecake Blueberry trackers](https://github.com/Sorakage033/SlimeVR-CheeseCake) with a couple specific changes for reliability and asthetics.

## Changes from Sorakage033 Cheesecake Blueberry

### PCB Changes:

1. Added QMC6309 Magnetometer & removed BMM350 mag.
2. Added ESD protection circuitry.
3. Moved to 4 layer board with dedicated ground plane. Layer 3 is reserved for signal lines, Layer 4 is reserved for power traces.
4. Reworked nearly all traces to dedicate more space for the Mag to prevent interference, reworked IMU circuit according to MEMS IMU guidelines.
5. The power switch on the PCB has been changed to a significantly stronger version to prevent it easily breaking off with minimal force when assembling trackers.
6. The USB-C port has been changed out for a light-blue variant to add to the "blueberry" asthetic.
7. The battery connector has been changed to be JST-2.0mm connectors, it is now surface mount to prevent pins sticking through the PCB.
8. Added battery pads to the bottom of the board for easy soldering.
9. Reworked charging circuit for TP4057.
10. Component repositioning & selection.
11. Improved soldermask with better markings.
12. Quite a few other changes not worth listing here.

### 3D Print file changes:

We have painstakingly redesigned CAD files for every part of the tracker so that you can modify them as you see fit should you want to! These closely match the original cases/mounts with a few key differences. There are quite a few improvements made, here are some of the notable changes, some changes are not listed.

Tracker Case:

1. Reworked power switch size to prevent issues with the switch on the PCB clipping on the side of the case which used to cause it to occasionally break off. Simplifies assembly and reduces mistakes.
2. The default screw hole type has been changed to use "self-tapping" M2 screws to make assembly much more simple! You no longer need to use heat-set thread inserts or embed M2 nuts into the board/charging dock. This should provide the same security for mounting the boards without the hassle of previous methods!
3. The slide mounts rail guides now have a deeper "clip" for more secure attachment.
4. Custom design for case lid that displays tracker mounting location with raised text, makes space for battery connector, has embedded holes to display charging status while still keeping the case sealed, includes a taper for easier insertion into the case to prevent issues with elephants foot.

Charging Dock:

1. The CAD model is configurable for 6, 8, and 10 tracker variants.
2. Charging Dock base will no longer have print issues for the screw lips as they are now tapered to prevent printers extruding filament in mid-air.
3. Charging dock top has been adjusted to use self-tapping screws the same as the Tracker case for simplified assembly!
4. Additional space for PCB to prevent issues with dock PCB's not fitting in cases of miscalibrated printers, or if rails on assembled PCB leaves excess "breakaway" material on the edges.

Slide Mounts:

1. Adjusted the size of the strap holes to better fit thicker straps like VyroVR and Mochi comfort straps! They have also been adjusted to fit 30mm tracker straps better instead of using the old 50mm wider straps. The gaps are now fully configurable, so feel free top hop into the design file and adjust them to your liking!
2. Adjusted the design to work better with PLA in case users do not have PETG available
3. Adjusted the size/positioning/shape of the clip tabs for a more secure and stronger fit.
4. Adjusted the slide positioning/fit slightly to have better grip and prevent wiggling.