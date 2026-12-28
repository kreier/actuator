# Robot actuator module

![GitHub License](https://img.shields.io/github/license/kreier/actuator)
![GitHub Release](https://img.shields.io/github/v/release/kreier/actuator)

The actuator or servomotor consists of 3 main parts:

1. [Gearbox](gearbox/) with reduction ratio 33.6:1
2. A brushless motor (BLDC)
3. [Driver board](driverboard/) with encoder, temperature sensor, ESC driver, MCU with interface, and status LED

![Exploded view INNFOS](pic/exploded.jpg)

To be operational we need 3 more things:

- A power supply 24V 20A 480W with emergency power off
- ECB (Ethernet to CAN bridge), bus logic *(planned — directory not yet created)*
- A communication protocol for the CAN bus

Together it looks like this:

![All components needed](pic/all_components.jpg)

While the BLDC, power supply, and emergency power off can be bought, the ECB still has to be designed. The communication protocol can be adapted from INNFOS. A suitable compact gearbox is currently being prototyped in [the gearbox folder](gearbox/).

Additional notes live in [investigation/](investigation/) and [calculations/](calculations/).

## 1. Gearbox

2-stage epicyclic (planetary) gearbox with sun 1M10T, planets 1M19T, and ring 1M48T for a reduction ratio of 5.8:1 per stage (`1 + 48/10`). Two stages give `5.8² = 33.64:1` (≈ 33.6:1). More details are in [the gearbox folder](gearbox/).

## 2. Brushless motor

Preliminary specifications and test data for the 5010 BLDC motor are documented in [calculations/](calculations/). Power-to-weight comparisons against stepper motors are tracked in [investigation/](investigation/).

## 3. Driver board

I looked at John Lauer's design and, while I like the ESP32, I plan to start with the STM32F103C8T6 "Blue Pill" since it natively supports CAN, is 32-bit, and can be updated over micro-USB.

The encoder should be integrated on this board. A magnetic encoder such as the AS5600 (12-bit, ~\$5) or AS5048A (14-bit, ~\$13) combined with the 33.6:1 gearbox (~5 bits) gives ~17-bit (AS5600) to ~19-bit (AS5048A) effective resolution at the output. With a 19-bit resolution, one step is `360° / 524288 ≈ 0.04 arcmin` (2.47 arcsec) — far finer than a typical 18 arcmin gearbox backlash. More details, connector options, and pinouts are in [driverboard/](driverboard/).

## 4. Power supply

Not much to write. Got a 24V supply for \$10 in Ho Chi Minh City. The emergency power off switch was another \$5 from AliExpress.

## 5. ECB (Ethernet to CAN bridge)

Planned — design and documentation are not yet started.

## 6. Communication protocol for CAN bus

Planned — to be modeled after the INNFOS CAN communication protocol.

## Background

This work is inspired by the INNFOS SCA QDD Lite-NE30-36 robot actuator (formerly documented on `wiki.innfos.com`) and [John Lauer's Chilipeppr robot actuator](https://github.com/chilipeppr/robot-actuator-esp32-v8). The goal is a general-purpose robot actuator with:

- Planetary gearbox for high torque (harmonic drive also considered)
- Brushless motor for high power in a small space
- Embedded control unit
- Single connector for power and signal, plus 1 daisy-chain outlet

It won't be as compact as an industrial unit, but aims to be reproducible in the price range of the [Kickstarter campaign](https://www.kickstarter.com/projects/1383636492/the-smallest-servomotor-robotic-arm) (\$99 for one Lite-NE30-36 actuator). INNFOS has 70 people full time in R&D for their actuators, so that's an ambitious target for a weekend project.

## System Overview

The components for INNFOS and Chilipeppr indicate the sections needed for a complete system:

![Exploded view INNFOS](pic/exploded.jpg)

Actuator module:

1. Gearbox with reduction ratio 33.6:1 (earlier target: 40:1)
2. Brushless motor (BLDC)
3. Controller board with motor driver and encoder
4. Power and data interface, temperature sensor, and status LED

External infrastructure:

5. Power supply (24V–42V)
6. ECB (Ethernet to CAN bridge), bus logic
7. Emergency power off
8. Communication protocol for CAN bus

Items 2, 5, and 7 can be bought off the shelf. Item 8 can be adapted from the INNFOS CAN protocol. Together it looks like:

![All components needed](pic/all_components.jpg)

This setup still has **no local input** to start an "auto learning mode" or similar. A Raspberry Pi with a touchscreen would handle that nicely. Combining the power supply, ECB, and Raspberry Pi in one enclosure leaves only 2 components: robot and controller.

![NE30-36](pic/NE30-36.jpg)

## Connector

See [driverboard/README.md](driverboard/README.md#connector) for connector candidates (Molex 430450827, VH3.96, XT60, etc.) and the 8-pin terminal pinout table.

### Chilipeppr approach (John Lauer)

John Lauer uses 24V only and passes it through 2 sliders (~1 Ω?) in the bearing of each actuator. That gives less wiring and theoretically continuous 360° rotation because the ESP32s communicate wirelessly — however, wireless links introduce avoidable reliability issues for real-time robot control alongside high-current slip contacts.

## Gearbox Notes

### Harmonic drive (strain wave gear)

Harmonic drives are expensive and difficult to manufacture. A few 3D-printed experiments exist on Thingiverse, though PLA stiffness and tolerances are major limits:

- [Working example with flexible filament](https://www.thingiverse.com/thing:1966551) by bartding, 2016
- [Design for NEMA 23](https://www.thingiverse.com/thing:2735297) by Trollox, 2017
- [Fidget model](https://www.thingiverse.com/thing:3181288) by Hoshiimiki, 2018
- [Strain Wave Gear](https://www.thingiverse.com/thing:3644830) by tanmayburde, 2019 (PLA not stiff enough for NEMA 17)

### Planetary gearbox

This project currently uses a 2-stage planetary gearbox design documented in [gearbox/](gearbox/).

## Status & Next Steps

The repository currently captures research notes, initial gear exports (`.stl`, `.dxf`, `.dwg`), and preliminary calculations. Items still needed for a working prototype:

- Editable CAD source files (e.g., `.f3d` / `.step`) alongside the exported `.stl`/`.dxf`/`.dwg` files
- Printed-gear test results and assembly photos in [gearbox/](gearbox/)
- Driver board schematics / PCB layout (e.g., KiCad) in [driverboard/](driverboard/)
- Motor control firmware and CAN bus protocol implementation
- ECB (Ethernet to CAN bridge) hardware and firmware design

## Background Information

- [Torque comparison: servo vs. brushless](https://youtu.be/qTVohNscEmM?t=12) by Skyentific, Nov. 2018
- [Power of brushless motors](https://youtu.be/8AziOykde30?t=701) by Skyentific
- [Calculator: RPM, power, voltage, BLDC](https://www.ecalc.ch/torquecalc.php) (ecalc.ch)
- [Cycloidal 3D-printed actuator](https://hackaday.io/project/157812-3d-printed-robot-actuator) by Paul Gould
- [Reason for brushless + encoder](https://youtu.be/p4ltHDpxrbI?t=430) by Marco Reps
- [ESC for BLDC with Arduino](https://youtu.be/uOQk8SJso6Q?t=157) by HowToMechatronics
- [Review QDD Lite-NE30-36](https://youtu.be/0sgR_RaxYu4) by Skyentific (capacitor note at [2:20](https://youtu.be/0sgR_RaxYu4?t=140))
- [Lite NE30-36 teardown](https://youtu.be/UazlY0nfZKw)
- [Inverse kinematics applied to 5DoF](https://youtu.be/2YTb6gWo40Q) (stepper and belts)

## History

> 2020/03/19

The first gears were designed in Fusion 360 with the spur gears tool.
