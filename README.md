![Peter Hsia · Electrical Engineering · UC Riverside](circuit-board.svg)

I'm an electrical engineering senior at **UC Riverside**. I design circuits and write firmware for devices that have to work with limited power or memory. My interests include power electronics, embedded systems and machine learning for industrial monitoring.

**Project and manuscript inquiries** · `hsiapeter6@gmail.com`

## Current work

### AeroHelio · Solar and wind charging
*Senior design at UC Riverside*

AeroHelio is a **portable off-grid charging system** that combines a sun-tracking solar panel, a wind turbine and a backup battery. Our goal is to keep a phone charging steadily over USB-C as weather conditions change. The system uses renewable power first, stores surplus energy and draws from the battery when sunlight or wind falls short.

I co-designed the **solid-state power distribution system** and designed the battery charging circuit around a programmable buck-boost regulator. I’m now refining the **charging algorithm** that adjusts the backup battery’s charging current based on how much power remains after supplying the phone. I’m also improving how we estimate the phone’s time to full charge as its charging power varies.

### TinyML · REMIND Lab
*Fault detection under changing operating conditions*

A change in motor speed can alter a healthy machine’s vibration enough to trigger a false alarm. Our research focuses on **reliable fault diagnosis under distribution shift**. We want small embedded devices to distinguish changes in operating conditions from developing faults without having to retrain the entire neural network.

I evaluated how **L1 and Taylor pruning** affected model size, accuracy and inference time. I then completed a nine-step study using **hyperdimensional computing** to detect shifts in bearing vibration and machine audio. I’m now developing a lightweight model that compares incoming signals with reference patterns to decide when to adjust the fault classifier’s predictions.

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
