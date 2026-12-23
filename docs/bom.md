# Bill of Materials

**Status values:** `to buy` · `ordered` · `received` · `in use` · `spare`
**Prices:** CHF, estimates. Prices marked *(SPH)* come from the ETH Student Project House makerspace shop (checked November 2026); online prices are approximate and should be checked before ordering.
**Version:** the first version that needs the part (v1 walker, v2 companion, v3 floor exploration, v4 vision-guided grasping, v5 autonomous docking).

**Buy once:** this list is the final crab, so no part has to be replaced along the way. The body is designed from the start around the final battery, sensors, claws, speaker and dock contacts. Parts can still be bought when their version comes (see [When to buy](#when-to-buy)).

Planned build: crab-style hexapod, **6 legs × 3 DOF (18 servos) + 2 claws × 2 DOF (4 servos) + pan-tilt head (2 servos) = 24 servos**. The leg count is not final (4 to 6 legs, 6 targeted): quantities below are for 6 legs.

The crab always walks **sideways** and turns in place to choose its direction; the gait code stays omnidirectional. The head turns towards the walking direction, so the camera sees where the crab goes.

## Budget

| Version | Adds | Cost added | Total so far |
|---|---|---|---|
| **v1: walker** | Legs, pan-tilt head, brain and camera, servo drivers, IMU, edge and side obstacle sensors, I²C multiplexer, battery and power | 150–208 | **~150–210** |
| **v2: companion** | Claws (grip), OLED eyes, speaker (voice), custom PCB | 28–55 | **~180–265** |
| **v3: floor exploration** | 5 MP camera, 2 more cells, USB-C charging | 28–46 | **~205–310** with v1 + v2 |
| **v4: grasping** | Wrist servos, contact sensors, claw distance sensor, new claws | 21–38 | **~200–300** with v1 + v2 |
| **v5: autonomous docking** | Charging dock with its own charger, spring contacts, alignment magnets, AprilTag | 12–22 | **~190–285** with v1 + v2 |
| **Everything** | | | **~240–370** |

v1 and v2 are built in order. v3, v4 and v5 are **independent add-ons**: each one builds on v1 + v2, so they can be built in any order, or skipped.

| Group | Planned | Spent so far |
|---|---|---|
| Actuators | 67–85 | |
| Control, sensors, sound and PCB | 89–136 | |
| Power | 56–91 | |
| Dock | 12–22 | |
| Hardware and printing | 0–10 | |
| Shipping and contingency | 15–25 | |
| **Total** | **~240–370** | |

**Main budget risk: weight.** The final crab carries 24 servos, a battery, a speaker and several sensors: roughly 880 g, ~930–985 g with the reserve (see the mass budget below). The full final mass goes into MuJoCo from day one. If the MG90S don't hold it with margin, the 18 leg servos change to a stronger servo *before* buying them: roughly +50–100 CHF (more for serial-bus servos).

## Weight and balance

Design rules:
1. **Battery as the counterweight:** the heaviest part goes behind the centre to balance the head and claws.
2. **Light head, short neck:** SG90s for the pan-tilt; weight × distance is what counts.
3. **Compact claws:** servos at the base of the claw, light parts (PETG, low infill), claws folded against the body when walking.
4. **Servo rails at 6 V:** MG90S torque is about 1.8 kg·cm at 4.8 V and ~2.2 kg·cm at 6 V (check the datasheet of the batch bought).
5. **Identical legs:** balance by moving the leg mounts on the body, not by changing the legs.
6. **Bigger cells before more cells:** 2 high-capacity cells (~3500 mAh) before going to 4.

Torque check: the **most loaded leg** of the tripod (not mass ÷ 3), at 5 V and 6 V, with a target of **≤ 50–60 % of the servo torque** for continuous walking.

**Mass budget** (first estimate from datasheets and shop listings, 16 Dec 2026; to be replaced by the scale). Rule: when sources disagree, take the heavier value. `~` = estimate without a source.

| Part | Qty | g each | g total | Position | Source |
|---|---|---|---|---|---|
| MG90S (legs) | 18 | 13.4 | 241.2 | sides (legs) | [datasheet](https://w3.braude.ac.il/wp-content/uploads/2021/03/MG90.pdf), [components101](https://components101.com/motors/mg90s-metal-gear-servo-motor) |
| MG90S (claws, v2) | 2 | 13.4 | 26.8 | front | same |
| SG90 (head pan-tilt) | 2 | 9.0 | 18.0 | front (neck) | [M5Stack](https://docs.m5stack.com/en/accessory/SG90_Servo) |
| XIAO ESP32-S3 Sense + camera | 1 | 6.6 | 6.6 | front (head) | [Bastelgarage](https://www.bastelgarage.ch) (6.6 g), TinyTronics (6 g) |
| PCA9685 board (with headers + terminal) | 2 | 9.0 | 18.0 | centre | [Pimoroni / Adafruit 815](https://shop.pimoroni.com/en-ch/products/adafruit-16-channel-12-bit-pwm-servo-driver) |
| 18650 cell (Samsung 35E, max) | 2 | 50.0 | 100.0 | back | [Samsung 35E spec](https://cdn.shopify.com/s/files/1/0613/3327/4870/files/35eDatasheet.pdf) (Molicel P28A: 46 g) |
| 2 × 18650 holder | 1 | 15.5 | 15.5 | back | [DFRobot FIT0538](https://www.dfrobot.com/product-1695.html) |
| 2S BMS 15 A | 1 | 3.0 | 3.0 | back | [Quartz Components](https://quartzcomponents.com/products/2s-15a-7-4v-nmc-li-ion-battery-protection-board-bms-module) |
| Step-down 8 A (XL4016, with heatsink) | 2 | 45.0 | 90.0 | back / centre | [Envistia](https://support.envistiamall.com/?p=348) (45 g; 65–78 g for other versions) |
| Step-down 3 A (logic) | 1 | ~10 | 10.0 | centre | ~ |
| Main switch ≥ 15 A DC | 1 | ~10 | 10.0 | back | ~ |
| XT30 pair | 1 | ~2 | 2.0 | back | ~ |
| Capacitors 470–1000 µF | 4 | ~1 | 4.0 | centre | ~ |
| VL53L0X breakout | 4 | 1.3 | 5.2 | sides | [Adafruit 3317](https://www.adafruit.com/product/3317) |
| TCA9548A breakout | 1 | 1.8 | 1.8 | centre | [Core Electronics ADA2717](https://core-electronics.com.au/catalog/product/view/sku/ADA2717) |
| MPU6050 (GY-521) | 1 | 1.8 | 1.8 | centre | [OpenELAB](https://openelab.io/products/mpu6050-gy521-six-axis-sensor) |
| OLED 0.96" 128×64 (v2) | 1 | 5.0 | 5.0 | front | [Waveshare 0.96" OLED (A)](https://www.waveshare.com/0.96inch-oled-a.htm) |
| MAX98357A amplifier (v2) | 1 | 1.2 | 1.2 | centre | [Adafruit 3006](https://www.adafruit.com/product/3006) |
| Speaker 28 mm 8 Ω (v2) | 1 | 6.0 | 6.0 | front | [Adafruit 1890](https://www.adafruit.com/products/1890) |
| Perfboard ~14 × 7 cm | 1 | ~10 | 10.0 | centre | ~ |
| Silicone feet | 6 | ~1 | 6.0 | sides (feet) | ~ |
| Printed legs (coxa + femur + tibia + foot, PETG) | 6 | ~18 | 108.0 | sides | ~ to replace with the CAD mass |
| Printed chassis + lid | 1 | ~100 | 100.0 | centre | ~ to replace with the CAD mass |
| Printed head | 1 | ~15 | 15.0 | front | ~ |
| Printed claws (v2) | 2 | ~10 | 20.0 | front | ~ |
| **Subtotal** | | | **825** | | |
| Wiring, connectors, screws, horns (~7 %) | | | ~58 | | ~ |
| **Estimated total** | | | **~883** | | |
| Reserve (add-ons, errors) | | | +50–100 | | |
| **Mass for the torque check (M)** | | | **~935–985** | | |

**What the table says:**
- **~930–985 g, above the first guess of 650–850 g.** The torque check must use this value.
- **Servos: ~286 g (~1/3 of the crab)**. The printed parts (~243 g) are the most uncertain line: replace them with the CAD masses.
- **The two 8 A converters weigh ~90 g**, about as much as the two cells. Smaller converters would save ~50–60 g, if the current calculation allows it.
- v1 alone (without the claws, OLED, amplifier, speaker and printed claws) is ~60 g lighter.

## Actuators

| Ref | Part | Qty | Version | Role | Source | Est. total | Status | Notes |
|---|---|---|---|---|---|---|---|---|
| A1 | Micro servo MG90S, metal gears | 21 (18 + 3 spares) | v1 | Leg joints (hip, shoulder, knee) | Online | 53–67 | to buy | Buy all from the same batch (with A2), after a pessimistic hand torque check (torque at 4.8 V, clear margin). Borderline → a stronger servo of the same size |
| A2 | Micro servo MG90S, metal gears | 2 | v2 | Claw grip (open/close): expressions in v2, grasping in v4 | Online | 5–7 | to buy | Same batch as A1. Metal gears so they can hold objects in v4 |
| A3 | Micro servo MG90S, metal gears | 2 | v4 | Claw wrist (tilt) | Online | 5–7 | to buy | Mounting points planned in the v2 claw design |
| A4 | Micro servo SG90, 9 g | 2 | v1 | Head pan (left–right, ±90°) and tilt (up–down) | SPH | 4 (2.00 each, SPH) | to buy | The camera is light, so plastic gears are enough and save weight at the front |

## Control, sensors, sound and PCB

| Ref | Part | Qty | Version | Role | Source | Est. total | Status | Notes |
|---|---|---|---|---|---|---|---|---|
| C1 | Seeed XIAO ESP32-S3 Sense | 1 | v1 | Microcontroller + camera + microphone (Wi-Fi, BLE) | Online | 15–18 | to buy | Real-time control, kinematics, Wi-Fi video. Comes with a 2 MP OV2640 camera and a digital microphone (voice commands, optional). Mounted in the head, so it turns with the camera; soft wires through the neck with some slack |
| C2 | OV5640 camera module for the XIAO Sense | 1 | v3 | Sharper image for SLAM and spotting objects | Online | 10–15 | to buy | Check compatibility with the XIAO Sense connector before ordering |
| C3 | PCA9685 16-channel servo driver | 2 | v1 | Drive the 24 servos over I²C (32 channels) | Online | 6–10 | to buy | Solder the A0 jumper on one board (addresses 0x40 and 0x41). Capacitor on each servo power input. Modules in v1, chips on the custom PCB in v2 |
| C4 | IMU MPU6050 | 1 | v1 | Fall detection, tilt while walking | SPH | 2 (SPH) | to buy | |
| C5 | VL53L0X time-of-flight sensor | 2 | v1 | Desk-edge detection, pointing down on each side | SPH | 8 (4.00 each, SPH) | to buy | All VL53L0X share the same I²C address: each one goes on its own port of the multiplexer (C8) |
| C6 | VL53L0X time-of-flight sensor | 2 | v1 | Obstacles on each side (walking direction), on the desk and on the floor | SPH | 8 (4.00 each, SPH) | to buy | Angled ~20–30° down so the beam hits the ground ~10–15 cm away. Narrow cone (~25°): the head camera covers thin and low objects. Upgrade path: VL53L5CX multi-zone (8×8) |
| C7 | VL53L0X time-of-flight sensor | 1 | v4 | Distance to the object between the claws | SPH | 4 (SPH) | to buy | |
| C8 | TCA9548A I²C multiplexer | 1 | v1 | Connects up to 8 VL53L0X on 2 wires | Online | ~3 | to buy | Later sensors just plug into a free port, in any order. Saves GPIO: the XIAO only has 11 |
| C9 | OLED display 128×64 | 1 | v2 | Expressive eyes | SPH | 3 (SPH) | to buy | |
| C10 | MAX98357A I²S amplifier | 1 | v2 | Drives the speaker | Online | 3–6 | to buy | 3 GPIO (BCLK, LRC, DIN). Powered from the 5 V logic rail |
| C11 | Small speaker, 8 Ω, 1–2 W (~20–28 mm) | 1 | v2 | Voice ("Work!"), sounds, beeps | Online | 2–4 | to buy | Grille in the shell, facing forward |
| C12 | Force-sensitive resistor (FSR), small | 2 | v4 | Contact sensing inside the claws | Online | 10–20 | to buy | Analog inputs on the XIAO: use ADC1 pins (A0–A3), ADC2 does not work while Wi-Fi is on |
| C13 | Custom carrier PCB (designed in KiCad) | 5 boards, up to 2 orders | v2 | Replaces the v1 perfboard: servo drivers, power, multiplexer, connectors | Online PCB maker | 15–35 | to buy | Designed for the final circuit, with connectors for v3–v5 (sensor ports, accessory port, FSR inputs, dock contacts). Sits in the body; one small cable to the XIAO in the head |
| C14 | Perfboard, pin headers, JST connectors | 1 lot | v1 | Tidy soldered prototype wiring, hidden in the shell | SPH | incl. P7 | to buy | Each leg unplugs with its own connector |

**XIAO pin budget (11 GPIO):** I²C 2 (servo drivers, IMU, multiplexer, OLED) · I²S speaker 3 · battery voltage 1 · FSR 2 · 3 free. The camera and microphone use their own pins on the Sense board.

## Power

| Ref | Part | Qty | Version | Role | Source | Est. total | Status | Notes |
|---|---|---|---|---|---|---|---|---|
| P1 | 18650 Li-ion cell, branded, high-drain (≥ 10 A) | 2 | v1 | Onboard battery (2S), placed behind the centre as a counterweight | Local electronics shop | 10–16 | to buy | ~3000–3500 mAh each: prefer high-capacity cells before adding 2 more. Avoid unbranded cells. All 4 cells from the same model and batch |
| P2 | 18650 Li-ion cell, same model as P1 | 2 | v3 | Second parallel pair (2S2P): double battery life | Local electronics shop | 10–16 | to buy | Never mix used and new cells: buy all 4 at once if the 2S2P pack is used from v1 |
| P3 | 2S2P holder + 2S BMS (≥ 15 A) | 1 | v1 | Cell protection, sized for the final pack | Online | 5–8 | to buy | Works with 2 cells (2S1P). Check the current rating against the measured servo peaks |
| P4 | 18650 charger | 1 | v1 | Charging | Online | 8–12 | to buy | Skip if you already have one |
| P5 | Step-down converter, 8–10 A | 2 | v1 | Servo rails, one per PCA9685, set to 6 V | Online | 12–20 | to buy | 24 servos can peak well above 10 A together. 6 V gives ~20 % more servo torque than 5 V |
| P6 | Adjustable step-down DC-DC, 3 A | 1 | v1 | 5 V logic rail: ESP32 (and speaker amplifier in v2) | SPH | 1 (SPH) | to buy | Separate rail so servo current peaks do not reset the ESP32 |
| P7 | XT30 connectors, main switch, capacitors, wires | 1 lot | v1 | Battery connector, main switch, wiring | SPH + online | 5–10 | to buy | XT30 0.50 each, 470 µF capacitors (SPH). The main switch is mandatory and must be rated ≥ 15 A: a small slide switch is far too weak. Silicone wire (18 AWG power, 24–26 AWG signals) online |
| P8 | Resistor divider (2 resistors) | 1 | v1 | Battery voltage measurement on an ADC1 pin | SPH | ~0 | to buy | Lets the crab know its battery level; needed for docking in v5 |
| P9 | USB-C 2S charging module | 1 | v3 | Charge without removing the cells | Online | 5–10 | to buy | Space for it planned in the shell from v1. Use only one charger at a time (this one or the dock) |

## Dock (v5)

| Ref | Part | Qty | Version | Role | Source | Est. total | Status | Notes |
|---|---|---|---|---|---|---|---|---|
| D1 | USB-C 2S charging module | 1 | v5 | Charger inside the dock | Online | 5–10 | to buy | In the dock, so v5 does not need the v3 onboard charger |
| D2 | Spring-loaded pogo pins + contact pads | 2 pairs | v5 | Charging contacts (pins on the dock, pads under the crab's belly) | Online | 3–5 | to buy | Pad positions planned in the v1 shell |
| D3 | Small neodymium magnets | 4 | v5 | Pull the crab into position on the contacts | Online or SPH | 2–3 | to buy | Keep them away from the IMU |
| D4 | USB-C cable / connector, wires | 1 lot | v5 | Dock power | SPH | 2–4 | to buy | |
| D5 | AprilTag | 1 | v5 | Marker the crab steers towards | Printed on paper | 0 | | |

## Hardware and printing

| Ref | Part | Qty | Version | Role | Source | Est. total | Status | Notes |
|---|---|---|---|---|---|---|---|---|
| M1 | M2 and M3 nuts, M3 screws | as needed | v1 | Assembly | SPH | 0 (SPH) | | |
| M2 | Servo horns and screws | | v1 | Leg, head and claw joints | Included with servos | 0 | | |
| F1 | PETG filament | | v1 | Legs, feet, claws, chassis: parts under load or near heat | SPH | 0–10 | | Tougher and less brittle than PLA, holds ~80 °C (battery, converters, warm servos). Weight per part to fill in below |
| F2 | PLA filament | | v1 | Lid, head, dock, test prints | SPH | incl. above | | Easier to print, more precise, stiffer. Fine for parts without load |
| F3 | Silicone bumper feet (self-adhesive) or rubber caps | 6 (+ spares) | v1 | Grip under each foot | Online or hardware store | 3–6 | to buy | No TPU printer: grip goes on as a replaceable tip, in a small pocket at the end of each foot. Covered by the contingency line |
| F4 | Rubber pads or grip tape | 1 lot | v4 | Grip inside the claws | Online or hardware store | ~2 | to buy | Glued into a pocket on the v4 claws |

## Printed parts

| Ref | Part | Qty | Version | Material | Weight (g) | Status | Notes |
|---|---|---|---|---|---|---|---|
| 3D1 | Single 3-DOF leg (test) | 1 | v1 | PLA first, then PETG | | | Phase 1, after validation in MuJoCo. PLA for fit tests, PETG for the real one |
| 3D2 | Leg set | 6 | v1 | PETG | | | Cable channels inside. Add printed end stops if servo backlash makes the legs shake |
| 3D3 | Feet | 6 | v1 | PETG + rubber tip (F3) | | | Pocket for the bumper foot |
| 3D4 | Body shell: chassis + lid | 1 | v1 | Chassis PETG, lid PLA | | | Designed for the final layout: battery behind the centre, perfboard then PCB, multiplexer, 5 sensor mounts (2 down, 2 sideways, 1 claw), speaker grille, USB-C module space, dock contact pads and magnets under the belly. Leg mounts placed so the support sits under the centre of mass |
| 3D5 | Head: pan-tilt + XIAO mount | 1 | v1 | PLA | | | Short neck, light. Holds the XIAO Sense (camera, mic) and fits the OV5640 too. Pan ±90°, cable slack through the neck |
| 3D6 | Claws (v2) | 2 | v2 | PETG, low infill | | | Grip servo at the base of the claw, close to the body; folds against the body when walking. Mounting points for the v4 wrist servo |
| 3D7 | Claws (v4) | 2 | v4 | PETG + rubber pads (F4) | | | Wrist, FSR pockets, distance sensor mount, pad pockets |
| 3D8 | Charging dock | 1 | v5 | PLA | | | Ramp or guides so the crab lines up, AprilTag holder, pogo pins, magnets |

## When to buy

1. **Online, in one order:** all v1 parts that the local shop doesn't have, including the leg servos (A1) chosen from the hand torque check, plus the claw servos (A2) from the same batch, the amplifier and the speaker (v2).
2. **Locally, once the CAD is done:** sensors, SG90s, connectors, perfboard, screws (lengths known from the CAD), OLED.
3. **Branded 18650 cells (P1):** from a local shop, never unbranded online cells.
4. **Before v2:** the PCB, once the perfboard circuit works.
5. **Before v3:** C2, P2, P9. **Before v4:** A3, C7, C12, F4. **Before v5:** D1–D5. Already designed in, so nothing else changes.

## Independent add-ons

v3, v4 and v5 are independent add-ons: each one builds on v1 + v2, so they can be built in any order, or skipped. What keeps them independent:
- the I²C multiplexer is in v1, so any distance sensor plugs into a free port
- 32 servo channels for 24 servos, so the wrist servos have their place
- the PCB (v2) already has connectors for every add-on
- the stock camera is enough for grasping nearby objects and reading the dock's AprilTag; the v3 camera only improves it
- the dock has its own charger, and the battery voltage divider is in v1
- the simulation is checked with the heaviest combination (all add-ons), so the legs hold any combination

## Saving money

- Group all online orders into one to pay shipping once.
- Reuse or borrow an 18650 charger.
- Try a leg with SG90 servos first (2 CHF each, SPH): if they hold the hips, that is 6 fewer MG90S.
- Buy each version's parts only when that version starts.

## Possible upgrades

1. Serial-bus servos with position feedback, for closed-loop control
2. Bigger screen

## Lessons

Things worth knowing before buying (filled in as the build progresses).
