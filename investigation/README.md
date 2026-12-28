# Investigation

Generally the design tends toward a [servomotor](https://en.wikipedia.org/wiki/Servomotor) architecture. Notes for each subsystem are collected below.

## 1) Commercial Servos

Compact robotic actuators vs. hobby servos — key reference parameters from the INNFOS SCA QDD Lite-NE30-36:

![Parameter INNFOS](QDD-NE30-36.jpg)

## 2) Reducer — cycloidal drive, harmonic drive, and epicyclic gearing

- Epicyclic gearing (planetary gear) — see [reducer/](reducer/)
- Harmonic drive (strain wave gear) — considered, difficult to 3D print rigidly in PLA
- Cycloidal drive — noted as a future option

## 3) Brushless DC motor or stepper motor?

*Planned:* comparison of power/volume and power/mass for BLDC vs. NEMA 17 stepper motors.

## 4) ESC for BLDC

*Planned:* evaluate field-oriented control (FOC) vs. trapezoidal commutation and off-the-shelf vs. custom MOSFET driver stages.

## 5) Controller for ESC (STM32F103, STM32F401, or ESP32)

The STM32F103 is ~\$1.50 while the STM32F401 is ~\$2.05 — an upgrade worth considering for extra headroom and floating-point performance (FPU). Both are 32-bit (preferred over 8-bit ATmega). Wi-Fi on the ESP32 is not required for a wired CAN bus actuator.

## 6) Connector standardization

Comparing XT60 (power only) with combined 8-pin Molex 3.0mm connectors carrying both PVDD/GND and CAN. See [driverboard/README.md](../driverboard/README.md#connector).

## 7) Bus protocol on CAN bus

*Planned:* define message IDs and framing, modeled after the INNFOS CAN communication protocol.

## 8) Software interface to control and drive

*Open questions:* how waypoints are defined, where smooth acceleration profiles live (ESC/actuator vs. central controller), and where inverse kinematics runs.

- Chilipeppr provides a web interface with Xbox controller support, but depends on TinyG for downstream motion control.
