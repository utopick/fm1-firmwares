# MonkeyPitch FM-1 (fork of PurpleMonkey FM-1) licensing

MonkeyPitch FM-1 is free software under the GNU General Public License, version 3 only (`GPL-3.0-only`, full text
in `LICENSE`). This repository (`blackmad/MonkeyPitchFM1`) is a fork of **PurpleMonkey FM-1** by **Quixotic7**
(<https://github.com/Quixotic7/PurpleMonkeyFM1>, GPL-3.0-only), itself a derived work of ChoralRoot FM-1 (a fork of
Felucca). Everything in "Felucca licensing" below applies unchanged: that section is ChoralRoot's `LICENSING.md` as
imported, and lists every bundled or ported part and its licence.

What PurpleMonkey (upstream + this fork) adds:

| What | Licence | Where |
| --- | --- | --- |
| Upstream PurpleMonkey FM-1 (<https://github.com/Quixotic7/PurpleMonkeyFM1>) by Quixotic7, and this fork's additions (6 additional pets including Octopus on drums, 9-engine preset bank, 13 worlds & FX, DARBUKA & TOYBOX kits, deterministic humanization, SEQ 12-tone mode, procedural storybook rigs, female LPC voice, updated GitHub Pages site) | GPL-3.0-only | `firmware/src/purplemonkey.c`, `firmware/src/pm_engine.c`, `pm_engine.h`, `pm_out.c`, `pm_fx.c`, `pm_sound.c`, `pm_ui.c`, `pm_shim.c`, `pm_info.c`, `tools/gen_pm_patches.py`, `tools/gen_pm_sprites.py`, `tools/rig_art_lib.py`, `tools/make_rig_*.py`, `tools/pm_contact.py`, `tools/gen.sh`, `tools/emu/pm_*`, `tests/pm_engine_test.c`, `tests/run_pm_tests.sh`, `web/pm_site/`, `web/test_pm_installer.mjs`, `docs/PURPLEMONKEY.md`, `docs/UPSTREAM.md` |
| SLOOP (<https://github.com/isod89/sloop-fm1>, a fork of Felucca), revision `a1c5d68` (2.4.1): its synthesised drum models and the kits' generator, with the changes listed in `docs/UPSTREAM.md` | GPL-3.0-only | `firmware/src/pm_drum_synth.c`, `tools/gen_drumkits.py`, `tools/drumkit_levels.json` |
| FoMni (<https://github.com/charlesvestal/fm1-fomni>, GPL-3.0-only, verified per-repo): the STRUM style's voicing — `fold()` and the chord-tone table (`OM_TYPE_TONES`) ported verbatim from `firmware/src/dsp/omni.c`, the window scheme adapted to PurpleMonkey's 16 white keys. FoMni itself credits Chordian (Jan125/pb.chordian, CC0 1.0) and the OM-84/OM-108 strumplate layout (facts). Nothing else taken: not its rhythm section (autonomous), reverb, drum data, fonts or UI | GPL-3.0-only | `firmware/src/pm_strum.c` |
| Clavioline (<https://github.com/MammothCheese/clavioline>, GPL-3.0-only, v1.3): the RADIO world's output color — `valve()` and `speaker()` ported verbatim with their `SPEAKER[3][5]` coefficients from `firmware/src/clavioline.c`, adapted to the mix's scale (`pmfx_radio` in `pm_fx.c`). Nothing else taken: not its voice, formant tables, drone button, fonts or clips | GPL-3.0-only | `firmware/src/pm_fx.c` (`PMFX_Radio`, `pmfx_radio`, `PMFX_SPEAKER`) |
| GR!MM (<https://github.com/GRiMMBIENT/grimm>, GPL-3.0-only, V3.0): three small ports — `dsp.c`'s `tsvf_coef` reso clamp and `tsvf_lp`'s rounded products (its rc9 fixes, marked in the file), `pm_fx.c`'s at-rest skip (its `hall_idle`/`tape_idle` "off costs nothing" pattern, adapted), and the drones bank group's starting values mined from its `store.c` `SND_FACTORY` (MONK DRONE, DEEP WELL, IRON LUNG, BOWED BELL — data, re-voiced for PurpleMonkey in `tools/gen_pm_patches.py`). Nothing else taken: not its choir tables (CC BY 4.0), samples (CC0), sequencer/generator (autonomous), fonts or logo | GPL-3.0-only | `firmware/src/dsp.c` (two functions), `firmware/src/pm_fx.c` (`pmfx_at_rest`), `tools/gen_pm_patches.py` (the drones group) |
| FMini-1 (<https://github.com/ruppert/fmini-1>, GPL-3.0-only): the LADDER engine (engine 14) — `eng_fmini.c`'s voice code ported verbatim to `firmware/src/eng_moog.c` (symbols renamed `fmini_`→`moog_`; PM adaptations documented in the file's header: single-buffer patch, filter release on F.DEC, no global tune term, E7 keyboard-tracking live, MOSC off, poly cap 3) and `eng_fmini_filter.h`'s ladder filter tables to `firmware/src/eng_moog_filter.h` (minus the UI-only graph tables). The filter after the CA-72 / idlefoundry Minimoog ladder analysis (facts). The four presets (LADDER, BASS, SOLO, ACID) are PurpleMonkey's own values in `tools/gen_pm_patches.py`. Nothing else taken: not its UI, sequencer, arp, samples or fonts | GPL-3.0-only | `firmware/src/eng_moog.c`, `firmware/src/eng_moog_filter.h`, `tools/gen_pm_patches.py` (the ladder group), `build/gen/pm_moog.h` (generated) |
| X0X (<https://github.com/charlesvestal/fm1-x0x>, GPL-3.0-only): the JUNGLE world's tape delay and glue compressor — fixed-point ports of its `fxbus.c` TAPE delay (wow 0.5 Hz + flutter 6.1 Hz on the read, a darker feedback loop, tanh saturation, a 30 Hz DC block) and `master.c` compressor (feed-forward peak follower, ~4:1 above threshold, fast attack / slow release), adapted to PurpleMonkey's fixed-point mix scale and activity gate (`pmfx_tape`, `pmfx_pump` in `pm_fx.c`). Nothing else taken: not its sequencer (autonomous), 303 bass, drum voices, break-slicer, 909 samples, BB Gen generator (permission-only provenance), dual-core code, fonts or UI | GPL-3.0-only | `firmware/src/pm_fx.c` (`PMFX_Tape`, `PMFX_Pump`, `pmfx_tape`, `pmfx_pump`, `pmfx_tape_buf`) |
| The flash driver's busy-safe erase / program wait, by Julius Vitkauskas, from [felucca-bsp](https://github.com/hugelton/felucca-bsp) `2d37ec8` (#12): `fl_wait_issued` and its host model unchanged, `fl_reset_busy` and the two call sites in `fm1_flash.h`. felucca-bsp's files carry no "Incompatible With Secondary Licenses" notice, so they are combined with this GPL-3.0-only code under MPL-2.0 section 3.3 | MPL-2.0 (`LICENSES/MPL-2.0.txt`) | `firmware/hal/fm1_flash_wait.h`, `tests/flash_wait_test.c`; the lines named in `firmware/hal/fm1_flash.h` |
| The four FM6 voices | GPL-3.0-only; PurpleMonkey's own, written for it (no factory ROM data of any instrument) | `tools/gen_pm_patches.py` |
| The voice's words (LPC frames) | GPL-3.0-only for the tool and the player. The frames in the tree were analysed from macOS voice Samantha (female): they are analysis numbers (pitch, loudness, filter coefficients), and do not include audio recordings. (`tools/gen_pm_speech.py --src DIR` can re-make them from any recordings). No Speak & Spell or TMS5100 ROM or table data | `tools/gen_pm_speech.py`, `firmware/src/pm_speech.c`, `firmware/src/pm_speech_data.h` |
| Artwork: the original concept sheets and the Monkey, Cat, Dog and Llama rigs (by Quixotic7), plus the procedural storybook rigs for Bird, Stork, Frog, Owl, Turtle and Octopus and upgraded world backdrops (this fork) | distributed with the project under GPL-3.0-only; provenance in `assets/purplemonkey/README.md` | `assets/purplemonkey/`, `tools/rig_art_lib.py`, `tools/make_rig_*.py`, `web/pm_site/img/`, `docs/img/` |

SLOOP's licensing note says its *code* is GPL-3.0-only and that some Felucca *assets* (an icon atlas, a panel
image, the Hügelton Sample Pack) are not; none of those assets is used or present here: the drum sounds are
synthesised by the code above.

The package `./build.sh` makes carries the three JieLi SDK files described below (Apache-2.0), as ChoralRoot's does.
The first released package is 0.10.

---

# Felucca licensing

Felucca is free software, licensed under the GNU General Public License, version 3 only
(`GPL-3.0-only`, full text in `LICENSE`). That covers the code and its own assets. A few
bundled or ported parts keep their own licences; they are listed below, and their licence
texts are in `LICENSES/`.

Copyright (C) 2026 Leo Kuroshita (@kurogedelic), Hügelton Instruments

## What is GPL-3.0-only

Every file in this tree that carries an `SPDX-License-Identifier: GPL-3.0-only` header:

- the firmware: `firmware/` (app, HAL, update loader)
- the build script and tools: `build.sh`, `tools/`
- the web pages (installer, editor) and their tests: `web/` (not the Fukiai font, below)
- the host tests: `tests/`

Three source files are ports and keep the licence of their originals:
`firmware/src/phys_dsp.c` (DaisySP, MIT), `firmware/src/phys_symp.c` (Rings, MIT), and `firmware/src/cz_native.c`
(MAME uPD933, BSD-3-Clause; through Melodee's CZ-1 engine, below). The FM6 engine
(`firmware/src/fm6_core.c`, `firmware/src/eng_fm6.c` and its patches, the bank and the SysEx: Melodee's, below) restates
MSFA (Apache-2.0) and Dexed (GPL-3.0-or-later) in fixed-point C. The firmware built with them is GPL-3.0-only as
a whole.

You may use, study, change and share Felucca under the GPL. If you distribute Felucca, or
firmware derived from it, you must also give your recipients its complete corresponding
source under the same licence. That includes devices that ship with modified Felucca inside.

## Hügelton Instruments' own work

All by Hügelton Instruments (Leo Kuroshita), in this tree:

| What | Licence | Where |
| --- | --- | --- |
| Felucca: firmware, tools, web pages, tests | GPL-3.0-only | `LICENSE` |
| The PHASE engine's waveforms: a C port of the oscillator of CrispyZebra (<https://github.com/hugelton/CrispyZebra>) | GPL-3.0 | `firmware/src/eng_phase.c` |
| The DRUM voices and kit | GPL-3.0-only | `firmware/src/drum_voice.c`, `firmware/src/eng_drum.c` |
| The Hügelton Sample Pack: Felucca's drum sounds, made by `tools/gen_waves.py` (not CC0) | GPL-3.0-only | `tools/gen_waves.py` |
| The panel picture | GPL-3.0-only | `docs/panel.jpg` |
| The Fukiai icon font (<https://github.com/hugelton/Fukiai>): the firmware's icons (rasterised at build time by `tools/gen_aa_icons.py`) and the web editor's | MIT | `web/fukiai.ttf`, `LICENSES/MIT-Fukiai.txt`, `web/FUKIAI-LICENSE.txt` |

## Third-party material

| What | Licence | Where |
| --- | --- | --- |
| Inter Tight font by The Inter Project Authors: the UI text, rasterised into the firmware at build time (`tools/gen_aa_font.py`; the generated tables are not offered as a font, and the font declares no Reserved Font Name) | SIL OFL 1.1 | `assets/fonts/InterTight[wght].ttf`, `LICENSES/OFL-InterTight.txt` (also `assets/fonts/OFL.txt`) |
| DaisySP by Electrosmith, Corp and Emilie Gillet (<https://github.com/electro-smith/DaisySP>): the PHYS engine's modal and string models and the resonator, ported to fixed point | MIT | `firmware/src/phys_dsp.c`, `LICENSES/MIT-DaisySP.txt` |
| Rings by Emilie Gillet (<https://github.com/pichenettes/eurorack>): the PHYS engine's sympathetic strings, ported to fixed point | MIT | `firmware/src/phys_symp.c`, `LICENSES/MIT-Rings.txt` |
| Melodee by Kerem Kilic (Ellic Studio), a fork of Felucca (<https://github.com/keremimo/melodee>): ChoralRoot's FM6 engine (Dexed's rendering, 16 voices, DX7 SysEx import / export, the 32-voice bank, Melodee's factory voices F9..F24), the voice model it needs (voice slots, the budget in units, the engine hooks; `core.h`, `voice.c`, `engines.c`'s engine state), the FM6 tables of `tools/gen_tables.py` and its FM6 test; `eng_fm6.c`, `fm6_core.c`, `fm6_bank.c`, `fm6_store.c` and `tests/fm6_test.c` carry "Modifications Copyright (C) 2026 Kerem Kilic (Ellic Studio)" (kept as they are) | GPL-3.0-only | `firmware/src/eng_fm6.c`, `firmware/src/fm6_core.c`, `firmware/src/eng_fm6_rom.h`, `firmware/src/fm6_bank.c`, `firmware/src/fm6_store.c`, `tests/fm6_test.c` |
| MSFA (Music Synthesizer for Android, Copyright 2012 Google Inc.) and Dexed (Copyright 2013-2025 Pascal Gauthier, <https://github.com/asb2m10/dexed>; portamento rates by Jean Pierre Cimalando), through Melodee: the FM6 engine restates their synthesis in fixed-point C so that it renders the samples Dexed renders (MSFA's envelopes, pitch envelope, LFO, operator kernels and Dx7Note, Apache-2.0; Dexed's MARK I and OPL engines and its voice handling, GPL-3.0-or-later); their DX7 measurement tables and the tables Dexed computes at start are used as data. The FM6 factory patches are Felucca's own (F1..F8) and Melodee's own (F9..F24) | Apache-2.0, GPL-3.0-or-later | `firmware/src/fm6_core.c`, `firmware/src/eng_fm6.c`, `tools/gen_tables.py`, `LICENSES/Apache-2.0-msfa.txt` |
| Melodee by Kerem Kilic (Ellic Studio), its CZ-1 engine (docs/CZ1.md): native Casio CZ-1 tones (the 144-byte tone, its check and panel values, the eight-point envelopes, the 64 factory tones' build tools), the eight 16-tone banks, Casio tone SysEx in / out; `cz_store.c` and `cz_bank.c` carry "Copyright (C) 2026 Kerem Kilic (Ellic Studio)", `eng_cz.c` keeps Leo Kuroshita's and Kerem Kilic's lines of the envelope it took from Melodee's `eng_phase.c` (kept as they are) | GPL-3.0-only | `firmware/src/eng_cz.c`, `firmware/src/cz_patch.h`, `firmware/src/cz_edit.h`, `firmware/src/cz_legacy.h`, `firmware/src/cz_bank.c`, `firmware/src/cz_store.c`, `tools/gen_cz1_factory.py`, `tools/make_cz1_factory.py` |
| Melodee's USB audio (Melodee 0.11.1, <https://github.com/keremimo/melodee>; docs/USB-AUDIO.md): its UAC1 multichannel recording function, its endpoint service, the capture ring and the clock servo, the configuration rebuilt without the function when switched off; ChoralRoot re-cut it for six capture channels and left out Melodee's stereo playback function. `usb_audio.c`, `usb_audio_stream.c` and `usb_audio_desc.h` keep Melodee's header (Leo Kuroshita, Hügelton Instruments) with a line for ChoralRoot's changes | GPL-3.0-only | `firmware/src/usb_audio.c`, `firmware/src/usb_audio_stream.c`, `firmware/src/usb_audio_desc.h`, `firmware/src/usb.c` |
| MAME uPD933 device model by Devin Acker: native CZ phase functions, envelope rate law and logarithmic amplitude adapted to fixed-point C (through Melodee) | BSD-3-Clause | `firmware/src/cz_native.c`, `LICENSES/BSD-3-Clause-uPD933.txt` |
| klattsch by Tony Gies (<https://github.com/tgies/klattsch>): design reference for the VOICE engine; no code copied. Formant data from Klatt (1980) / Hillenbrand et al. (1995) | MIT (klattsch) | credit only |
| JieLi AC79 SDK by JieLi Technology: three of its files go into every `.fwsc` package (below); they are vendored in `tools/sdk/` with the SDK's licence | Apache-2.0 | `tools/sdk/LICENSE`, `LICENSES/Apache-2.0.txt` |

On the device, HOME held > ABOUT opens the information screen; turning PRESETS scrolls on into
CREDITS, a short list of these authors, licences and source URLs.

## JieLi SDK files in the packages (Apache-2.0)

A `.fwsc` package made by `tools/build.py` (with `tools/fm1pkg_make.py`; this is the package the
web installer installs) holds three unmodified files from the JieLi AC79 SDK
(<https://gitee.com/Jieli-Tech/fw-AC79_AIoT_SDK>, `cpu/wl82/tools/`). They are read from your SDK
checkout at build time when one is present, else from `tools/sdk/` where the three files are vendored, unmodified,
with the SDK's `LICENSE` (see BUILDING.md and `tools/sdk/README.md`).

| File in the package | What it is |
| --- | --- |
| `uboot.boot` | the first-stage boot loader (SPL) |
| `cfg_tool.bin` | the chip configuration block |
| `eq_cfg_hw.bin` | the default hardware EQ table |

They are licensed under the Apache License, Version 2.0 (`LICENSES/Apache-2.0.txt`), not under
the GPL, and their copyright stays with JieLi Technology. The SDK has no NOTICE file. Apache-2.0
files may be distributed together with GPL-3.0 code; Felucca itself stays GPL-3.0-only.

Every distribution of a package carries the licence texts with it: the release folder
(`tools/build.py --release`) and the site (`web/make_site.py`, next to the package in
`firmware/` and linked from the installer page).

## No vendor material

No M-VAVE material is part of Felucca. The firmware links no vendor code and contains no vendor
data, and the packages hold only Felucca and the three SDK files above. The installer's
"Return to official V15" holds only the official file's size and SHA-256: you select the
official firmware file you downloaded yourself, and it is checked and installed in your browser,
never uploaded or redistributed.

## Contributions

Contributions are welcome under GPL-3.0-only.

## Trademarks

"Felucca" and "Hügelton Instruments" are names of Hügelton Instruments.

"M-VAVE" and "FM-1" are trademarks of their respective owners. Felucca is independent
firmware that runs on FM-1 hardware. It is not affiliated with, endorsed by or supported
by those owners.

## Radio

Felucca never enables the Bluetooth / Wi-Fi radio of the hardware.
