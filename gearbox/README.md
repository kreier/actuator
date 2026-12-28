# Gearbox

<img src="pic/planetary1.png" width="30%" align="right">

The gearbox has two stages, each with a reduction ratio of 5.8:1 (`1 + 48/10`), to achieve a combined reduction ratio of **33.6:1** (`5.8² = 33.64`). For a NEMA 17 stepper motor this reduces ~1000 rpm max to ~30 rpm (a 360° turn takes ~2 seconds), which is a reasonable speed for a robot joint.

Torque increases proportionally (before friction/efficiency losses). With a motor rated at 0.4 Nm, a ~30× effective multiplication would reach roughly 12 Nm theoretically.

Comparison with the INNFOS SCA QDD Lite-NE30-36:

| Parameter | INNFOS QDD Lite-NE30-36 | Prototype Target (NEMA 17 + 33.6:1) |
|---|---|---|
| No-load speed | 167 rpm | ~30 rpm |
| Load speed | 56 rpm | ~30 rpm |
| Nominal torque | 2.3 Nm | ~12 Nm (theoretical, lossless) |
| Peak torque | 10 Nm | ~12 Nm (theoretical, lossless) |
| Supply voltage | 42 VDC | 24 VDC (driver supply; coil rating ~3.96 V) |
| Nominal current | 4.8 A | 1.68 A (NEMA 17 per phase) |
| Peak current | 16.5 A | TBD |
| Weight | 232 g | 280 g (just the [NEMA 17](https://www.thegioiic.com/products/sl42sth40-1684a-dong-co-buoc-nema17-42x42mm)) |

I couldn't find a successful 3D-printed strain wave (harmonic drive) design on the internet — despite many attempts.

## History

> 2020/03/16

Inspired by the INNFOS SCA QDD Lite-NE30-36, I watched some YouTube videos and investigated building an actuator from printed PLA and stepper motors. [John Lauer](https://youtu.be/4o3d7_WZ_DQ) and [Jeff Kerr](https://youtu.be/7u_UjMB8tJI) (Jan 2019, [WE-R2.4 Six-Axis Robot Arm](https://www.thingiverse.com/thing:3327968) by [LoboCNC](https://www.thingiverse.com/LoboCNC/about), non-commercial) show that stepper motors combined with 3D-printed gears can work.

Printed bearings are not very good, as I observed myself with my [EEZYbotARM MK2](https://www.thingiverse.com/thing:1454048) by Carlo Franciscone ([daGHIZmo](https://www.thingiverse.com/daGHIZmo/about)) in April 2017. So I bought 623ZZ bearings (ID 3mm, OD 10mm, width 4mm) and a few 6806ZZ bearings from NTN (30×42×7mm) at the local Yersin market for \$2. The 6706 was not available.

Parameters of some common bearings:

![Parameter bearings](pic/bearings.jpg)

> 2020/03/19

Stefan from [CNC Kitchen](https://www.youtube.com/channel/UCiczXOhGpvoQGhOL16EZiTg) printed a 1M12T gear in [PLA in 2017](https://youtu.be/rHim8AVU9qw) and tested gears again in a [2019 video](https://youtu.be/vuJmWKsCYcU). Module 1 is therefore usable and printable with a 0.4mm nozzle and PLA. I started designing in Fusion 360 using tutorials and reference videos.

Rough sketch for the 10/19/48 planetary gearbox (epicyclic gear):

![Sketch of gearbox](pic/sketch_2020-03-19.jpg)

> 2020/03/30

Finally school is open after 2 weeks of quarantine for all teachers. Printed the designed gears *(photos and test results still to be added)*.
