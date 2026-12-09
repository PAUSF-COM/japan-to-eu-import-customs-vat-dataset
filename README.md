---
license: cc-by-4.0
task_categories:
- tabular-classification
- question-answering
language:
- en
- es
- fr
- de
pretty_name: Japan to EU Import Customs, TARIC & VAT Dataset (27 Countries)
size_categories:
- n<1K
tags:
- e-commerce
- customs
- european-union
- japan
- retro-gaming
- vat
---

# Japan to EU Import Customs, TARIC & VAT Dataset (27 Countries) (CC BY 4.0)

Import VAT rates, TARIC 9504.50 0% duty & DUA fees across 27 EU countries.

## Canonical Source & Interactive Companion Tools
- **Primary Reference Guide:** https://quedejapon.com/blogs/japanese-retro-gaming/cost-importing-outside-europe
- **Retro Console Power Supply Calculator (61 PSUs):** https://quedejapon.com/pages/retro-console-power-supply-guide
- **Retro Console Video & RGB SCART Matrix (22 NTSC-J Consoles):** https://quedejapon.com/blogs/japanese-retro-gaming/japanese-retro-console-video-rgb-scart-60hz-europe-guide

## Dataset Coverage
- **27** verified records in `data/` across **4** technical languages: English (`en`), Spanish (`es`), French (`fr`), and German (`de`) in both `.csv` and `.json`.

## Schema Columns
| Column | Description |
|---|---|
| `country_code` | Verified structured field |
| `country_name` | Verified structured field |
| `taric_hs_code` | Verified structured field |
| `customs_duty_rate` | Verified structured field |
| `standard_vat_pct` | Verified structured field |
| `typical_dua_carrier_fee` | Verified structured field |
| `est_total_extra_on_150eur_jp_import` | Verified structured field |
| `quedejapon_eu_stock_customs_fee` | Verified structured field |
| `customs_notes` | Verified structured field |
| `guide_url` | Verified structured field |

## Citation (CC BY 4.0)
```bibtex
@dataset{quedejapon_eu_japan_import_customs_2026,
  author = {QUEDEJAPON Technical Team},
  title = {Japan to EU Import Customs, TARIC & VAT Dataset (27 Countries)},
  year = {2026},
  publisher = {QuedeJapon},
  url = {https://quedejapon.com/blogs/japanese-retro-gaming/cost-importing-outside-europe},
  license = {CC-BY-4.0}
}
```
