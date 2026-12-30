![Peter Hsia · Electrical Engineering · UC Riverside](circuit-board.svg)

I'm an electrical engineering senior at **UC Riverside**. I design circuits and write firmware for devices that have to work with limited power or memory. My interests include power electronics, embedded systems and machine learning for industrial monitoring.

**Project and manuscript inquiries** · `hsiapeter6@gmail.com`

## Current work

### AeroHelio · Solar and wind charging
*Senior design at UC Riverside*

We’re refining **AeroHelio’s charging algorithm** to keep a phone charging over USB-C as sunlight and wind change. The algorithm gives the phone priority, uses surplus solar and wind power to charge the backup battery and draws from the battery when generation falls short.

I helped design the power distribution circuit and built the Wi-Fi link that sends an iPhone’s battery percentage to the ESP32-S3. We use INA226 voltage and current readings to calculate how much power is available. I’m refining the charging-time estimate so it updates as the power reaching the phone and its battery percentage change.

### TinyML · REMIND Lab
*Fault detection under changing operating conditions*

We’re developing **a lightweight model that decides when to adjust a fault classifier’s predictions**. It compares incoming signals with reference patterns to recognize changes in operating conditions, such as a motor changing speed. Our goal is to keep fault detection accurate on a small embedded device without retraining the entire network.

I compared how L1 and Taylor pruning affected model size, accuracy and inference time, then completed a nine-step study of bearing vibration and machine audio using hyperdimensional computing. We found that even when we couldn’t accurately reconstruct the original waveform, the recovered features still helped us identify how the signal had changed.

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
