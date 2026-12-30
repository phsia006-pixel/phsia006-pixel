![Peter Hsia · Electrical Engineering · UC Riverside](circuit-board.svg)

I'm an electrical engineering senior at **UC Riverside**. I design circuits and write firmware for devices that have to work with limited power or memory. My interests include power electronics, embedded systems and machine learning for industrial monitoring.

**Email** · [peter.hsia@email.ucr.edu](mailto:peter.hsia@email.ucr.edu)

## Current work

### AeroHelio · Solar and wind charging
*Senior design at UC Riverside*

Our goal is to **keep a phone charging over USB-C as sunlight and wind change**. We’re designing the charger to use solar and wind power first, store surplus energy in a backup battery and draw from it when the phone needs more power than the panel and turbine can supply.

I work on power distribution and battery charging. I’m using INA226 voltage and current measurements to control the backup battery’s charging current through an ESP32-S3. I also built a local Wi-Fi link that sends the iPhone’s battery percentage to the ESP32-S3. I’m combining those updates with measured charging power to estimate how long the phone will take to charge.

[Contact me about the AeroHelio design and project report](mailto:peter.hsia@email.ucr.edu?subject=AeroHelio%20senior%20design%20project)

### TinyML · REMIND Lab
*Fault detection under changing operating conditions*

A healthy bearing can sound different when a motor speeds up. Our goal is to **help a small embedded device distinguish a change in operating conditions from a developing fault**. We’re exploring when the device should adapt its classifier and how to do that within tight memory and power limits without retraining the whole network.

I compared how L1 and Taylor pruning affect model size, accuracy and inference time. Now I’m testing how quickly we can detect shifts in bearing vibration and machine audio using hyperdimensional computing. I track both detection delay and false alarms to see when the model’s warning is worth acting on.

**Manuscript in preparation** · *Robust TinyML Fault Diagnosis Under Real-World Distribution Shifts*  
[Contact me about the manuscript](mailto:peter.hsia@email.ucr.edu?subject=TinyML%20research%20manuscript)

### Integrated circuit layout · Independent work

I’ve laid out CMOS inverters and NAND gates, checked design rules and verified each layout against its schematic. I’m interested in how routing and parasitic capacitance affect switching time.

## Public projects

| Project | What I built |
|:---|:---|
| [**Arduino arcade game**](https://github.com/phsia006-pixel/Arduino-Flappy-Bird-Embedded-Game) | A cooperative scheduler handles joystick input, collision detection and updates to two displays on an Arduino Uno. [Watch the demo](https://youtube.com/shorts/nfpVYXf57Rs) |
| [**NBA player roles**](https://github.com/phsia006-pixel/NBA-Player-Role-Classification) | A classifier that uses per-36-minute statistics to identify playing styles, from playmakers to defensive anchors. |

## Tools I use

**Firmware and analysis** &nbsp; C/C++ · Python · MATLAB · SPI · I²C  
**Circuit design and verification** &nbsp; Synopsys Custom Compiler · IC Validator · HSPICE · LTspice
