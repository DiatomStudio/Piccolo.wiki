### Step 1 - Assemble

[Download the assembly instructions here](http://piccolo.cc/downloads/telaio_v7_Instructions.pdf)

Once you have assembled and checked that the X,Y & Z axes of your piccolo are sliding smoothly, plug it in by USB or with a 5V power supply and test it by pushing the “test” button.


### Step 2 - Program

#### 1) Arduino + Processing
For this you will need the latest version of Arduino and Processing.

[http://arduino.cc/en/Main/Software](http://arduino.cc/en/Main/Software) (please download version 1.0.5)
[https://processing.org/download/](https://processing.org/download/) (windows/linux users please download the 32bit versions)


#### 2) Libraries
Before you can run the Piccolo code, you will need a couple of libraries for Processing and Arduino.

Control p5 for Processing > 
[http://www.sojamo.de/libraries/controlP5/download/controlP5-2.0.4.zip]

Geoometrive for Processing > [http://www.ricardmarxer.com/geomerative/geomerative.zip]


PiccoloLib library for Arduino > [PiccoloLib_v0.1](http://piccolo.cc/downloads/PiccoloLib_v0.1.zip)
[https://github.com/DiatomStudio/Piccolo/tree/master/PiccoloLib]

Have a look at PiccoloLib/examples.  'USBTether' is preloaded on the Piccolo pcb, however the ‘Simple’ example will start to show you how the library works.


#### 3) Controllo

Controllo is a Processing sketch that provides a simple control interface for Piccolo over serial.

Controllo source > [controllo13.zip](http://piccolo.cc/downloads/controllo13.zip)
[https://github.com/DiatomStudio/Piccolo/tree/master/Controllo]

Alternately, you can download the compiled versions here >
Windows - [http://piccolo.cc/downloads/controllo13.windows32.zip]
Mac - [http://piccolo.cc/downloads/controllo13.macosx.zip]
Linux - [http://piccolo.cc/downloads/controllo13.linux64.zip] or [http://piccolo.cc/downloads/controllo13.linux32.zip]

You can now send several generative examples straight from Controllo.  You can also open your own SVG to send.

SVG requirements:
* The SVG must be 300px wide and high.
* All paths must be expanded (ie: no compound paths)