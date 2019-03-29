# Welcome to the USBserLCD project

In the following, you'll find some overview about the project and some build instructions to create your own LCD based on the USBserLCD firmware.

## Required Hardware

### Arduino

You can use almost every Arduino, but if you want to automatically "shut down" the LCD, if the PC is shut down but the USB port still has power, then you should choose one of the two recommended boards.

#### Arduino Pro Micro

This is the best choice. Thanks to the "hardware USB" support in the Atmega32u4 on the Pro Micro board, it is directly possible to see if the PC is powered on. No hardware mod on the board required!

To make this work, you have to have the "USBStatus" library installed. Just go to your library manager and search for it.

#### Arduino Nano equipped with FT232RL

This is the "old variant". To detect, if the PC is running, a feature of the FT232RL chip is used.

Examples for such an Arduino board:  
https://www.ebay.de/itm/271513578559  
https://www.ebay.de/itm/311930918532  
https://www.amazon.de/dp/B072XTKKVR/

Just be sure you don't get one with the CH340 chipset. It will work for most features but PC shutdown will not be detected.

### LCD module

This firmware only works with LCDs based on an T6963C compatible chipset. It also currently only works with LCDs with a resolution of 240x128 pixels.

## Wiring

### PC shutdown detection mod (Only for non Pro-Micro Arduino)

To find out, whether the PC is running or turned off, we can use the "PWREN#" pin on the FT232RL chip. To be able to use this information, we have to wire this pin to an input of the Arduino board. It is recommended to use a protection resistor to do that. I've used 1k ohm but similar values will also work. The following photo shows the finished mod (Pin 14 of FT232RL briged to Pin 12 of Arduino).

[[/images/arduino-ftdi-mod.jpg]]

**If you use an non Pro-Micro Arduino board without the FT232RL or don't need this feature, just brige Pin 12 of the Arduino board to ground using some protection resistor.**

### Backlight brightness feature

To be able to PWM control the backlight brightness, you have to route the **negative** connection of your backlight through an transistor, which is capable to drive the backlight current. I've used the **PN 2222A** transistor for my LCD's. It is able to drive backlights with up to 600mA of current.

The correct wiring for this transistor is:  
Base: Connected to Arduino pin 9 **via 1k resistor!**  
Collector: Connect to minus terminal of backlight  
Emitter: Connect to GND

### Wire up the LCD module

The pinout of the Arduino can be found here:
https://github.com/M-Reimer/usbserlcd/blob/master/config.h

To connect the corresponding pins, you have to find a datasheet for your individual LCD board.

Some things to keep in mind:
- Contrast voltage has to be wired correctly using a potentiomenter (about 10k trimmer potentiometer should be OK)
- The Anode of the LED has to be wired either directly to +5V or via correct current limitation resistor to +5V. Follow your datasheet on that!
- Be sure to select **Font Select** to **8x8** or the LCD will produce bad output.

The following image shows how my LCD had to be wired. This does not have to be valid for your module:
[[/images/lcd-wiring.jpg]]

## Finished LCD

To finish up my LCD, I've 3D-printed a case. In the back, I've added an USB-B socket which is soldered to a small piece of USB cable to connect to the Arduino board.

[[/images/case-open.jpg]]

After closing the case, I only have the single USB socket in the back for both, power and data.

[[/images/case-closed.jpg]]

And here a view from the front.

[[/images/lcd-front.jpg]]
