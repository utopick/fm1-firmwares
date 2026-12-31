# Licensing

Rasterbloom is GPL-3.0-only (LICENSE).

- `base/`: fm1-base (MPL-2.0) and felucca-bsp, a git submodule; their files keep their own notices.
- `app/app.h` and the build scripts come from fm1-base's template and AMB-1 (MPL-2.0) and keep their notices.
- `app/engine/vjpeg.c` (modified: encoded in rows, with restart markers), `app/engine/vjpeg_tables.h`: from Synthesthetic
  (https://github.com/michaeljsmalley/synthesthetic, GPL-3.0-only), by the Synthesthetic contributors; the tables are
  ITU-T T.81 Annex K as reproduced in stb_image_write.h v1.16 (public domain).
- `base/bsp/chip/uvc.c`, `base/bsp/chip/uvc_desc.h` (the USB camera, on the `rasterbloom` branches of fm1-base and
  felucca-bsp): GPL-3.0-only, derived from Synthesthetic's video part (the Synthesthetic contributors). With them the
  firmware as a whole is GPL-3.0.
- Everything else: GPL-3.0-only, Copyright (C) 2026 hacha.
