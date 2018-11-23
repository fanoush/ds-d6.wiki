## Progress

## Hardware
For details see [Hardware](https://github.com/fanoush/ds-d6/wiki/Hardware)
### Pinout
Done:
* OLED - SPI2
* Serial - usb data pins
* TWI0 (HR sensor), TWI1 (accelerometer)
* motor
* touch button
* battery voltage, charging

TODO
* some pins configured as inputs can still be used for something e.g interrupts from accelerometer or HR sensor

### HW/SW drivers support
I currently use Espruino as it is very easy and quick to develop it directly on the device.
#### OLED
SSD1306 128x32 with memory setup as 128x64 (typical drivers are not setup like this)
* on/off, basic 128x32 framebuffer, HW rotation (0,180,90,270)

TODO
* scrolling, extra memory over 32 lines

### Software

#### Clock app for Espruino


