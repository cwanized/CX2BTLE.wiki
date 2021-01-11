# Overview
![CX2BTLE Overview drawing](https://github.com/cwanized/CX2BTLE/blob/main/_Assetts/Figures/Overview/Folie1.PNG?raw=true)
CX2BTLE consists of 2 boards, each containing a ESP32 microcontroller. ESP32 is choosen due to the ingegrated Wifi & Bluetooth stack.


## CXBTLE_A
![CX2BTLE Overview drawing](https://github.com/cwanized/CX2BTLE/blob/main/_Assetts/Figures/Overview/Folie2.PNG?raw=true)
Variant A represents the the board that connects to the console (Atari and compatibles like Commodore 65)
ESP32 acts as BTLE-Server


## CXBTLE_B
Variant B is the module where the peripherals will be connected, such as the original CX40 Atari joystick. Which devices will be supported is still under investigations
ESP32 acts as BTLE-Client