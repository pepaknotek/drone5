# drone5 flight controller: what I built and why

December 19, 2026

## What a flight controller does

The flight controller (FC) is the drone’s brain: a small 30.5 × 30.5 mm board that keeps the drone stable and turns the pilot’s stick movements into motor speeds. A quadcopter has no wings and no balance of its own, so without the FC it would flip over within a fraction of a second.

It runs one loop thousands of times per second:

1. **Measure.** The gyroscope reports how fast the drone is rotating on each axis (roll, pitch, yaw).
2. **Compare.** The FC compares that with what the pilot asks for through the radio receiver.
3. **Correct.** A PID controller works out how much faster or slower each motor must spin to close the difference.
4. **Command.** The FC sends the four motor speeds to the ESC (electronic speed controller), which drives the motors.

Besides flying, the FC also measures battery voltage and current, logs flight data, puts text (voltage, flight time) into the video picture, and talks to the GPS, the video transmitter, LEDs and a buzzer.

## What makes it a “Betaflight FC”

Betaflight is free, open-source firmware for FPV drones, tuned for fast, precise, hand-flown flying (freestyle and racing). A “Betaflight FC” is not special hardware: it is any board whose processor and pin connections Betaflight knows how to use.

What Betaflight needs from the hardware:

- **A supported processor:** an STM32 F4, F7 or H7 chip. We use the STM32F405, the most common one.
- **A supported gyro on SPI:** we use the ICM-42688-P, a current low-noise gyro.
- **A known pin map:** Betaflight describes each board in a small text file (a “target” or config) that says which pin does what: which pin drives motor 1, which UART goes to the receiver, and so on. Our FC copies the pin map of an existing commercial board (Foxeer F405 V2), so its ready-made config works on our board without writing any firmware.
- **USB:** to flash the firmware and set it up with Betaflight Configurator on a PC.

### Compared with other flight-controller firmware

| Firmware | Made for | Typical hardware |
| --- | --- | --- |
| Betaflight | Manual FPV flying: freestyle, racing, lowest delay | STM32 F4/F7/H7, small 30.5 or 20 mm boards |
| INAV | FPV with GPS navigation: return home, waypoints, planes | Same boards as Betaflight (it started as a fork of the same code) |
| ArduPilot | Autonomous missions, mapping, rovers, boats, large drones | Bigger processors (mostly H7) with more memory |
| DJI, other closed systems | Ready-to-fly consumer drones | Their own hardware, not open |

The hardware of all open firmwares is very similar. With the right config our board could also run INAV. It is a Betaflight FC because it was designed around Betaflight’s pin map and its needs (fast gyro on SPI, many UARTs, analog OSD chip).

## Our FC at a glance

![drone5 FC block diagram: power on the left, data on the right](img/fc-block-diagram.png)

Power flows down the left side, from the battery to three regulators. Data flows between the processor and everything on the right.

### The main decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Board size | 30.5 × 30.5 mm, 4 layers | Standard mounting for a 5-inch frame; 4 layers give a solid ground plane for low noise |
| Battery | 6S (up to 25.2 V) | Standard for 5-inch freestyle: more power, less current |
| Processor | STM32F405 | Most common Betaflight chip, cheap, enough UARTs |
| Gyro | ICM-42688-P on SPI | Low noise, current Betaflight favourite |
| Video | Analog OSD and switchable 10 V for DJI O4 | Start with cheap analog, move to digital DJI later on the same board |
| Receiver | ELRS on a UART | The RadioMaster Pocket radio already speaks ELRS |
| ESC | Bought 4-in-1 ESC on an 8-pin cable | Get flying first; own ESC is the next project |
| Pin map | Copied from Foxeer F405 V2 | Betaflight’s existing config works unchanged |

## The schematic, sheet by sheet

The schematic is split into five sheets. They connect to each other through named labels: the same name on two sheets is the same wire.

### 1. MCU: the brain

