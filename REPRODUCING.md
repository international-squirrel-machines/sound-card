# Reproducing the ISM sound card

The standalone generator lives in `scripts/build_sound_card.py`.

Pinned shared checkouts (CI / local):

- `ism-kicad-library` → `03ef1296e7b5082cb1ba091fed146666599f1cbb` as `.deps/library`, then `ln -sfn .deps/library common` and `ln -sfn library .deps/common`
- `ism-hardware-build-tools` → `c3c0c61636a2f96c0ee50e68ff98bfe933381b8f` (overlay as `scripts/` beside the device generator)
- `ism-cad-verifier` → `69b12c03051669784ef25d67d9bab177906ffdce` as `tools/` for `tools/cad_verify.py`

Generate board and fab outputs with `python3 scripts/build_sound_card.py` (needs KiCad 8 + `common/kicad`). Export mechanical parts with `cd shell && ./export.sh`. Build firmware under `firmware/` with CMake against the Pico SDK.
