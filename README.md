# Smart Helmet with Accident Alert

A motorbike helmet that notices a crash and calls for help. A vibration sensor in the helmet detects a hard impact, the microcontroller reads the rider's position from a GPS module, and a SIM800L GSM module sends the location by SMS to saved contacts. It was a team project led by Samin Yeasir Hasan. I worked on it as a collaborator and helped with the circuit and PCB.

Built in May 2022.

The firmware source code is not public. This repo is a showcase of what the project does, my part in it and some images.

![Schematic](images/schematic.png)

## Hardware
- ATmega8L microcontroller with 16 MHz crystal
- Vibration (impact) sensor
- SIM800L GSM module for SMS alerts
- GPS module for location
- HC-05 Bluetooth module
- L7805 regulator from a 9 V supply, status LEDs

![PCB](images/pcb.png)

## How it works
1. The rider turns the system on with the start button, and the helmet keeps watching the vibration (crash) sensor and the GPS module.
2. If the sensor detects a hard impact, the helmet sounds an alarm for 10 seconds and gives the rider a chance to reset it, so a false alarm does not send an alert.
3. If nobody resets it, the GSM module sends the rider's GPS location by SMS to relatives and to the nearest hospital, and the data also goes to a phone app for the family.
4. The helmet runs from a rechargeable Li-ion battery, with optional wireless charging.

## Diagrams
- [Flowchart and system block diagram (PDF)](docs/smart-helmet-flowcharts.pdf)

| Accident detection flowchart | System block diagram |
|---|---|
| ![](images/accident-detection-flowchart.png) | ![](images/system-block-diagram.png) |

## Team
- Lead: Samin Yeasir Hasan
- Collaborator: Mir Oliul Pasha Taj
