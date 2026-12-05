# Reproducing the ISM sound card

The source baseline is [monorepo revision 1e7f6c93](https://github.com/squirelworks/international-squirrel-machines/tree/1e7f6c93bb9fa88a6060b67d5cb8532861da5914/sound-card). The standalone generator lives in `scripts/build_sound_card.py`.

Generate board and fab outputs with `python3 scripts/build_sound_card.py`. Export mechanical parts with `cd shell && ./export.sh`. Build firmware under `firmware/` with CMake against the Pico SDK.
