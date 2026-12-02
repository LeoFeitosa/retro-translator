# Third-party software

The Windows package bundles the following software. Each keeps its own license.

## Genesis Plus GX

Mega Drive emulator core, libretro port, commit `f27655b592ef43f317272d79883bcaa10d3ac8ad` of
<https://github.com/libretro/Genesis-Plus-GX>, with one function added by Retro Translator
(included in `genesis-plus-gx-source.zip`).

Copyright (c) 1998-2003 Charles MacDonald, (c) 2007-2026 Eke-Eke, some portions copyright Nicola Salmoria and the MAME
team. Redistributions may not be sold, nor may they be used in a commercial product or activity. The complete source
code of the modified core travels inside `retro-translator.exe` as `genesis-plus-gx-source.zip`, with its full license
in `LICENSE.txt`: run `retro-translator.exe --third-party-sources` to write it next to the executable.

## Yabause

Saturn emulator core, libretro port, commit `8926b0c6c347f8c5c755911ddb0ac695420ffbf8` of
<https://github.com/libretro/yabause>, with one function added by Retro Translator. GNU General Public License
version 2. Copyright (c) the Yabause team (see `AUTHORS` in its source). Only in the packages that carry Saturn: the
complete source code of the modified core travels inside the executable as `yabause-source.zip`
(`retro-translator.exe --third-party-sources` writes it next to the executable).

## Apertium

Machine translation programs (lttoolbox, apertium, apertium-lex-tools; official Windows build from
<https://apertium.projectjj.com/windows/nightly/>) and the language pairs
[apertium-en-es](https://github.com/apertium/apertium-en-es), [apertium-fr-es](https://github.com/apertium/apertium-fr-es) and
[apertium-es-pt](https://github.com/apertium/apertium-es-pt),
compiled for this package. GNU General Public License (version 2 for the language pairs). The source of the language
pairs used travels inside `retro-translator.exe` as `apertium-pairs-source.zip` (written next to it by
`retro-translator.exe --third-party-sources`); the programs' source is at <https://github.com/apertium>.

## Python and libraries

- Python (PSF License), compiled and packaged with Nuitka (Apache License 2.0).
- NumPy (BSD), Pillow (MIT-CMU), pygame (LGPL 2.1, with SDL 2 under the zlib license).
- wordfreq (Apache 2.0); its word frequency data is CC BY-SA 4.0, by Robyn Speer and contributors, built from
  sources listed at <https://github.com/rspeer/wordfreq>.

## Japanese and Chinese

- Kana to kanji conversion data from the [Mozc](https://github.com/google/mozc) open-source dictionary
  (BSD 3-Clause), which is based on IPAdic (mecab-ipadic-2.7.0; IPAdic license) and the Okinawa dictionary; their
  license texts are in Mozc's `src/data/dictionary_oss/README.txt`.
- Offline neural translation: [NLLB-200 distilled 600M](https://huggingface.co/facebook/nllb-200-distilled-600M)
  (CC-BY-NC 4.0, Meta AI; games in English, French and Spanish) and
  [M2M100 418M](https://huggingface.co/facebook/m2m100_418M) (MIT license; Japanese and Chinese), converted to
  [CTranslate2](https://github.com/OpenNMT/CTranslate2) (MIT); SentencePiece (Apache 2.0).
- Pixel font of the program's screens and glyph shapes for reading Japanese and Chinese text: [GNU Unifont](https://unifoundry.com/unifont/) (GPL 2+ with
  font embedding exception, or SIL OFL 1.1).
- Glyph shapes: Shinonome 16-dot font (public domain), from the Electronic Font Open Laboratory.
- Glyph shapes for 8x8 Japanese text: Misaki font (美咲フォント), Copyright (C) 2002-2021 Num Kadoma; free license:
  unlimited permission to use, copy and distribute, with or without modification, commercially or not.
