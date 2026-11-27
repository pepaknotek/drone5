# drone5

A 5-inch FPV drone with self-designed PCBs (KiCad).

## Layout
- `hardware/lib/` – shared KiCad library (symbols `drone5.kicad_sym`, footprints `drone5.pretty`)
- `hardware/fc/` – flight controller (STM32F405, ICM-42688-P, Betaflight target FOXEERF405V2 pinout)

## Using the library in a KiCad project
Preferences > Manage Symbol Libraries > Project Specific Libraries: add `drone5` with path
`${KIPRJMOD}/../lib/drone5.kicad_sym`. Same for footprints with `${KIPRJMOD}/../lib/drone5.pretty`.
