# Bill of materials

Planned parts for BabyCrab: 6 legs × 3 joints, 2 claws and a pan-tilt head. Prices are estimates in CHF (November 2026). Nothing here is tested on the real robot yet.

## Budget

| Version | Adds | Total so far (CHF) |
|---|---|---|
| **v1, walker** | legs, head, camera, sensors, battery | ~150–210 |
| **v2, companion** | claws, eyes, voice, custom PCB | ~180–265 |
| **v3 to v5, optional** | floor exploration, grasping, docking | ~240–370 with everything |

Totals include printing, shipping and a small margin.

## v1: walker

| Part | Qty | Role | Price |
|---|---|---|---|
| MG90S servo, metal gears | 18 + 3 spares | leg joints | 53–67 |
| SG90 servo | 2 | head pan and tilt | 4 |
| Seeed XIAO ESP32-S3 Sense | 1 | microcontroller, camera, microphone | 15–18 |
| PCA9685 servo driver | 2 | drives up to 32 servos over I²C | 6–10 |
| MPU6050 IMU | 1 | tilt and fall detection | 2 |
| VL53L0X distance sensor | 4 | 2 for the desk edge, 2 for obstacles | 16 |
| TCA9548A I²C multiplexer | 1 | connects the distance sensors, which share one address | 3 |
| 18650 Li-ion cell, branded, ≥ 10 A | 2 | battery (2S) | 10–16 |
| Cell holder + 2S BMS, ≥ 15 A | 1 | cell protection | 5–8 |
| 18650 charger | 1 | charging | 8–12 |
| Step-down converter, 8–10 A | 2 | 6 V for the servos | 12–20 |
| Step-down converter, 3 A | 1 | separate 5 V for the electronics | 1 |
| Main switch ≥ 15 A, XT30, capacitors, wires, perfboard | 1 lot | wiring | 5–10 |
| Silicone feet | 6 | grip | 3–6 |
| PETG and PLA filament | | PETG for loaded parts, PLA for the rest | 0–10 |

## v2: companion

| Part | Qty | Role | Price |
|---|---|---|---|
| MG90S servo | 2 | open and close the claws | 5–7 |
| OLED display 128×64 | 1 | eyes | 3 |
| MAX98357A amplifier + small 8 Ω speaker | 1 | voice | 5–10 |
| Custom PCB | 1 | replaces the perfboard | 15–35 |

## v3 to v5: optional add-ons

| Version | Main parts |
|---|---|
| **v3, floor exploration** | OV5640 camera, 2 more cells, USB-C charging module |
| **v4, grasping** | 2 wrist servos (24 in total), force sensors, 1 distance sensor, rubber pads |
| **v5, docking** | dock with its own charger, spring contacts, magnets, AprilTag |

## Weight

First estimate, from datasheets. It will be replaced by real measurements.

| Group | Mass (g) |
|---|---|
| Servos | ~286 |
| Printed parts | ~243 |
| Battery, holder and BMS | ~119 |
| Converters | ~100 |
| Electronics, sensors, feet, switch | ~78 |
| Wires, screws, horns | ~58 |
| **Total** | **~880** |

With a reserve for add-ons and errors: 930–985 g. Goal for the servos: at most 50–60 % of their maximum torque while walking.
