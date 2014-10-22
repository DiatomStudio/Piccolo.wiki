------------------------------
##Frequently asked Questions##

###Can I buy a Piccolo kit?###

The Piccolo project has been an ongoing open-source collaboration to design a simple and accessible CNC platform that works well as a kit, and we have been producing small batches of kits for workshops and conferences.

Our aim hasn’t been to commercialise Piccolo by selling kits but we would love to see Piccolo more readily available to anybody who wants one.  If you are interested in producing your own Piccolo kits and have any questions about this then please feel free to [get in touch](mailto:piccolo@diatom.cc).  The Piccolo hardware designs are available under the [Creative Commons Attribution-ShareAlike](http://creativecommons.org/licenses/by-sa/4.0/) license, and so are freely available for commercial or non-commercial use.

###Why did you change the license for the Piccolo hardware?###

Prior to spreading the word about our Piccolo v1 design, we had released all the Piccolo hardware designs under CC-BY-SA-NC licenses.  The reason for choosing the non-commercial creative commons license was to try provide an incentive to any companies who wanted to distribute Piccolo commercially, to want to work with us under a different license agreement.  We had hoped that this would help produce high quality Piccolo kits and maintain the overall quality of the project.

Since announcing Piccolo v1 we received a lot of useful feedback which showed us that a CC-BY-SA-NC licence is not compatible with the Open Source Hardware Definition, and that a compatible license would be a much more effective anyway for helping develop the project whilst still providing a lot of opportunity for us to help produce quality kits.  We appreciate and agree with the feedback and have re-released all the designs under the CC-BY-SA 4.0 license.

We want Piccolo to be truly open-source, and also realise that this is the best way to give Piccolo the brightest future we can!


--------------------
##Piccolo Problems##

###Controllo doesn’t seem to communicate to Piccolo###

Check the serial port.  By default controllo selects the last port on the list:
```
myPort = new Serial(this, Serial.list()[Serial.list().length -1], 115200);
```
When you start controllo, it will print a list of ports to the processing console:
```
[0] "COM3"
[1] "COM35"
```
The port for Piccolo should be something like **COM35**, **COM15** or **COM16** on windows, and **dev/tty.usbmodem** on a mac.  If you see this on the list try changing the selected port index to match:
```
myPort = new Serial(this, Serial.list()[1], 115200);
```
On windows, you can also confirm the serial port number by having a look at “Ports” in the Device Manager.

For more help with selecting the right ports have a look at the getting started pages on Arduino.cc - http://arduino.cc/en/Guide/HomePage

Further help is also available in the Processing wiki - http://wiki.processing.org/w/Serial_Issues