# WARNING!!!
Performing DFU update is risky and by flashing custom firmware you may make this $9 watch semi-bricked. With good luck it may be enough to drain the battery to perform reset but most probably you may need to open the watch and attach SWD debugger to restore it to working order. Do not attempt to flash anything if you are not willing to open the device in case something goes wrong. My suggestion is to get at least two devices and use one with front glass removed for testing and flash only verified code to unopened watch. It may also make sense to enable watchdog timer in your code so it reboots when your code hangs.

## About DS-D6 firmware

DS-D6 firmware is developed with [Nordic SDK 11](https://infocenter.nordicsemi.com/index.jsp?topic=%2Fcom.nordic.infocenter.sdk5.v11.0.0%2Findex.html) and uses SoftDevice S132 v2.0.0. Memory layout is described [here](https://infocenter.nordicsemi.com/index.jsp?topic=%2Fcom.nordic.infocenter.s132.sds%2Fdita%2Fsoftdevices%2Fs130%2Fmem_usage%2Fmem_usage.html) and Nordic bootloader details are [here](https://infocenter.nordicsemi.com/index.jsp?topic=%2Fcom.nordic.infocenter.s132.sds%2Fdita%2Fsoftdevices%2Fs130%2Fmbr_bootloader%2Fbootloader.html). Since Nordic bootloader sources are [freely available as part of SDK](https://infocenter.nordicsemi.com/index.jsp?topic=%2Fcom.nordic.infocenter.sdk5.v11.0.0%2Fexamples_ble_dfu.html&cp=4_0_10_4_3_1) the Desay bootloader is derived from this code.

0x00000-0x1BFFF - MBR and SoftDevice  
0x1c000 main application (1.0.0 version ends at 0x47bd4)  
0x78000 Desay DFU bootloader (ends at 0x7d464), UICR.NRFFW[0] points here  
0x7e000 bootloader settings, UICR.NRFFW[1] points here

## DFU package
If your app is developed with SDK11 and SoftDevice S132 v2.0.0 (=>starts at 0x1c000) you can package just your app without SoftDevice or bootloader and flash it via DFU update and it should run. With newer Nordic SDKs (12 and up) this became more complicated since the bootloader can be secure and package must be signed via private key but we are lucky that with SDK 11 this is still easy and you can upload anything. The tool Nordic provides for creating packages and performing serial DFU update is called [nrfutil](https://infocenter.nordicsemi.com/index.jsp?topic=%2Fcom.nordic.infocenter.tools%2Fdita%2Ftools%2Fnrfutil%2Fnrfutil_intro.html). As described for legacy package format one needs 0.5.x version. Latest is [0.5.3](https://github.com/NordicSemiconductor/pc-nrfutil/releases/tag/v0.5.3) Either install from source or install via pip (I tried python2 version) `sudo pip2 install nrfutil==0.5.3` Also if you have newer pip >=10 you may need to downgrade it first as described [here](https://stackoverflow.com/questions/25192794/no-module-named-pip-req) if you see same error message `sudo python2 -m pip install pip==9.0.3`

To create zip package from D6-DS.hex file (memory locations 0x1c000-0x47bd4) use following command:

`nrfutil dfu genpkg --application-version 65535 --application D6-DS.hex D6-DS.zip`  

Result also uploaded [here](https://github.com/fanoush/ds-d6/tree/master/fwdump).

## serial DFU procedure

To perform serial update reboot to DFU bootloader and run following command  

`nrfutil dfu serial -pkg D6-DS.zip  -p /dev/ttyUSB0`  

where ttyUSB0 is TTL 3.3V serial port connected to  GND and middle usb pins.
DS-D6 connector pinout is:  

 color | pin  
 --- | ---  
 black | GND   
 green | RX (connect TX here)   
 white | TX (connect RX here)  
 red  | 5V  

See also [this photo](https://github.com/fanoush/ds-d6/raw/master/photos/espruino-clock.jpg). Default parameters are speed 38400 with no flow control. The output looks like this:  

```
$ nrfutil dfu serial -pkg D6-DS.zip  -p /dev/ttyUSB0 
Upgrading target on /dev/ttyUSB0 with DFU package /home/pi/DS-D6/D6-DS.zip. Flow control is disabled.
  [####################################]  100%          
Device programmed.
```
First it goes quickly to 100% (package is checked?), then it takes some time. If you have usb-serial adapter with RX/TX LEDs, you should see some traffic all the time. If your adapter has no traffic LEDs please be patient and wait for 'device programmed' message.

If you don't see 'device programmed' but some timeout error instead then just re-run it again. Sometimes this happens but it eventually succeeds in the end. Also the quality of your usb to serial adapter may be the reason. I first tried with blackmagic probe which also includes serial port but this was constantly failing at various stages of upload  so I had to use real adapter. Also if it fails with error "Serial port could not be opened" then check permissions, on some systems normal users do not belong to group (e.g. dialout) with rights to access serial port. In such case fix permissions/add user to group or try to run nrfutil with sudo.

To put device to DFU mode just try to run the serial procedure and it will probably switch to bootloader automatically but will timeout so you need to retry. Other way is to use following [AT commands](https://github.com/fanoush/ds-d6/wiki/Bracelet-commands) over bluetooth:  
```
BT+UPGB:1
BT+RESET
```
The UPGB command writes value 1 to GPREGRET register and this is a flag for bootloader to enter DFU mode after reset. This is similar to how [Nordic bootloader works too](http://infocenter.nordicsemi.com/topic/com.nordic.infocenter.sdk5.v15.2.0/group__nrf__bootloader__config.html#ga4e1297da5d25948277b4323a6fb87659). If you implement your own firmware you should provide way to set this too so your app could be updated or original firmware could be restored. E.g. in Espruino it is possible to trigger this with `poke32(0x4000051c,1)`.
### Adafruit nrfutil fork
If you need both the latest nrfutil for newer Nordic SDKs and this old 0.5.3 you can also use adafruit fork of old 0.5.3 code ported to python3. You can use it together with latest nrfutil as long as you install original nrfutil in python2 and adafruit one in python3. It has different command name adafruit-nrfutil and different output when sending the update but it should work too with baud rate forced to 38400 (default is 115200 for this fork). https://github.com/adafruit/Adafruit_nRF52_nrfutil

## Updating SoftDevice and Bootloader

nrfutil can also make package with just soft device or combined soft device and bootloader. bootloader is dependent on soft device version so you can update only minor versions of soft device without updating also bootloader.

It is possible to upgrade 2.0.0 SoftDevice to 2.0.1 to get latest bugfixes. Upgrade package is [here](https://github.com/fanoush/ds-d6/blob/master/fwdump/sd132v201.zip)

Package data is loaded into application space first so after update one needs to send application package again.

(in progress)
I also tried softdevice 3.0 with newer bootloader however the bootloader tries to run missing application and hangs without staying in DFU update mode, will investigate more ...
... another progress is that I have verified that Desay bootloader cannot successfully flash combined bootloader+softdevice package. Looks like with this variant some part of soft device is not updated correctly and result does not boot. While the bootlader itself is updated correctly the SoftDevice is not. Solution I am working on now is to update just bootloader to working Nordic one which does not have this issue but is still old and compatible with SDK11 and only then perform combined update to move from SDK11/SoftDevice 2.x to newer versions.

Oh, looks like this is known nordic bug described here
https://devzone.nordicsemi.com/f/nordic-q-a/16774/updating-from-s132-v2-0-x-to-s132-v3-0-0-with-dual-bank-bootloader-from-sdk-v11-0-0-does-not-work
