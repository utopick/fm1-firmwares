# What is in here, and whose it is

- **Super FM-1 Bros** (`app/`, `docs/`, `host/`, `tests/`, `tools/`): MPL-2.0, see [LICENSE](LICENSE).
- **`docs/firmware/super-fm1-bros.fwsc`** is built from this source and
  - [fm1-base](https://github.com/tidelands/fm1-base/tree/8b7e16b8caf75a61c2de6552c133ae41ec2f6d3d) and [felucca-bsp](https://github.com/hugelton/felucca-bsp/tree/9baba54e89e86ef624b4cba929ec4734655ba003), MPL-2.0. You can get their source at those addresses. The only changes, to build tools and the PC simulator, are in `tools/fm1-base-windows.patch`, also under MPL-2.0. Their notices: [fm1-base](LICENSES/NOTICE-fm1-base.txt), [felucca-bsp](LICENSES/NOTICE-felucca-bsp.txt).
  - three files of the JieLi AC79 SDK (`uboot.boot`, `cfg_tool.bin`, `eq_cfg_hw.bin`), Copyright (c) Zhuhai Jieli Technology Co., Ltd., [Apache-2.0](LICENSES/Apache-2.0.txt).
  - the Barlow Semi Condensed font, by The Barlow Project Authors, [SIL OFL 1.1](LICENSES/OFL-1.1-Barlow.txt).
- **`docs/player.wasm`** is built from `app/` and `tools/player.c`.
- **`docs/art/`** is original pixel art drawn by `tools/art.py`, and the Press Start 2P font, by The Press Start 2P Project Authors, [SIL OFL 1.1](LICENSES/OFL-1.1-PressStart2P.txt).

**No Nintendo game, graphics, music or program code is included**, and no ROM hack or patch. The source does contain
short facts about the original game, such as addresses, tile numbers and Game Genie codes, needed to work with a copy
the user already has. `tools/check_clean.mjs` checks every file before it is published.

Use it only with games you have the right to use. Please don't share firmware that has games in it, and don't ask for
ROMs or post links to them here.

Nintendo, Super Mario Bros. and NES are trademarks of Nintendo. Game Genie, FM-1 and M-VAVE are trademarks of their
owners. The names are used only to say what this works with. This is a free, unofficial fan project, not made, approved
or supported by any of them. If you own rights in something here and see a problem, please open an issue.
