![Peter Hsia · Electrical Engineering · UC Riverside](header.svg?v=f22bca4)

I'm an electrical engineering senior at **UC Riverside**. I design circuits and write firmware for devices that have to work with limited power or memory. Right now, I’m working on a solar and wind charger and studying how to detect changes in industrial machines by listening to them.

## Current work

**AeroHelio  ·  Solar and wind charging**

For my senior design project, I’m building the power distribution and battery charging circuitry for a portable charger. An ESP32-S3 reads voltage and current from INA226 sensors. I’m using those measurements to adjust the battery charging current as the available power and the phone’s demand change.

**TinyML  ·  REMIND Lab**

I study how changes in motor speed, load and machine sound affect fault detection. I started by pruning neural networks and measuring the tradeoff between model size, accuracy and inference time. Now I’m testing how quickly a model can detect a change without raising false alarms.

**Integrated circuit layout  ·  Independent work**

I’ve laid out CMOS inverters and NAND gates, checked design rules and verified each layout against its schematic. I’m interested in how routing and parasitic capacitance affect switching time.

## Public projects

| Project | What I built |
|:---|:---|
| [**Arduino arcade game**](https://github.com/phsia006-pixel/Arduino-Flappy-Bird-Embedded-Game) | A cooperative scheduler handles joystick input, collision detection and updates to two displays on an Arduino Uno. [Watch the demo](https://youtube.com/shorts/nfpVYXf57Rs) |
| [**NBA player roles**](https://github.com/phsia006-pixel/NBA-Player-Role-Classification) | A classifier that uses per-36-minute statistics to identify playing styles, from playmakers to defensive anchors. |

## Tools I use

**Firmware and analysis** &nbsp; C/C++ · Python · MATLAB · SPI · I²C  
**Circuit design and verification** &nbsp; Synopsys Custom Compiler · IC Validator · HSPICE · LTspice
