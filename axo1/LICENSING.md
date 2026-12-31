# AXO-1 licensing

GNU General Public License, version 3 only (`LICENSE`).

| What | From | Licence |
| --- | --- | --- |
| `firmware/hal/`, `firmware/loader/`, `firmware/src/{libc,lcd,gfx,usb,storage,ota,midi_uart}.c`, the build, package and install tools | [Felucca](https://github.com/hugelton/Felucca), Copyright (C) 2026 Leo Kuroshita (@kurogedelic), Hügelton Instruments, as changed for [X0X](https://github.com/charlesvestal/fm1-x0x), [AMB-1](https://github.com/charlesvestal/fm1-amb) and [DUB-1](https://github.com/sbegueria/fm1-dub), then here | GPL-3.0-only |
| `firmware/src/app/{panel,plat_fm1,main_fm1}.c`, the glyph tools | DUB-1 (from X0X and AMB-1), adapted | GPL-3.0-only |
| `firmware/src/dsp/`, `firmware/src/app/{ui,draw,scene,mascot}.c`, `web/`, `tests/`, `tools/gen_drums.py` | written for AXO-1 | GPL-3.0-only |
| `web/fm1ota.js`, `web/fm1pkg.js`, `tests/ota_fake.mjs` | Felucca and DUB-1, adapted | GPL-3.0-only |
| The reverb's layout | Jon Dattorro's published plate design | an idea, not code |
| Barlow Semi Condensed, Terminus | The Barlow Project Authors; Dimitar Toshkov Zhekov | SIL OFL 1.1, `assets/fonts/` |
| `uboot.boot`, `cfg_tool.bin`, `eq_cfg_hw.bin`, inside the package | [JieLi AC79 SDK](https://gitee.com/Jieli-Tech/fw-AC79_AIoT_SDK) | Apache-2.0, `LICENSE-APACHE` |

"M-VAVE" and "FM-1" belong to their owners. AXO-1 is not affiliated with them. It never switches the radio on.
