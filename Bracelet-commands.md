The android app for DS-D6 is [com.mpow.base.framework](https://www.google.cz/search?q=com.mpow.base.framework+apk). The same rebranded [Lenovo Healthy](https://play.google.com/store/apps/details?id=com.lenovohw.base.framework) app by same developer is also used for Lenovo branded devices (e.g. [HX-06](https://www.gearbest.com/smart-watches/pp_1830584.html?wid=1433363), [HX-03F](https://www.gearbest.com/smart-watches/pp_1841708.html?wid=1433363), [HX-03W](https://www.gearbest.com/smart-watches/pp_1604426.html?wid=1433363)).

Supported functions for specific bracelets are defined inside apk in files `assets/DSEBLE*.json`. The structures are somewhat redundant with same bracelet defined in multiple files, DS-D6 is defined e.g. in DSBLEBandD.json as:

>     "DS-D6": {
>       "protocolName": "Band_521",
>       "deviceName": "DS-D6",
>       "functions": [
>         "Func_Motor",
>         "Func_SetDHR",
>         "Func_SetRHR",
>         "Func_Display",
>         "Func_Alarm/2/2",
>         "Func_Target",
>         "Func_Version",
>         "Func_Reset",
>         "Func_Reboot",
>         "Func_Bind",
>         "Func_UserInfo",
>         "Func_Battery",
>         "Func_AutoStep",
>         "Func_Language",
>         "Func_WristingTime/2/2",
>         "Func_Sedentary",
>         "Func_FindBand",
>         "Func_Active",
>         "Func_Time",
>         "Func_Timezone",
>         "Func_DFU",
>         "Func_SaveStep",
>         "Func_TestHR",
>         "Func_Sync",
>         "Func_SyncIcon",
>         "Func_FindPhone",
>         "Func_Unit",
>         "Func_HRMonitor",
>         "Func_24Hour",
>         "Func_SportMode/2/2",
>         "Func_SetPace",
>         "Func_Gsensor",
>         "Func_SN",
>         "Func_PUSH",
>         "Func_Age",
>         "Func_Gender",
>         "Func_AntiLost",
>         "Func_SportInfo"
>       ],
>       "exceptions": [
>       ],
>       "manuCode": "51",
>       "parentDevice": "",
>       "deviceType": "Band",
>       "vendor":"Nordic"
>     }

The communication with the device is done via AT commands sent to BLE service 0000190b-0000-1000-8000-00805f9b34fb. On android one can use [Serial Bluetooth Terminal](https://play.google.com/store/apps/details?id=de.kai_morich.serial_bluetooth_terminal) app, it allows custom settings of service ids.

### AT Commands
Constants for "Band_521" protocol are defined inside  class com.desay.dsbluetooth.data.cmd.BandCommandB521. 
```
CMD_ACT = "AT+ACT"
CMD_AGE = "AT+AGE"
CMD_ALARM = "AT+ALARM"
CMD_ALARM2 = "AT+ALARM2"
CMD_ALERTDISTANCE = "AT+ALERTDISTANCE"
CMD_ALERTTYPE = "AT+ALERTTYPE"
CMD_ANCS = "BT+IOS"
CMD_ANCS_SET = "AT+ANCS"
CMD_ANTILOST_SET = "AT+ANTI_LOST"
CMD_ANTISTATUS = "AT+BONDSTATUS"
CMD_AT_TEST = ""
CMD_BIND = "AT+BOND"
CMD_BP = "NT+BP"
CMD_BP_SET = "AT+BP"
CMD_BRIGHT = "AT+CONTRAST"
CMD_CAL = "NT+CAL"
CMD_CAL_DC = "AT+CALDC"
CMD_CAPCAL = ""
CMD_DATA = "AT+DATA"
CMD_DEST_SET = "AT+DEST"
CMD_DISPLAY = "AT+DISMOD"
CMD_FINDPHONE = "NT+BEEP"
CMD_FINDPHONE_SET = "AT+FINDPHONE"
CMD_FIND_BAND = "AT+FINDBT"
CMD_GENDER = "AT+SEX"
CMD_GET_POWER = "AT+BATT"
CMD_GET_SN = "AT+SN"
CMD_GSENSOR = "AT+GSENSOR"
CMD_HEARTRATE = "NT+HEART"
CMD_HO = "NT+HO"
CMD_HRALERTM = "AT+HRALERTM"
CMD_HRALERTS = "AT+HRALERTS"
CMD_HRMONITOR = "AT+HRMONITOR"
CMD_LAN_SET = "AT+LAN"
CMD_MODEL_PARA = "AT+MODEL"
CMD_MOTOR = "AT+MOTOR"
CMD_MOTOR_ON = ""
CMD_MUSICCRL_SET = "AT+MUSIC"
CMD_MUSICPLY = "AT+MUSICPLY"
CMD_NEXTMUSIC = "NT+MUSICNEXT"
CMD_NOSLEEP = "AT+NOSLEEP"
CMD_NOSLEEPAUTO = "NT+NOSLEEP"
CMD_OFF = "AT+OFF"
CMD_PACE = "AT+PACE"
CMD_PAI = "AT+PAI"
CMD_PAIH = "AT+PAIH"
CMD_PAIL = "AT+PAIL"
CMD_PAIT = "AT+PAIT"
CMD_PAUSEMUSIC = "NT+MUSICPAUSE"
CMD_PLAYMUSIC = "NT+MUSICON"
CMD_PREMUSIC = "NT+MUSICPRE"
CMD_PUSH = "AT+PUSH"
CMD_REBOOT = "BT+RESET"
CMD_REMOTE_CAMERA = "AT+CAMERA"
CMD_RESET = "BT+REC"
CMD_RESTMODE = "AT+REST"
CMD_SEDENTARY = "AT+SIT"
CMD_SLEEPTIME = ""
CMD_SOS = "NT+SOS"
CMD_SPE_RUN = "AT+RUN"
CMD_SPORTINFO = "AT+RD"
CMD_STEPSTO = "AT+STEPSTORE"
CMD_STOPMUSIC = "NT+MUSICOFF"
CMD_SYNC_SHOW = "AT+SYN"
CMD_TAKE_PHOTO = "NT+CAMERA"
CMD_TEST_HEARTRATE = "AT+HEART"
CMD_TIME = "AT+DT"
CMD_TIMEFORMAT = "AT+TIMEFORMAT"
CMD_TIMEZONE = "AT+TIMEZONE"
CMD_TOPACE = "NT+TOPACE"
CMD_TOPAI = "NT+TOPAI"
CMD_UNIT_SET = "AT+UNITS"
CMD_UPGB = "BT+UPGB"
CMD_UPSTEP = "AT+TOPACE"
CMD_USER_HEIGHT = "AT+HEIGHT"
CMD_USER_INFO = "AT+USER"
CMD_USER_NAME = "AT+NAME"
CMD_USER_SEX = "AT+SEX"
CMD_USER_WEIGHT = "AT+WEIGHT"
CMD_VER = "BT+VER"
CMD_WEATHER = "AT+AQT"
CMD_WRISTINGTIME = "AT+HANDSUP"
```

Also when checking firmware binary there are also few others, some of them duplicating same features in different way or having similar but different results (eg. AT/BT+VER return different version strings - app vs bootloader version?)

```
AT+ACCEL
AT+VER
BT+VER
BT+RELSEDATE
AT+FIFO
BT+DEVICE
BT+UART
BT+MAC
BT+STEP
AT+BOND
AT+NAME
AT+PWD
AT+SN
AT+POWER
AT+ZI
AT+LAN
AT+SLPTIME
AT+CALDC
AT+MFG
AT+CAPCAL
AT+ANCS
AT+RESETREAS
AT+READDATA
```






