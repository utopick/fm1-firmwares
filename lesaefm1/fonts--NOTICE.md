# Fonts in LESAEFM1

## TeX Gyre Heros (the Complex Oscillator's screens)

`tex-gyre-heros/` holds, unmodified, as published on CTAN (<https://ctan.org/pkg/tex-gyre-heros>, version 2.004):

| File | SHA-256 |
| --- | --- |
| `texgyreheros-regular.otf` | `6ae1a09d5a940367b7aaaa91ee8bd8a2c333bfe193e7096e23f931357d62081f` |
| `texgyreheros-bold.otf` | `b170162835f4efc288886dd4231406dc47e19b614cf4416836635599d44a7d60` |
| `GUST-FONT-LICENSE.txt` | `2bd69affc3da00715116f713f57eab9707e96daf3562ad0215987b15b9c16f73` |
| `README-TeX-Gyre-Heros.txt` | `cb41cbe4091a67a7a7b39df62553a7fc05f03e9014d7d1e148687967f3250188` |
| `MANIFEST-TeX-Gyre-Heros.txt` | `3263a067e409258be34027de883e618cc2c76c70135897835f65f3c569dec5d1` |

TeX Gyre Heros is (c) the GUST e-foundry, based on URW Nimbus Sans L (c) URW++ Design and Development Inc., and is
distributed under the **GUST Font License** (`GUST-FONT-LICENSE.txt`), an instance of the **LaTeX Project Public
License 1.3c or later** (<https://www.latex-project.org/lppl.txt>).

### What LESAEFM1 derives from it, and how it meets the licence

`tools/gen_easel_fonts.py` rasterises the two faces, with fm1-base's own rasteriser (`tools/gen_font.py`, imported,
unchanged), into bitmap tables at seven pixel sizes (`app/easel_font.h`), which are compiled into the firmware. The
tables are a Derived Work of TeX Gyre Heros, and the firmware a Compiled Work generated from it. So:

- **Notice of the changes (LPPL 6b):** the header of `app/easel_font.h` says what was done (rasterised at which sizes,
  which characters, with which tools) and nothing else was changed.
- **No implied support (LPPL 6c):** the same header says that the GUST e-foundry, URW++ and the TeX Gyre authors do not
  support it.
- **The original (LPPL 6d):** the unmodified Work is in this directory, with where to get it.
- **The Compiled Work (LPPL 7):** whoever receives the firmware must receive the Derived Work too: the firmware's
  source, with `app/easel_font.h`, goes with any firmware we distribute (the repository, or the tables beside a
  release's `.fwsc`), with this directory.
- **Renaming (GUST Font License, requested, not required):** the derived faces are called "LESAE Sans" (`ES_*`; "EASEL Sans" before task 09), not
  TeX Gyre Heros, and the derived file has a name of its own.

## Barlow Semi Condensed (the other pages)

The provisional pages still use fm1-base's faces (Barlow, SIL Open Font License 1.1): fm1-base's `LICENSING.md`.
