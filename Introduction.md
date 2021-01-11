# Overview
![CX2BTLE Overview drawing](https://github.com/cwanized/CX2BTLE/blob/main/_Assetts/Figures/Overview/Folie1.PNG?raw=true)
CX2BTLE consists of 2 boards, each containing a ESP32 microcontroller. ESP32 is choosen due to the ingegrated Wifi & Bluetooth stack.


## CX2BTLE_A
![CX2BTLE Overview drawing](https://github.com/cwanized/CX2BTLE/blob/main/_Assetts/Figures/Overview/Folie2.PNG?raw=true)
Variant A represents the the board that connects to the console (Atari and Compatibles like Commodore 64)

### Interfaces 

#### D-SUB9 Connector
Connect Atari or compatible devices

#### Bluetooth LE - SERVER
ESP32 acts as BTLE-SERVER

Primarly used to be paired with _B-Board.
If possible: Pair XBOX/PS/Any Bluetooth controller/PAD with _A-Board.


#### Dipswitch DP1
Used to select channel 1*4  (must correspond to _B-Board)

* 00 = Channel 1
* 01 = Channel 2
* 10 = Channel 3
* 11 = Channel 4

#### Pushbutton BTN1
* 1 x Long = initate Pairing sequence with _B-Board

* 1 x short =  Soft-reset

* 3 x short = Start Wifi-Module, manual config mode (e.g. if its not possible to autodetect which controller type (Atari, Sega etc) is connected. Will start ESP32's internal Webserver, aquires IP by DHCP and provides webportal to configure advanced settings. 

* During "normal operation" Wifi is not required / used to save battery life.

* Might be used for advanced debugging information / Flashing of ESP32

### Powersupply
5V powered by Atari

## CX2BTLE_B
Variant B is the module where the peripherals will be connected, such as the original CX40 Atari joystick. Which devices will be supported is still under investigations

### Interfaces 

#### D-SUB9 Connector
Connect Atari CX40 or compatible peripherals

#### Bluetooth LE - SERVER
ESP32 acts as BTLE-SERVER

#### Dipswitch DP1
Used to select channel 1*4 (must correspond to _A-Board)

* 00 = Channel 1
* 01 = Channel 2
* 10 = Channel 3
* 11 = Channel 4

#### Pushbutton BTN1
* 1 x Long = initate Pairing sequence with _A-Board

* 1 x short =  Soft-reset

* 3 x short = Start Wifi-Module, manual config mode (e.g. if its not possible to autodetect which controller type (Atari, Sega etc) is connected. Will start ESP32's internal Webserver, aquires IP by DHCP and provides webportal to configure advanced settings

* During "normal operation" Wifi is not required / used to save battery life.

* Might be used for advanced debugging information / Flashing of ESP32

### Powersupply
3-5V /tbd) powered by cell battery