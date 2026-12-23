# BabyCrab 🦀
> diving into the robotic world with a cute crab 😛

**Build it to learn robotics. Keep it to stay focused.**

An open-source, 6-legged crab robot that I'm building to learn robotics end to end: CAD, simulation, 3D printing, electronics and code. First it learns to walk sideways on my desk, then it becomes a focus companion.

## Status

🚧 Work in progress. The robot is not built yet.

- [x] Component list and mass estimate
- [ ] Leg parts in CAD: coxa ✅, femur ✅, tibia in progress
- [ ] One real leg
- [ ] Full crab walking

## The robot

- **Legs:** 6 legs with 3 joints each, walking sideways like a real crab
- **Head:** a pan-tilt camera that looks where the crab is going
- **Claws:** 2 small claws (v2)
- **Brain:** Seeed XIAO ESP32-S3 Sense for real-time control; vision runs on a laptop over Wi-Fi
- **Servos:** 24 micro servos in the complete version
- **Power:** onboard 2S Li-ion battery

Parts, prices and weight: [docs/bom.md](docs/bom.md).

## How it's built

Onshape → MuJoCo → 3D print → real robot. Parts are tested in simulation before they are printed.

## Roadmap

- **v1, walker:** walks sideways on the desk, on battery, without falling off
- **v2, companion:** notices when I leave or pick up my phone, and reacts with its claws, eyes and voice
- **Later, optional:** exploring the floor (v3), grasping small objects (v4), docking to recharge (v5)

Privacy: camera images and sound are meant to stay on the local network.

## Repository

- `cad/`: the parts I designed, as STEP files (millimetres)
- `docs/`: bill of materials

Firmware and simulation code will be added as they are ready.

## Safety

The robot will carry Li-ion cells: use branded cells with a protection board (BMS) and a main switch, and never charge them unattended.

## License

[Apache License 2.0](LICENSE)
