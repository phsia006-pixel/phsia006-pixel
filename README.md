![Peter Hsia · Electrical Engineering · UC Riverside](circuit-board.svg)

I'm an electrical engineering senior at **UC Riverside**. I design circuits and write firmware for devices that have to work with limited power or memory. My interests include power electronics, embedded systems and machine learning for industrial monitoring.

**Project and manuscript inquiries** · `hsiapeter6@gmail.com`

## Current work

### AeroHelio · Solar and wind charging
*Senior design at UC Riverside*

AeroHelio is a **portable off-grid charging system** that combines a sun-tracking solar panel, a wind turbine and battery storage. Our goal is to keep devices charging reliably as sunlight and wind change. The system uses renewable power first, stores surplus energy and draws on the backup battery when demand exceeds generation.

I designed the **solid-state power distribution system** and the **battery charging circuit**, which uses a programmable buck-boost regulator. I’m developing the **charging algorithm** to direct surplus power to the backup battery and update the connected device’s estimated time to full charge as power availability changes.

### TinyML · REMIND Lab
*Fault detection under changing operating conditions*

Our goal is to **maintain fault classification accuracy under distribution shift** on devices with limited memory and power. Changes in motor speed or load can alter a machine’s vibration and sound even when its health stays the same. We study how to recognize these shifts and decide when to adjust predictions without retraining the entire network.

I evaluated **L1 and Taylor pruning** and completed a nine-step study of bearing vibration and machine audio using **hyperdimensional computing**. With **Professor Fatemeh (Maral) Asgarinejad**, I’m developing a lightweight model that detects shifts in short segments of sensor data. We’re also exploring whether **PIONEER**, a method she co-developed, can reduce the size of the hypervectors through learned projections while preserving classification accuracy.

**Manuscript in preparation** · *Robust TinyML Fault Diagnosis Under Real-World Distribution Shifts*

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
