- [Piccolo v1 Assembly](#piccolo-v1-assembly)
  0. [Before You Begin](#before-you-begin)
  1. [Z-Stage](#step-1)
  2. [Y-Stage1](#step-2)
  3. [Y-Stage2](#step-3)
  4. [X-Stage1](#step-4)
  5. [X-Stage2](#step-5)
  6. [X-Stage3](#step-6)
  7. [Base 1](#step-7)
  8. [Base 2](#step-8)
  9. [Mount Pen Holder](#step-9)
- [Piccolo PCB v0.9 Assembly](#piccolo-pcb-v0.9-assembly)
- [Wiring without the Piccolo PCB](#wiring-without-the-piccolo-pcb)
  - [Quick Pin Reference](#quick-pin-reference)

#Piccolo v1 Assembly#

###Before You Begin###

- Paper spacers
- Tooth fit
- Don't overtighten screws
- Orientate mating edges to align draft, take note of label sides, gear direction
- Why paper inserts, can double up

------------

###Step 1###

![step 1 - Z-stage](http://www.piccolo.cc/images/piccolo_v1_assembly/step1.jpg)

- The holes in Z3 are slightly smaller, and should thread onto the screws, so the nuts can be optional.  Depending on the material thickness, the screws also may not extend far enough to attach the nuts.

------------
###Step 2###

![step 2 - Y-stage1](http://www.piccolo.cc/images/piccolo_v1_assembly/step2.jpg)

- The servo key-hole shape should make a tight fit with Y1.
- To attach the Z-stage, rotate the gear fully anti-clockwise, then fit the Z-stage as shown.
- As in step 1, the holes in Y1 are slightly smaller, so the nuts can be optional again.  As before, depending on the material thickness the screws also may not extend far enough for the nuts.

------------
###Step 3###

![step 3 - Y-stage2](http://www.piccolo.cc/images/piccolo_v1_assembly/step3.jpg)

1. Insert the side walls Y4A and Y4B.
2. Put the nuts in the t-slots in Y1.  Slide the z-stage out of the way to do this.
3. Stack the remaining parts label side up.

------------

###Step 4###

![step 4 - X-stage1](http://www.piccolo.cc/images/piccolo_v1_assembly/step4.jpg)

1. **Important** - put the nut into the t-slot in X6.
2. Attach the walls, making sure the walls and servos are in the right orientation.  Double check this before continuing.  Looking from the front (X7), and with the servos pointing down, the servo cables should come out the *right side*.

------------
###Step 5###

![step 5 - X-stage2](http://www.piccolo.cc/images/piccolo_v1_assembly/step5.jpg)

- The servo key-hole shape should make a tight fit with X1.

------------
###Step 6###

![step 6 - X-stage3](http://www.piccolo.cc/images/piccolo_v1_assembly/step6.jpg)

1. Attach the Y-stage by rotating the gear fully anti-clockwise and lining up the end of the Y-rail with the edge of the slot for X3.  There is a line etched on Y7 to help do this.
2. Insert X3 and attach X4, and the X-gear.  As before, the servo key-hole shape should make a tight fit.
3. Ensure that X1, X2 and X4 are tightly stacked, and fasten with the 16mm screw.

------------
###Step 7###

![step 7 - base1](http://www.piccolo.cc/images/piccolo_v1_assembly/step7.jpg)

- Attach the PCB or replacement part to the rest of the base, making sure all labels are facing up.  Fasten the shorter 10mm screws with nuts.

------------
###Step 8###

![step 8 - base2](http://www.piccolo.cc/images/piccolo_v1_assembly/step8.jpg)

1. To mount the base, rotate the gear fully anti-clockwise and place at the end of the X-rack as shown.
2. Attach B5 and B6, fastening with nuts.  To avoid over-tightening the screws, slide the X-stage to test the smoothness, and tighten or loosen them as necessary.  While you're at it, do the same for the Y and Z axis.

------------
###Step 9###

![step 9 - finish](http://www.piccolo.cc/images/piccolo_v1_assembly/step9.jpg)

1. Carefully clip the pen-holder parts together.  Take care to assemble them in the right orientation, as they can be difficult to pull apart without breaking the tabs.
2. Put a rubber band around the tabs in the sides of the pen-holder.
3. Clip the pen-holder onto Piccolo's face.  **Done!**

If you already have Arduino installed and can upload to the Pro Micro, you can test Piccolo right away.  Upload the [usbTether]() example sketch from PiccoloLib, attach a pen, set the draw height using the thumbwheel, and hold down the 'test' button to start drawing some circles!

To start playing with Piccolo, have a look at the [Getting Started]() page.

If anything seems wrong with Piccolo, take a look at the [Piccolo Help]() page.

------------

#Piccolo PCB v0.9 Assembly#

This version of the Piccolo PCB works like a simple "shield" for a [Sparkfun Pro Micro](https://www.sparkfun.com/products/11098) Arduino-compatible dev-board.  It provides servo headers, a simple interface and other useful IOs for Piccolo.
![pcb components](http://www.piccolo.cc/images/piccolo_v1_assembly/pcb_assembly1.jpg)

The easiest way to attach the Pro Micro is to first solder header pins to it, then solder these to the PCB. Make sure you do not put the header pin spacers between the boards however, as the PCB needs to keep a profile under ~6mm (or 2x the thickness of your MDF parts).

If you have a fine-enough tip on your soldering iron, the Pro Micro can also be directly soldered onto the PCB without using header pins.

![mounting the pro micro](http://www.piccolo.cc/images/piccolo_v1_assembly/pcb_assembly2.jpg)

After attaching the boards together, clip the tops off the header pins.  Using right-angle headers leaves a cleaner look, but if you use straight headers these can be clipped off above the header spacers so long as the total height of the pins is <6mm.

![leveling capacitors](http://www.piccolo.cc/images/piccolo_v1_assembly/pcb_assembly3.jpg)

The capacitors fit just under 6mm, and so need to be flush and level with the board.  To do this, attach the female GPIO header, and then place the capacitors (checking the polarity), holding these down flush underneath the board and folding out the pins to hold them in place for soldering.  The rest of the components are straightforward to solder.

![finished pcb](http://www.piccolo.cc/images/piccolo_v1_assembly/pcb_assembly4.jpg)

The assembled PCB.  Viola!

------------

#Wiring without the Piccolo PCB#

Alternatively to using the Piccolo PCB, a laser-cut replacement part can be used in the assembly (this is included in the Piccolo cutting pattern) and Piccolo can be wired up to an Arduino UNO or similar with a breadboard and a few components.

![using laser-cut part in place of pcb](http://www.piccolo.cc/images/piccolo_v1_assembly/breadboard2.jpg)

The push buttons are useful but optional, however using the potentiometer is highly recommended as it is very useful for setting the Z-position relative to the tool.  The capacitor helps to reduce jitter and should be suitably large (16V, 330uF or bigger).

![wiring diagram](http://www.piccolo.cc/images/piccolo_v1_assembly/breadboard_diagram.svg)

###Quick Pin Reference###

- X servo PWM signal - pin 3
- Y servo PWM signal - pin 5
- Z servo PWM signal - pin 6
- Potentiometer      - pin A3
- Button 1           - pin 14 (Pro Micro) / pin 12 (Arduino UNO)
- Button 2 (test)    - pin 15 (Pro Micro) / pin 13 (Arduino UNO)

![breadboard wired up](http://www.piccolo.cc/images/piccolo_v1_assembly/breadboard1.jpg)