- **STM32F405** processor (168 MHz), where Betaflight runs.
- **One 100 nF capacitor per power pin, plus 4.7 µF:** each is a small local energy store, so the supply does not dip when the chip switches.
- **2.2 µF on VCAP1/VCAP2:** stabilise the chip’s internal 1.2 V core regulator. Without them it does not start.
- **Ferrite + capacitors on VDDA:** a clean supply for the analog-to-digital converter that measures battery voltage and current.
- **8 MHz crystal:** an exact clock, needed for USB.
- **BOOT and RESET buttons:** BOOT forces the chip into its built-in bootloader, so the firmware can always be reflashed over USB.
- **USB-C** with 5.1 k resistors on CC (tells the PC “I am a device”) and an ESD protection chip against static discharge.
- **Status LEDs** and a label on every used pin, following the Betaflight pin map.

### 2. Sensors

- **Gyroscope ICM-42688-P on SPI1:** the most important sensor. It measures rotation thousands of times per second.
- **16 MB flash W25Q128 on SPI2:** the “blackbox”, a flight recorder used to tune the drone.
- **Barometer DPS310 on I2C (footprint only, not fitted on v1):** measures air pressure, i.e. altitude.
- **I2C pull-up resistors** for the GPS compass.

### 3. Power

The battery is 6S (6 lithium cells, 22 to 25.2 V). Every chip on the board needs a lower, steady voltage.

| Block | From | To | Why |
| --- | --- | --- | --- |
| TVS diode + input capacitors | Battery | Battery | Catches voltage spikes from the motors |
| Buck converter LMR33630 | 25 V | 10 V, 2 A | Video transmitter or DJI O4 air unit. Can be switched off by the FC |
| Buck converter LMR33630 | 25 V | 5 V | Receiver, GPS, camera, LEDs, buzzer |
| LDO regulator AP2112K | 5 V | 3.3 V | Processor and sensors: very clean, low noise |
| Schottky diode | USB 5 V | 5 V | Powers the board from USB on the bench, without feeding back into the PC |
| Polyfuses | 10 V, 5 V | Connectors | A short in a cable cuts power instead of destroying the regulator |
| Divider 10 k / 1 k | Battery | Processor ADC | Scales 25 V down to 2.3 V so the FC can measure battery voltage |

A buck converter is a switching regulator: about 90 % efficient. A linear regulator dropping 25 V to 10 V at 2 A would turn 30 W into heat. The extra LDO for 3.3 V is there because the gyro and the processor’s measurements are sensitive to the buck’s switching noise.

### 4. OSD: text in the analog video

- **AT7456E** OSD chip, on SPI3. The camera’s video goes in, the same video with Betaflight’s text (battery voltage, flight time, warnings) comes out to the video transmitter.
- **Ferrite + 10 µF + 3 × 100 nF** on its supply: buck noise would otherwise show as stripes in the picture.
- **27 MHz crystal:** exact timing for the video lines.
- **75 Ω to ground and 100 nF in series** on the video input: correct signal level (1 V) and the DC offset removed.

With the DJI O4 digital system the OSD chip is not used (DJI draws its own OSD), but the board supports both.

### 5. Connectors

- **ESC (8-pin JST-SH):** battery power in, current sensor, ESC telemetry, motors 1 to 4.
- **DJI O4 (6-pin JST-SH):** 10 V and a UART for the digital video system.
- **GPS (6-pin JST-SH):** 5 V, UART and I2C for the compass.
- **Solder pads:** ELRS receiver, analog camera (with its own ferrite filter), analog VTX with SmartAudio, LED strip, spare motors 5 to 8, spare UARTs, servo, RSSI, and SWD debug pads.
- **Buzzer driver:** an NPN transistor, because a processor pin cannot supply the buzzer’s 30 mA.

## What I learned while drawing it

Each sheet was reviewed after drawing, and the review caught real mistakes before any board was made:

- **Battery divider wired to the wrong net.** The bottom of the 10 k / 1 k divider went to the current-sensor label instead of ground. On a real board that would have put up to 25 V on a processor pin, which can destroy it.
- **“+3.3V” is not “+3V3”.** Two power symbols with slightly different names are two separate nets. A pull-up resistor was connected to nothing.
- **Missing capacitors after a ferrite.** A ferrite alone filters nothing: it needs a capacitor behind it to send the noise somewhere.
- **PWR\_FLAG.** When power reaches a net through a passive part (a fuse, a ferrite), KiCad’s Electrical Rules Check (ERC) cannot tell that power is there. A PWR\_FLAG marks it.
- **Not every ERC warning is a mistake.** Some pins are tied to ground or 3.3 V on purpose, as the datasheet asks. Those warnings are checked and excluded.

