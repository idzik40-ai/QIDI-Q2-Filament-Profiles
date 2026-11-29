# QIDI Q2 filament profiles

[Polski](README_PL.md)

Quality-oriented starting profiles for **QIDI Q2 and Q2 Combo, 0.4 mm nozzle, 1.75 mm filament**. Based on the factory presets supplied with QIDI Studio V02.07.02.73. Q2 Combo uses the Q2 preset. Q2C is a separate machine preset.

## Import

1. Download the binary `.qdsflmt` from a manufacturer directory using GitHub's **Download raw file**.
2. Enable **Q2 0.4 nozzle** in QIDI Studio, then choose **File → Import → Import Configs**.
3. Select the imported filament and the stock textured PEI plate. If using QIDI Box, verify the physical slot mapping before sending the print.

| Manufacturer | Profiles | Material documentation |
| --- | --- | --- |
| [Fiberlogy](Fiberlogy/) | Easy PETG, Easy PLA, Easy PLA White, ASA, Easy ABS, PCTG, FiberFlex 40D, Nylon PA12, Nylon PA12+CF15, Nylon PA12+GF15 | [Easy PETG](https://fiberlogy.com/filamenty/petg/easy-petg/), [Easy PLA](https://fiberlogy.com/en/filaments/pla-en/easy-pla-en/) |
| [SUNLU](SUNLU/) | 40 profiles covering PLA, PETG, ABS, ASA, TPU, PP, nylon, PC and support materials | [SUNLU comparison](https://www.sunlu.com/wiki/fdm-performance-comparison) · [Settings and downloads](README_PL.md#rozszerzenie-sunlu) |
| [Prof. LAB](Prof-LAB/) | TPU 95A Gray, PETG Black, PETG Matte Black, PLA Matte, ABS+ Black | [Product data](https://professionallab.cz/pl/products/prof-lab-tpu-gray-seda-1-kg) |
| [Spectrum](Spectrum/) | 33 profiles covering The Filament Lite, PLA, PETG, PCTG, ABS, ASA, HIPS, S-Flex and nylon | [Spectrum comparison](https://spectrumfilaments.com/en/material-comparison/) · [Settings and downloads](README_PL.md#rozszerzenie-spectrum) |
| [ROSA3D](ROSA3D/) | PETG Standard, PETG Standard HS, PCTG, PLA Starter | [TDS](https://rosa3d.pl/wp-content/uploads/2019/11/TDS-PET-G-Standard-EN.pdf) |
| [Devil Design](Devil-Design/) | PETG, PA12 Natural, PLA, ABS+, ASA, TPU 55D | [Product card](https://devildesign.pl/download/PET-G_-_product_card.pdf) |

Fiberlogy Easy PETG and ROSA3D PETG Standard specify drying at 60°C for 4 h. Fiberlogy Easy PLA specifies 50°C for 4 h. Easy PLA White uses the manufacturer's 230°C minimum. Easy PLA Aurora is outside the stock nozzle scope because Fiberlogy suggests a 0.5 mm nozzle or larger. Feed TPU 95A from an external spool. See the [QIDI Box compatibility list](https://qidi3d.com/products/qidi-box).

Archive integrity, preset inheritance and material documentation were reviewed. Import in QIDI Studio and physical printing are untested. Flow ratio, pressure advance and retraction inherit QIDI defaults. Volumetric limits are starting values and may need calibration. See the Polish settings tables for material-specific chamber temperatures. The Fiberlogy PA12 CF/GF profiles require a wear-resistant nozzle and an external dry feed. Feed PA12 from a dry external spool holder and use a nylon-compatible adhesive on textured PEI. See the [Polish settings table](README_PL.md#ustawienia-startowe) for all setpoints and material sources. Polar Cooler is controlled through the device or print send options. Plate temperatures were checked for the stock textured PEI surface.

[MIT license](LICENSE) applies to the original presets and documentation. The packages reference factory presets from the local QIDI Studio installation.
