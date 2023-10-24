## Introduction

### History

This design was inspired but not copied from the PixelStick commercial product. I have not owned, used, or even touched an official PixelStick, I haven’t even read their manual. I did briefly look at the marketing material on their website to get an idea of how it worked. I was also inspired by the light wand developed by photographer Michael Ross. I started out building one following Michael’s instructions. It used the Mega2560 Arduino and a 2-line display with some buttons. I started adding features and quickly ran out of memory. I also wanted to support a second 1-meter LED strip. At this point I decided to do a total rewrite and use the newer much faster esp32 modules. This let the feature list grow and the LED strip display speed was increased dramatically. I settled on the TTGO T-Display that has a color TFT display. I added a rotary dial push button to make menu selections fast and easy.

I noticed recently that another similar device has become available, the MagiLight. It appears to use the same 144 LED array that I use. The PixelStick only has 100 pixels.

The initial versions of this project showed you how to hand wire your own TTGO without using my PCB designs. You can still do this, but you will have to modify the 3D designs which are all made for the PCB models. This document only illustrates how to construct the PCB versions.

### Hardware PCB Issues

A problem was recently found with the PCB that causes erratic rotation results. The menu selections will sometimes jump multiple lines. It is caused by a very electrically “noisy” dial switch. Version 2.87 adds a software change to improve this but it does not cure it 100%. A slight modification to the PCB makes it much better. Simply solder capacitors from each dial contact to ground. I used 47nF which works fine.

![](images/Introduction/Introduction01.jpeg)

### Using with Your Camera

Put your camera on a tripod and set it for a long enough time exposure so the shutter is open for at least the time it takes to display the image. Stand at your chosen starting position and open the camera shutter. Press the Image Painter start button and walk from right to left (looking at the camera), or left to right if you prefer, it is adjustable from the menus. Walk smoothly or erratically and hold the wand in the same position or wave it around. Use your creativity and see what kinds of images you can create. You can also get some ideas from the internet by looking for PixelStick images.

### Description

The Magic Image Wand consists of the following major parts. The parts are all connected together into a single unit. The optional second LED strip is easily removed or added so the system fits into a smaller space.

1. LED strip. This is an aluminum extrusion with 144 LEDs and a diffuser cover. The LEDs are available with an adhesive backing that is used to stick the strip inside the extrusion.

1. Fixed Handle. The rotary control button is on the handle which is used to hold the Image Painter. The button is under your thumb and can be pushed and rotated.

1. Rotating Handle. This is useful when two LED strips are attached. It allows the user to spin the light stick.

1. Control Unit. This box holds the ESP32 computer that runs the LED strips and reads the rotary button switch.

1. TFT Display. The TTGO T1 ESP32 module used includes a small TFT display that is used to show the file selections. It is also used to show menus so that the various settings can be changed. It can even display a preview of the image file.

1. 18650 Batteries. These are the rechargeable batteries that run the control unit and the LED strips. They are held in the case underneath the handle.

1. ARCA tripod mount. This can be placed anywhere on the lower LED strip. It is used for holding the MIW on a tripod which is very useful when using it as a light source. The mount is also used to adjust the balance when using the spinner handle. It can be moved up or down until the balance point is at the spinner handle. This will make rotation much smoother.

1. There are two LED end caps that protect the end of the aluminum extrusions holding the LED strips.

1. Roller Encoder Wheel. This wheel is used to control the display speed while rolling on the ground. It will allow for very exact image timing. The good news is the software supports it but the bad news is that the hardware mount for the wheel has not been designed yet. The connection to this is labelled “frame sensor” on the PCB and schematic.

1. The parts list refers to an LDR (light dependent resistor). This was designed to automatically dim the display (not the LED’s) according to the ambient light. After testing it didn’t seem all that useful, so it was never designed into the 3D printed case. It can be selected in the “Dimming Mode” in the system display settings.

### 144 or 288 pixels

The Magic Image Wand uses one or two WS3812B pixel strips that have 144 pixels per meter. Each meter strip is made from two 72-pixel strips. This results in a slight gap in the middle that can be seen in some images. When the second strip is installed the power and data wires make it difficult to get the pixels close together. This results in a dark gap in the middle of the two strips that can be seen with some images. This problem can be avoided by running wires to the ends of the strips instead of the middle. There is an option in the settings to handle this.

The LED count can be set if strips with other than 144 pixels are used.

### Limitations

At full brightness, each strip uses 43 Watts when all the LEDs are lit. If full brightness is required then the voltage regulator must be able to supply enough current. However, many images do not have all of the LEDs lit at the same time so the brightness can sometimes be set to full power. For example, if the strip never has more than half of the LEDs on then the power consumption is only 21 Watts. In practice however I have found that due to the long night exposures it is seldom necessary to go brighter than about ¼ power.
