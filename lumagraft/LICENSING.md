# Licensing

Lumagraft as a whole is distributed under **GPL-3.0-only** ([LICENSE](LICENSE)). Its parts keep their own notices:

| Part | From | Licence |
| --- | --- | --- |
| `app/app.c`, `app/engine/chain.c`, `app/engine/jpeg.c`, `app/engine/lg.h`, `app/engine/logo.c`, `app/engine/logo.h`, `app/engine/logo_shape.h`, `app/engine/out.c`, `app/words.tsv`, `app/site/pages.py`, `app/site/theme.py`, `app/site/theme.css`, `install.sh`, `serve.sh`, `site.sh`, `test.sh`, `tools/` | Lumagraft, by hacha | GPL-3.0-only |
| `app/tests/`, `app/docs/` (the manuals and their screenshots), `app/site/landing.md`, `app/site/landing.ja.md`, `README.md`, `app/README.md`, `LICENSING.md`, `firmware.json`, `fmhub.json`, `.gitignore`, `.gitmodules` (these have no licence header) | Lumagraft, by hacha | GPL-3.0-only |
| `app/engine/vjpeg.c` (modified) and `app/engine/vjpeg_tables.h` (unchanged): the JPEG encoder and its tables | [Synthesthetic](https://github.com/michaeljsmalley/synthesthetic) by its contributors | GPL-3.0-only |
| `app/app.h`, `app/fm1.toml` (changed by hacha), `app/.gitignore` (unchanged); the last two have no licence header | [fm1-base](https://github.com/charlesvestal/fm1-base)'s template by Charles Vestal | MPL-2.0 |
| `build.sh` | [AMB-1](https://github.com/charlesvestal/fm1-amb)'s by Charles Vestal, changed by hacha | MPL-2.0 |
| `.github/workflows/release.yml` | [fm1-base](https://github.com/charlesvestal/fm1-base)'s template by Charles Vestal (after X0X's and Melodee's), filled in | MPL-2.0 |
| `base/` (submodule, the `usb-video` branch of [hacha/fm1-base](https://github.com/hacha/fm1-base)) | [fm1-base](https://github.com/charlesvestal/fm1-base) by Charles Vestal, on felucca-bsp from [Felucca](https://github.com/hugelton/Felucca) by Leo Kuroshita | MPL-2.0, and other licences for some parts (`base/LICENSING.md`) |
| The USB camera in `base/bsp/` (`chip/uvc.c`, `chip/uvc_desc.h`), built into the firmware | Derived from [Synthesthetic](https://github.com/michaeljsmalley/synthesthetic), in [hacha/felucca-bsp](https://github.com/hacha/felucca-bsp) | GPL-3.0-only |

MPL-2.0 is file-level: the MPL files stay MPL-2.0 (changes to them too) and may be combined with GPL code
(MPL-2.0 section 3.3).

The nodes follow the functions of [hydra](https://github.com/hydra-synth/hydra) (AGPL-3.0) and of
[hydra-synth](https://github.com/hydra-synth/hydra-synth), and the names on the screen follow the fork
[hacha/hydra-synth](https://github.com/hacha/hydra-synth). No code of hydra, hydra-synth or the fork is used.

## Third-party material

| What | Licence | Where |
| --- | --- | --- |
| Font: Barlow Semi Condensed (The Barlow Project Authors), built into the firmware | SIL OFL 1.1 | `base/assets/fonts/`, with its licence |
| JieLi AC79 SDK: `uboot.boot`, `cfg_tool.bin`, `eq_cfg_hw.bin` are read from your SDK checkout at build time and placed in the package; no SDK files are in this tree | Apache-2.0 | <https://gitee.com/Jieli-Tech/fw-AC79_AIoT_SDK>; the licence is in `base/bsp/LICENSES/Apache-2.0.txt`, and beside the package on the site |
| m-bootloader by Julius Vitkauskas, which the install page offers as an option | MIT | `base/web/m-bootloader/`, with its licence |

## Trademarks

"M-VAVE" and "FM-1" are trademarks of their respective owners, used here only to say what hardware Lumagraft runs on.
Lumagraft is independent firmware; it is not affiliated with, endorsed by or supported by any of them.

## Radio

Lumagraft never enables the Bluetooth / Wi-Fi radio of the hardware (`ble = false` in `app/fm1.toml`).
