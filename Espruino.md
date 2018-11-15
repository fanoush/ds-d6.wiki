Espruino is javascript for microcontrollers. It can be easier to try stuff interactively (probe various buses, try different drivers) than building C code. Espruino also has very good support for nRF52832 http://www.espruino.com/MDBT42Q so getting it working was just a matter of setting right pins in board description file and building it :-)

I started with boards/MDBT42Q.py and changed serial console pins to D22 RX and D23 TX.

I currently have Espruino working with console over serial or bluetooth so it is ready for probing I2C and SPI.