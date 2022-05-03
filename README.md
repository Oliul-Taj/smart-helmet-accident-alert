# Smart Helmet with Accident Alert

A motorbike helmet that notices a crash and calls for help. A vibration sensor in the helmet detects a hard impact, the microcontroller reads the rider's position from a GPS module, and a SIM800L GSM module sends the location by SMS to saved contacts. I helped with the circuit and PCB.

Built in May 2022.

The source code and project documents are not public because this work was done for someone else. This repo only shows what the project does, my part in it and some images.

![Schematic](images/schematic.png)

## Hardware
- ATmega8L microcontroller with 16 MHz crystal
- Vibration (impact) sensor
- SIM800L GSM module for SMS alerts
- GPS module for location
- HC-05 Bluetooth module
- L7805 regulator from a 9 V supply, status LEDs

![PCB](images/pcb.png)
