Espruino is javascript for microcontrollers. It can be easier to try stuff interactively (probe various buses, try different drivers) than building C code. Espruino also has very good support for nRF52832 http://www.espruino.com/MDBT42Q so getting it working was just a matter of setting right pins in board description file and building it :-)

I started with boards/MDBT42Q.py and changed serial console pins to D22 RX and D23 TX.

I currently have Espruino working with console over serial or bluetooth, even the [Web IDE](https://www.espruino.com/ide/) over Web Bluetooth works in Chrome! I used it to probe I2C and SPI buses to find the hardware. Now I have OLED display working with modified [SSD1306 module](https://www.espruino.com/SSD1306). Details about the progress [here](http://forum.espruino.com/conversations/280747/?offset=75#14494545) 

my current board config diff from MDBT42Q.py
```
--- boards/MDBT42Q.py	2018-11-14 01:03:56.433249859 +0100
+++ boards/DSD6.py	2018-11-15 08:33:43.582809132 +0100
@@ -16,16 +16,16 @@
 import pinutils;
 
 info = {
- 'name' : "MDBT42Q Module",
+ 'name' : "DS-D6 bracelet",
  'link' :  [ "http://www.espruino.com/MDBT42Q" ],
  'espruino_page_link' : 'MDBT42Q', 
  'default_console' : "EV_SERIAL1",
- 'default_console_tx' : "D6",
- 'default_console_rx' : "D8",
- 'default_console_baudrate' : "9600",
+ 'default_console_tx' : "D23",
+ 'default_console_rx' : "D22",
+ 'default_console_baudrate' : "38400",
  'variables' : 2500, # How many variables are allocated for Espruino to use. RAM will be overflowed if this number is too high and code won't compile.
  'bootloader' : 1,
- 'binary_name' : 'espruino_%v_mdbt42q.hex',
+ 'binary_name' : 'espruino_%v_dsd6.hex',
  'build' : {
    'optimizeflags' : '-Os',
    'libraries' : [
@@ -34,15 +34,15 @@
      'GRAPHICS',
      'CRYPTO','SHA256','SHA512',
      'AES',
-     'NFC',
-     'NEOPIXEL'
-     #'FILESYSTEM'
+     #'NFC',
+     #'NEOPIXEL'
+     'FILESYSTEM'
      #'TLS'
    ],
    'makefile' : [
      'DEFINES+=-DHAL_NFC_ENGINEERING_BC_FTPAN_WORKAROUND=1', # Looks like proper production nRF52s had this issue
      'DEFINES+=-DCONFIG_GPIO_AS_PINRESET', # Allow the reset pin to work
-     'DEFINES+=-DBLUETOOTH_NAME_PREFIX=\'"MDBT42Q"\'',
+     'DEFINES+=-DBLUETOOTH_NAME_PREFIX=\'"DS-D6"\'',
      'DFU_PRIVATE_KEY=targets/nrf5x_dfu/dfu_private_key.pem',
      'DFU_SETTINGS=--application-version 0xff --hw-version 52 --sd-req 0x8C'
    ]
@@ -70,10 +70,11 @@
 };
 
 devices = {
-  'LED1' : { 'pin' : 'D1' },
-  'LED2' : { 'pin' : 'D2', 'no_bootloader':True }, # don't use LED2 in the bootloader since we may be using a bare module
-  'BTN1' : { 'pin' : 'D0', 'pinstate' : 'IN_PULLDOWN' },
-  'NFC': { 'pin_a':'D9', 'pin_b':'D10' },
+#  'LED1' : { 'pin' : 'D1' },
+#  'LED2' : { 'pin' : 'D2', 'no_bootloader':True }, # don't use LED2 in the bootloader since we may be using a bare module
+  'BTN1' : { 'pin' : 'D30', 'pinstate' : 'IN_PULLUP' },
+#  'BTN1' : { 'pin' : 'D30' }
+#  'NFC': { 'pin_a':'D9', 'pin_b':'D10' },
   # Pin D22 is used for clock when driving neopixels - as not specifying a pin seems to break things
 };
 
@@ -130,8 +131,8 @@
   '_hide_not_on_connectors' : True,
   '_class' : "board_breakout",
   '_notes' : {
-    'D8' : "Serial Console RX when Bluetooth disconnected",
-    'D6' : "Serial Console TX when Bluetooth disconnected",    
+    'D22' : "Serial Console RX when Bluetooth disconnected",
+    'D23' : "Serial Console TX when Bluetooth disconnected",
   }
 };
 
@@ -174,20 +175,21 @@
 
 def get_pins():
   pins = pinutils.generate_pins(0,31) # 32 General Purpose I/O Pins.
-  pinutils.findpin(pins, "PD0", True)["functions"]["XL1"]=0;
-  pinutils.findpin(pins, "PD1", True)["functions"]["XL2"]=0;
-  pinutils.findpin(pins, "PD9", True)["functions"]["NFC1"]=0;
-  pinutils.findpin(pins, "PD10", True)["functions"]["NFC2"]=0;
-  pinutils.findpin(pins, "PD2", True)["functions"]["ADC1_IN0"]=0;
-  pinutils.findpin(pins, "PD3", True)["functions"]["ADC1_IN1"]=0;
-  pinutils.findpin(pins, "PD4", True)["functions"]["ADC1_IN2"]=0;
-  pinutils.findpin(pins, "PD5", True)["functions"]["ADC1_IN3"]=0;
-  pinutils.findpin(pins, "PD28", True)["functions"]["ADC1_IN4"]=0;
-  pinutils.findpin(pins, "PD6", True)["functions"]["USART1_TX"]=0;
-  pinutils.findpin(pins, "PD8", True)["functions"]["USART1_RX"]=0;
-  pinutils.findpin(pins, "PD29", True)["functions"]["ADC1_IN5"]=0;
-  pinutils.findpin(pins, "PD30", True)["functions"]["ADC1_IN6"]=0;
-  pinutils.findpin(pins, "PD31", True)["functions"]["ADC1_IN7"]=0;
+  pinutils.findpin(pins, "PD22", True)["functions"]["USART1_RX"]=0;
+  pinutils.findpin(pins, "PD23", True)["functions"]["USART1_TX"]=0;
+  pinutils.findpin(pins, "PD30", True)["functions"]["NEGATED"]=0;
+  pinutils.findpin(pins, "PD13", True)["functions"]["I2C2_SCL"]=0;
+  pinutils.findpin(pins, "PD14", True)["functions"]["I2C2_SDA"]=0;
+  pinutils.findpin(pins, "PD5", True)["functions"]["SPI3_SCK"]=0;
+  pinutils.findpin(pins, "PD6", True)["functions"]["SPI3_MOSI"]=0;
+#  pinutils.findpin(pins, "PD2", True)["functions"]["ADC1_IN0"]=0;
+#  pinutils.findpin(pins, "PD3", True)["functions"]["ADC1_IN1"]=0;
+#  pinutils.findpin(pins, "PD4", True)["functions"]["ADC1_IN2"]=0;
+#  pinutils.findpin(pins, "PD5", True)["functions"]["ADC1_IN3"]=0;
+#  pinutils.findpin(pins, "PD28", True)["functions"]["ADC1_IN4"]=0;
+#  pinutils.findpin(pins, "PD29", True)["functions"]["ADC1_IN5"]=0;
+#  pinutils.findpin(pins, "PD30", True)["functions"]["ADC1_IN6"]=0;
+#  pinutils.findpin(pins, "PD31", True)["functions"]["ADC1_IN7"]=0;
   # everything is non-5v tolerant
   for pin in pins:
     pin["functions"]["3.3"]=0;

```