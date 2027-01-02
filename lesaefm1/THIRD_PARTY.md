# Third-party components and licences

What a USB-only LESAEFM1 build (`tools/build.py app --no-ble`, fm1-base c191340, felucca-bsp 34a15b9) is made of, and
under which terms. Checked against the files themselves and fm1-base's `LICENSING.md`, `NOTICE` and `CREDITS.md`;
where a statement rests on another project's documentation rather than on a licence file seen here, it says so.

## In the distributed firmware (the `.fwsc` package)

| Component | Licence | Where | Notes |
| --- | --- | --- | --- |
| LESAEFM1's own code (`app/`, `core/`) | MPL-2.0 (`LICENSE`) | this repository | SPDX header in each file; copyright holder as identified in NOTICE |
| fm1-base platform code (`device/`, `lib/`, `include/`, the parts the build compiles) | MPL-2.0 | fm1-base c191340 | origin of each part and the permissions that made it MPL-2.0: fm1-base `LICENSING.md` |
| felucca-bsp (board support, update loader `loader/ota.bin`) | MPL-2.0 | fm1-base `bsp/` (34a15b9) | its `NOTICE` names the contributors and agreements |
| "LESAE Sans" bitmap tables (`app/easel_font.h`) | GUST Font License (LPPL 1.3c instance) | this repository | Derived Work of TeX Gyre Heros 2.004; obligations met as `fonts/NOTICE.md` describes |
| Barlow Semi Condensed, rasterised by fm1-base's build | SIL OFL 1.1 (`LICENSES/OFL-1.1-Barlow.txt`) | fm1-base `assets/fonts/` | the OFL text must travel with the binary |
| JieLi AC79 SDK files in the package: `uboot.boot`, `cfg_tool.bin`, `cfg/eq_cfg_hw.bin` | Apache-2.0, **as fm1-base documents it** (`LICENSES/Apache-2.0.txt`) | the builder's SDK checkout (AC79NN_SDK_V1.2.1_2023-12-13, SHA-256 pinned by fm1-base's build) | binary files, not in this repository. Root Apache-2.0 LICENSE verified at SDK commit d179b4484759423312073f5fbb232501aa491047; all three binary SHA-256 hashes match the pinned build inputs. No separate licence was found alongside these binaries. Public redistribution remains subject to verification of any additional applicable terms. |

Not in a USB-only build (`--no-ble`): JieLi's binary Bluetooth and Wi-Fi libraries, lwIP, fm1-base's own Bluetooth
and Wi-Fi stacks (and their Apache-2.0 / BSD-2-Clause parts), Ableton Link (GPL-3.0-only, opt-in, off), FatFs (SD
card, off). Checked: the build links no library for the radio (`b_libs` empty), and the ELF names none of them.
`fm1.toml` keeps `ble = true` for the development builds; a release must be built with `--no-ble` (or `ble = false`)
for this inventory to hold.

## Used to build, not distributed

| Tool | Licence | Notes |
| --- | --- | --- |
| JieLi Linux toolchain (`jieli-linux-toolchains-20260730.1`, set up by fm1-base `tools/setup_toolchain.sh`) | **not stated in the toolchain's files** (its README has no licence) | compiles and links the firmware; no toolchain library is linked into a USB-only build (the link has no `-lc`/`-lm`/runtime archives). fm1-base also supports the open pi32v2-llvm toolchain (<https://github.com/jvitkauskas/pi32v2-llvm>, untested here) |
| Python 3, Pillow, FreeType | their own (PSF, MIT-CMU / HPND, FTL or GPL-2.0) | font rasterising, image tools |
| A host C compiler (gcc / clang) | GPL-3.0 with runtime exception / Apache-2.0 with LLVM exception | the simulator and tests |

## In the repository, not in the firmware

| What | Licence | Notes |
| --- | --- | --- |
| `fonts/tex-gyre-heros/` (the unmodified fonts) | GUST Font License | kept so the Derived Work's source travels with it (LPPL 6d) |
| `app/tests/fixtures/*.img.gz` | the project's own | flash images made by earlier builds of this firmware's simulator, for the migration tests |

## Promotional material (outside the repository)

The screenshots, Boot Art frames and sounds in `easel-fm1-promo/` are rendered by this firmware's own simulator
from its own code and factory presets: no third-party samples, images or effects. The slide text uses DejaVu Sans
(Bitstream Vera licence / public-domain changes), as installed on the build machine.
