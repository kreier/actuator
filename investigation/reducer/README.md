# Reducer

Let's start with epicyclic (planetary) gearing — simple, compact, and widely used in cordless power drills.

## Chilipeppr and John Lauer

3D printer tolerances are too coarse for many precision mechanical interfaces. I experienced the same issue with bearings on my EEZYbotARM MK2 — even after sanding, the motion remained rough.

Typical tolerances: lathe and CNC machining achieve ~5 µm or better, whereas a 0.2mm (200 µm) 3D-printer layer height is roughly 40× coarser.

Using an inexpensive metal bearing (such as 6706 or 6806ZZ for ~\$2) gives much better alignment and smoothness than printed races. The same applies to gear teeth tolerances.

## INNFOS

Looking at one of their SCA units, they stack two planetary stages on top of each other:

<img src="pic/sca-gear.png" width="40%" align="right">

Sun gear: 10 teeth, planets: 19 teeth, ring gear: 48 teeth. Reduction ratio per stage: `R = 1 + 48/10 = 5.8`. Stacked in two stages: `5.8² = 33.64:1`.
