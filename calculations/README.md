# Calculations

For the actuator we have to consider maximum power, torque, and holding force, and how they relate to one another. Calculations are in [torque_units.ipynb](torque_units.ipynb).

The 5010 BLDC delivers up to ~150–200W and ~3000 rpm/V? (test data below shows RPM and thrust at 14V), making it a candidate for a \$15 experiment.

![Dimensions BLDC 5010](../pic/5010_bldc.jpg)

With the 33.6:1 gearbox, ideal output torque scales linearly with the reduction ratio (before mechanical losses). See [torque_units.ipynb](torque_units.ipynb) for the detailed unit conversions and estimates.

| No. | Voltage (V) | Current (A) | Power (W) | RPM/V | Quiet Tensile (g) | Pull/Power (g/W) |
|-----|-------------|-------------|-----------|-------|-------------------|------------------|
| 1   | 14          | 0.2         | 2.8       | 1000  | 81                | 28.9             |
| 2   | 14          | 0.4         | 5.6       | 1200  | 110               | 19.6             |
| 3   | 14          | 0.6         | 8.4       | 1400  | 160               | 19.0             |
| 4   | 14          | 1.1         | 15.4      | 1600  | 220               | 14.3             |
| 5   | 14          | 1.7         | 23.8      | 1800  | 288               | 12.1             |
| 6   | 14          | 2.4         | 33.6      | 2000  | 350               | 10.4             |
| 7   | 14          | 3.4         | 47.6      | 2200  | 430               | 9.0              |
| 8   | 14          | 4.2         | 58.8      | 2400  | 490               | 8.3              |
| 9   | 14          | 5.9         | 82.6      | 2600  | 570               | 6.9              |
| 10  | 14          | 8.5         | 119.0     | 2800  | 730               | 6.1              |
| 11  | 14          | 10.7        | 149.8     | 3000  | 800               | 5.3              |

*Note: It may not fit in our 52mm outer-diameter target, so check mechanical clearance before committing.*
