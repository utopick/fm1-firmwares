# What this page is made of

| Files | From | Licence |
| --- | --- | --- |
| `fm1_web.wasm` | [fm1-emu](https://github.com/joakimeriksson/fm1-emu), (c) 2026 Joakim Eriksson, with three small exports added (`fm1_strict`, `fm1_halt_text`, `fm1_pc`: `../emu.patch`) | MIT |
| `fm1-model.json`, `jit.js`, `persistence.js`, `worklet.js` (changed; run by `engine-worker.js`), part of `device3d.js` | fm1-emu | MIT |
| `lib/` | [three.js](https://threejs.org) r170 | MIT |
| `fw/nexchord-fm1.json` | NexChord FM1 (`../firmware`), on fm1-base and felucca-bsp | MIT, MPL-2.0 |
| `firmwares.json`, `fw/*.json` | packages from the [FM-1 Firmware Hub](https://thefirmwarehub.com), unmodified (as base64); each one's licence and source are in `firmwares.json` | each its own |

MIT licence text of fm1-emu: https://github.com/joakimeriksson/fm1-emu/blob/main/LICENSE
