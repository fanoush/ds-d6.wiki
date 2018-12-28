# WARNING!!!
Performing DFU update is risky and by flashing custom firmware you may easily make this $9 watch semi-bricked. With good luck it may be enough to drain the battery to perform reset but most probably you may need to open the watch and attach SWD debugger to restore it to working order. Do not attempt to flash anything if you are not willing to open the device in case something goes wrong. My suggestion is to get at least two devices and use one with front glass removed for testing and flash only verified code to unopened watch. It may also make sense to enable watchdog timer in your code so it reboots when your code hangs.

## About DS-D6 firmware

DS-D6 firmware is developed with [Nordic SDK 11](https://infocenter.nordicsemi.com/index.jsp?topic=%2Fcom.nordic.infocenter.sdk5.v11.0.0%2Findex.html) and uses SoftDevice S132 v2.0.0. Memory layout is described [here](https://infocenter.nordicsemi.com/index.jsp?topic=%2Fcom.nordic.infocenter.s132.sds%2Fdita%2Fsoftdevices%2Fs130%2Fmem_usage%2Fmem_usage.html) and bootloader details are [here](https://infocenter.nordicsemi.com/index.jsp?topic=%2Fcom.nordic.infocenter.s132.sds%2Fdita%2Fsoftdevices%2Fs130%2Fmbr_bootloader%2Fbootloader.html).

0x00000-0x1BFFF - MBR and SoftDevice  
0x1c000 main application (1.0.0 version ends at 0x47bd4)  
0x78000 Desay DFU bootloader (ends at 0x7d464), UICR.NRFFW[0] points here  
0x7e000 bootloader settings, UICR.NRFFW[1] points here

## DFU package
Basically if your app is developed with SDK11 and SoftDevice S132 v2.0.0 (=>starts at 0x1c000) you can package just your app without SoftDevice or bootloader and flash it via DFU update.