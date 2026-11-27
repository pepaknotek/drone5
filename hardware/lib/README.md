# drone5 – KiCad knihovna pro letový řadič (FC)

Formát KiCad 7, otevře se v KiCadu 7, 8, 9 i 10 (otestováno přes `kicad-cli` 7.0.11).

## Jak přidat do projektu

1. Zkopíruj složku `lib/` do kořene KiCad projektu (vedle `.kicad_pro`).
2. Zkopíruj `sym-lib-table` a `fp-lib-table` taky do kořene projektu
   (pokud už tam jsou, jen do nich přidej řádek `lib ...`).
3. Otevři projekt. Knihovny se jmenují `drone5`.

## Co je v knihovně (vlastní díly)

| Díl | Symbol | Footprint | Zdroj |
|---|---|---|---|
| ICM-42688-P (gyro, SPI) | `drone5:ICM-42688-P` | stock `Package_LGA:Bosch_LGA-14_3x2.5mm_P0.5mm` | TDK DS-000347 Rev 1.2, tab. 9 |
| AT7456E (analogové OSD) | `drone5:AT7456E` | stock `Package_SO:TSSOP-28-1EP_4.4x9.7mm_P0.65mm_EP2.74x4.75mm_ThermalVias` | AT7456E-S402-V1.1 (LCSC C82351) |
| Montáž 30,5×30,5 mm, díry 4,0 mm pro gumové silentbloky M3 | – | `drone5:FC_Mount_30.5x30.5mm_Hole4.0mm_Grommet` | standard FC stacku |
| Montáž 30,5×30,5 mm, díry 3,2 mm (pevně M3) | – | `drone5:FC_Mount_30.5x30.5mm_Hole3.2mm_M3` | standard FC stacku |

Footprinty pro oba čipy jsou ze standardní knihovny KiCadu, protože tam pouzdra
už jsou správně (stejný LGA-14 používá KiCad pro TDK IIM-42652, což je
průmyslová verze ICM-42688-P se stejným pinoutem; je to i stejná stopa jako BMI270).

### ICM-42688-P – zapojení podle datasheetu
- Pin 7 (RESV) **na GND** (v symbolu `RESV(GND)`).
- Piny 2, 3, 10, 11 (RESV): nezapojit nebo na GND.
- Pin 9 INT2/FSYNC: na GND, pokud se nepoužívá.
- SPI: AP_CS, AP_SCLK, AP_SDI (pin 14), AP_SDO (pin 1). INT1 na EXTI pin MCU.
- Blokování: VDD 0,1 µF + 2,2 µF, VDDIO 10 nF (X7R, co nejblíž pinům).

### AT7456E – zapojení podle datasheetu
- Krystal 27 MHz mezi CLKIN a XFB.
- DVDD, AVDD, PVDD: každý 0,1 µF ke své zemi. PGND spojit s AGND v jednom bodě.
- VIN: vazební kondenzátor 0,1 µF (povinný).
- SAG: když se nepoužívá, spojit s VOUT.
- LOS, VSYNC, HSYNC: otevřený kolektor, pull-up 1 kΩ (nebo nezapojit, Betaflight je nepotřebuje).
- EP (pin 29) = AGND, připojit na zem kvůli chlazení.
- Pin 13 (SYNC_IN v tabulce datasheetu, u MAX7456 N.C.): nezapojovat.

### ⚠ Co ověřit před objednáním DPS
- **Velikost exposed padu AT7456E.** Výkres pouzdra v datasheetu je jen obrázek a
  rozměr EP jsem nemohl přečíst. Zvolil jsem menší plošku EP (2,74×4,75 mm),
  která pasuje pod běžné TSSOP-28-EP. Porovnej s výkresem v datasheetu.
- **Pinout 8pin konektoru ESC.** Každé 4v1 ESC má pořadí pinů jinak. Použij
  stock `Connector_Generic:Conn_01x08` + `Connector_JST:JST_SH_SM08B-SRSS-TB_1x08-1MP_P1.00mm_Horizontal`
  a pojmenuj sítě podle ESC, které koupíš.

## Díly, které už jsou ve standardních knihovnách (není potřeba nic kreslit)

| Funkce | Symbol | Footprint |
|---|---|---|
| MCU STM32F405 | `MCU_ST_STM32F4:STM32F405RGTx` | `Package_QFP:LQFP-64_10x10mm_P0.5mm` |
| SPI flash (blackbox) 16 MB | `Memory_Flash:W25Q128JVS` | `Package_SO:SOIC-8_5.3x5.3mm_P1.27mm` |
| Barometr (volitelně) | `Sensor_Pressure:BMP280` | `Package_LGA:Bosch_LGA-8_2x2.5mm_P0.65mm_ClockwisePinNumbering` |
| USB-C | `Connector:USB_C_Receptacle_USB2.0_16P` | např. `Connector_USB:USB_C_Receptacle_HRO_TYPE-C-31-M-12` |
| ESD ochrana USB | `Power_Protection:USBLC6-2SC6` | `Package_TO_SOT_SMD:SOT-23-6` |
| Konektor ESC 8 pin | `Connector_Generic:Conn_01x08` | `Connector_JST:JST_SH_SM08B-SRSS-TB_1x08-1MP_P1.00mm_Horizontal` |
| Konektory RX/VTX/GPS (JST-SH) | `Connector_Generic:Conn_01x04` atd. | `Connector_JST:JST_SH_SM04B-SRSS-TB_1x04-1MP_P1.00mm_Horizontal` |
| Pájecí plošky pro dráty | `Connector:TestPoint` | `TestPoint:TestPoint_Pad_1.5x1.5mm` |
| Krystal 8 MHz / 27 MHz | `Device:Crystal_GND24` | `Crystal:Crystal_SMD_3225-4Pin_3.2x2.5mm` |
| Buck pro 5 V a 10 V ze 6S | např. `Regulator_Switching:LMR33630ADDA` (36 V vstup) | `Package_SO:Texas_HSOP-8-1EP_3.9x4.9mm_P1.27mm_ThermalVias` |
| LDO 3,3 V | `Regulator_Linear:AP2112K-3.3` | `Package_TO_SOT_SMD:SOT-23-5` |

Regulátory jsou jen návrh, vybírat je budeme při kreslení napájení.