The final schematic passes ERC with no errors or warnings.

## Presentation text (about 3 minutes)

I am building a 5-inch FPV racing and freestyle drone from scratch, and the first part I designed myself is the flight controller: the board that keeps the drone in the air.

A quadcopter is unstable by nature. Without constant correction it flips over in a fraction of a second. The flight controller fixes that. Thousands of times per second it reads a gyroscope, compares the drone’s rotation with what I ask for on my radio, and tells each of the four motors how fast to spin.

I designed my board for Betaflight, the open-source firmware most FPV pilots use. Betaflight does not need special hardware. It needs a known processor, a fast gyro and a fixed map of which pin does what. I used an STM32F405 processor and an ICM-42688-P gyro, and I copied the pin map of an existing commercial board. That means Betaflight runs on my board with no firmware changes at all.

I drew the schematic in KiCad, in five parts:

- **The processor**, with its support parts: a crystal for exact timing, decoupling capacitors next to every power pin, and USB-C with protection against static.
- **The sensors:** the gyro, a 16 MB flight recorder for tuning, and space for a barometer.
- **Power.** The drone runs on a 6-cell battery of up to 25 V. Two switching regulators make 10 V for the video system and 5 V for the accessories. A third, linear regulator makes a very clean 3.3 V for the processor and gyro, because they are sensitive to noise. Fuses and a surge diode protect the board.
- **The OSD chip,** which writes battery voltage and flight time into the analog video picture.
- **The connectors:** the motor controller, the DJI digital video unit, GPS, the radio receiver, camera, video transmitter, LED strip and buzzer.

The board supports both analog video, which I will start with, and the DJI O4 digital system I plan to move to later. The FC can even switch the video transmitter’s power off on the bench so it does not overheat.

While drawing it I made real mistakes, and the reviews caught them. The worst one would have put the full battery voltage on a processor pin. Finding those on paper instead of on a burnt board is the point of a careful schematic. The finished schematic passes KiCad’s electrical rules check with no errors.

Next, I will lay out the 4-layer, 30.5 × 30.5 mm printed circuit board, have it made, solder it and fly it. After that, I want to design my own motor controller (ESC) too.

## Glossary

| Term | Meaning |
| --- | --- |
| FC | Flight controller, the drone’s brain board |
| ESC | Electronic speed controller: turns the FC’s commands into power for the motors |
| Betaflight | Open-source firmware for FPV flight controllers |
| Gyro | Sensor that measures rotation speed on three axes |
| PID | The control loop that turns “error” into motor corrections |
| MCU | Microcontroller: the processor (here STM32F405) |
| UART | Simple two-wire serial link (TX sends, RX receives); used for the receiver, GPS, VTX, DJI |
| SPI | Fast four-wire link to chips on the board (gyro, flash, OSD) |
| I2C | Slow two-wire link for sensors (barometer, GPS compass) |
| OSD | On-screen display: text drawn into the video |
| VTX | Video transmitter |
| ELRS | ExpressLRS, the radio-control link between the pilot’s radio and the receiver |
| 6S | Battery of 6 lithium cells in series, 22.2 V nominal, 25.2 V full |
| Buck converter | Efficient switching regulator that lowers voltage |
| LDO | Low-dropout linear regulator: less efficient, but very clean output |
| Decoupling capacitor | Small capacitor next to a chip’s power pin; a local energy store against fast dips |
| Ferrite bead | Part that passes DC but turns high-frequency noise into heat |
| Polyfuse | Resettable fuse: cuts current on a short, recovers when it cools |
| TVS diode | Surge protection: conducts only when the voltage spikes too high |
| Global label | KiCad label that connects every point with the same name across all sheets |
| ERC | Electrical Rules Check: KiCad’s automatic check of the schematic |
| PWR\_FLAG | KiCad marker telling ERC that a net really is powered |
| JST-SH | Small 1 mm-pitch connector used across FPV gear |
| SWD | Debug and programming interface of STM32 chips |
