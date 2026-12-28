# Driver Board

For the general project overview, see the root [README.md](../README.md).

## Planned Components

- **Connector:** Molex 3.0mm `43045-2*04` / `430450827` (rated 250V, 7A per pin) for power and CAN bus
- **MCU:** STM32F103C8T6 ("Blue Pill") with micro-USB and native CAN support (see ESP32 alternative below)
- **ESC:** Custom 3-phase BLDC driver stage (inspired by Great Scott!)
- **Temperature sensor:** TM56
- **Magnetic encoder:** AS5600 (12-bit, ~\$5) or AS5048A (14-bit, ~\$13)
  - Combined with the 2-stage [gearbox](../gearbox/) (33.6:1, ≈ 5 bits):
    - **AS5600 (12-bit):** 17-bit effective resolution (131,072 steps/rev, `0.00275°` ≈ 0.16 arcmin ≈ 9.9 arcsec)
    - **AS5048A (14-bit):** 19-bit effective resolution (524,288 steps/rev, `0.00069°` ≈ 0.04 arcmin ≈ 2.47 arcsec)
  - Compared to a typical 18 arcmin gearbox backlash, even the 12-bit AS5600 is ~109× finer (and the 14-bit AS5048A is ~436× finer).
- **Power regulation:** Step-down (buck) converter, 24V → 5V for the 32-bit MCU
- **Status indicator:** 5050 LED for feedback

## MCU Options

### STM32F103C8T6 ("Blue Pill")

Native CAN peripheral, 32-bit ARM Cortex-M3, micro-USB programming/updates. (See also [investigation/](../investigation/) for comparing F103 vs. F401.)

### ESP32 (D1 Mini)

For the ESP32 there is a compact D1 Mini form-factor board so only one carrier board needs to be designed to stack on top of it — similar to John Lauer's Chilipeppr approach. Includes micro-USB for programming.

![D1 Mini ESP32](../pic/d1_mini.png)

## Connector

The idea of a single connector carrying both power (high current/voltage) and signal (low voltage, high frequency) has several options. INNFOS uses Molex `430450827` (3.0mm pitch, 7A per pin). Using 2 pins each for power and ground at 48V (connector rated up to 250V) gives `14A × 48V = 672W` max, which is plenty for hobby applications.

### Alternatives

- [3.0mm C3030HF-8P](https://www.thegioiic.com/products/dau-noi-day-3-0mm-8-chan)
- [3.0mm 3046-2*xx / 43045-2*04](https://www.thegioiic.com/products/dau-noi-3-0mm-8pin-cong-han-pcb) (250V, 7A)
- [VH3.96](https://www.thegioiic.com/products/bo-dau-noi-vh3-96-4-chan-duc-cai) (250 VAC, 7A)
- [8-pin 5557-5559 4.2mm wire connector](https://www.thegioiic.com/products/dau-noi-day-duc-5557-5559-4-2mm-8-chan)
- [Molex 5.08](https://www.thegioiic.com/products/dau-noi-day-duc-5-08mm-4pin) (350V, 10A)
- [XT60](https://www.servocity.com/male-xt60-connector) (power only, 60A bullet-style nylon connector)

### Terminal pin function

<img src="../pic/connector.jpg" width="40%">

| Label | Signal  | Color | Features                           |
|-------|---------|-------|------------------------------------|
| 1     | PVDD    | black | Positive power supply              |
| 3     | PVDD    | black | Positive power supply              |
| 5     | PVDD    | black | Positive power supply              |
| 2     | GND     | black | Power supply ground                |
| 4     | GND     | black | Power supply ground                |
| 6     | CAN-GND | gray  | CAN communication signal ground    |
| 7     | CAN-L   | gray  | CAN communication low signal line  |
| 8     | CAN-H   | gray  | CAN communication high signal line |

*Reference: INNFOS QDD Lite-NE30-36 v1.8 documentation.*

## Status

Schematics and PCB layout files (e.g., KiCad) have not yet been added to this folder.

## History

> 2020/04/10

A tutorial was published on March 25, 2020 showing how to design a custom PCB with an STM32F4 MCU:

<https://youtu.be/t5phi3nT8OU>
