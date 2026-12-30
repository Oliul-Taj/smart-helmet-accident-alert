# Smart Helmet with Accident Alert

![MCU](https://img.shields.io/badge/MCU-ATmega8L-00979D)
![Connectivity](https://img.shields.io/badge/Modules-GPS%20%2B%20SIM800L%20GSM%20%2B%20HC--05-0a66c2)
![Type](https://img.shields.io/badge/Type-Hardware%20Showcase-orange)

A motorbike helmet that detects a crash and calls for help. A vibration sensor detects a hard impact, the microcontroller reads the rider's location from a GPS module, and a SIM800L GSM module sends the coordinates by SMS to saved contacts. It was a team project led by Samin Yeasir Hasan; I worked on it as a collaborator and helped with the circuit and PCB.

Built in May 2022.

> The firmware source code is not public. This repo is a showcase of what the project does, my part in it, and hardware/system diagrams.

<p align="center">
  <img src="images/schematic.png" width="760" alt="Smart Helmet circuit schematic">
</p>

## Status and comparison

- **Status:** Completed hardware prototype and design documentation; not deployed as a public service.
- **Collaboration:** Collaboration is invited — open an issue or pull request, or reach out via my [GitHub profile](https://github.com/Oliul-Taj).
- **Comparison:** Unlike smartphone-dependent crash sensors such as [Specialized ANGi](https://www.specialized.com/us/en/angi), this ATmega8L design integrates a vibration sensor, GPS receiver, and SIM800L GSM module directly on the helmet PCB so crash coordinates are sent via standalone SMS without requiring a paired phone app or mobile data.

## Hardware
- ATmega8L microcontroller with 16 MHz crystal
- Vibration (impact) sensor
- SIM800L GSM module for SMS alerts
- GPS module for location
- HC-05 Bluetooth module
- L7805 regulator from a 9 V supply, status LEDs

<p align="center">
  <img src="images/pcb.png" width="680" alt="Smart Helmet PCB layout">
</p>

## How it works
1. The rider turns the system on with the start button, and the helmet continuously monitors the vibration (crash) sensor and GPS module.
2. If the sensor detects a hard impact, the helmet sounds an alarm for 10 seconds and gives the rider a chance to reset it so false alarms do not trigger an alert.
3. If nobody resets it, the GSM module sends the rider's GPS location by SMS to relatives and the nearest hospital, and the data also goes to a phone app for the family.
4. The helmet runs from a rechargeable Li-ion battery, with optional wireless charging.

## Diagrams
- [Flowchart and system block diagram (PDF)](docs/smart-helmet-flowcharts.pdf)

| Accident detection flowchart | System block diagram |
|---|---|
| ![](images/accident-detection-flowchart.png) | ![](images/system-block-diagram.png) |

## Team
- **Lead:** Samin Yeasir Hasan
- **Collaborator:** Mir Oliul Pasha Taj

## Repository structure
```text
├── docs/
│   └── smart-helmet-flowcharts.pdf
├── images/
│   ├── schematic.png
│   ├── pcb.png
│   ├── accident-detection-flowchart.png
│   └── system-block-diagram.png
└── README.md
```
