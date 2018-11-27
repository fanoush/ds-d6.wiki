Espruino is javascript for microcontrollers. It can be easier to try stuff interactively (probe various buses, try different drivers) than building C code. Espruino also has very good support for nRF52832 http://www.espruino.com/MDBT42Q so getting it working was just a matter of setting right pins in board description file and building it :-)

I started with boards/MDBT42Q.py and changed serial console pins to D22 RX and D23 TX.

I currently have Espruino working with console over serial or bluetooth, even the [Web IDE](https://www.espruino.com/ide/) over Web Bluetooth works in Chrome! I used it to probe I2C and SPI buses to find the hardware. Now I have OLED display working with modified [SSD1306 module](https://www.espruino.com/SSD1306). Details about the progress [here](http://forum.espruino.com/conversations/280747/?offset=75#14494545) 

My current board file and Espruino build is here https://github.com/fanoush/ds-d6/tree/master/espruino
For now this is clean build with no extra functionality, just the fonts modules are included (as listed in DSD6.py board file)

Code in progress that can be loaded via serial console or web ide is here
https://gist.github.com/fanoush/ce461c73c299834bcb53a615721b5a2e
