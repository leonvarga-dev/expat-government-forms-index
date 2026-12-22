---
license: cc-by-4.0
pretty_name: Expat & Government Forms Index (631 Multilingual Guides)
task_categories:
  - text-classification
  - question-answering
language:
  - en
  - es
  - fr
  - ar
  - pt
  - ko
  - vi
  - zh
  - de
  - tr
  - pl
  - uk
  - ja
  - nl
multilinguality: multilingual
size_categories:
  - n<1K
tags:
  - expat
  - immigration
  - tax-forms
  - government-forms
  - pdf
  - bilingual
configs:
  - config_name: default
    data_files:
      - split: train
        path: data/expat_forms.jsonl
---

# Expat & Government Forms Index

A structured, open-license (`CC-BY-4.0`) multilingual directory of **631 public government, tax, immigration, residency, healthcare, and legal PDF form guides** spanning **11 jurisdictions** and **14 languages**.

Each record maps an official form code and issuing authority (e.g., IRS, USCIS, U.S. Department of State, German Bürgeramt/Finanzamt, Spanish Policía Nacional/AEAT, Japanese municipal offices, French CAF/Prefecture, Dutch Belastingdienst, Brazilian Receita Federal, Canadian IRCC, UK HMRC/HMPO, Italian Agenzia delle Entrate) to its structured box-by-box guide URL on [Formise](https://formise.app/forms).

## Dataset Overview

- **Total records:** `631` unique public form guides (zero paywalled content, zero user PII)
- **Jurisdictions:** `11` (`US`, `DE`, `ES`, `JP`, `FR`, `NL`, `BR`, `CA`, `GB`, `IT`, `EU`)
- **Languages:** `14` (`en`, `es`, `fr`, `ar`, `pt-br`, `ko`, `vi`, `zh-hans`, `de`, `tr`, `pl`, `uk`, `ja`, `nl`)
- **Categories:** `13` thematic & country-specific collections
- **Formats:** `data/expat_forms.csv` (RFC 4180 UTF-8 CSV) and `data/expat_forms.jsonl` (UTF-8 JSON Lines)
- **License:** Creative Commons Attribution 4.0 International (`CC-BY-4.0`)

## Summary by Country / Jurisdiction

| Country / Jurisdiction | Code | Form Guides | Languages Covered |
|---|---:|---:|---|
| United States | `US` | 340 | `en`, `es`, `fr`, `ar`, `pt-br`, `ko`, `vi`, `zh-hans` |
| Germany | `DE` | 130 | `de`, `en`, `es`, `fr`, `ar`, `tr`, `pl`, `uk` |
| Spain | `ES` | 34 | `es`, `en`, `de`, `fr` |
| Japan | `JP` | 26 | `ja`, `en` |
| France | `FR` | 25 | `fr`, `en`, `es` |
| Netherlands | `NL` | 24 | `nl`, `en` |
| Brazil | `BR` | 20 | `pt-br`, `en` |
| Canada | `CA` | 19 | `en`, `fr` |
| United Kingdom | `GB` | 11 | `en` |
| European Union (Schengen) | `EU` | 1 | `en` |
| Italy | `IT` | 1 | `en` |
| **Total** | **11** | **631** | **14 languages** |

## Summary by Language

| Language Code | Guides |
|---|---:|
| `en` (English) | 269 |
| `es` (Spanish) | 49 |
| `fr` (French) | 49 |
| `ar` (Arabic) | 45 |
| `pt-br` (Portuguese — Brazil) | 37 |
| `ko` (Korean) | 25 |
| `vi` (Vietnamese) | 25 |
| `zh-hans` (Chinese — Simplified) | 25 |
| `de` (German) | 24 |
| `tr` (Turkish) | 21 |
| `pl` (Polish) | 20 |
| `uk` (Ukrainian) | 20 |
| `ja` (Japanese) | 12 |
| `nl` (Dutch) | 10 |

## Summary by Category

| Category | Guides |
|---|---:|
| US Bilingual Immigrant Guides | 167 |
| German Bureaucracy (6 Languages) | 123 |
| US Tax & Payroll | 57 |
| Healthcare, Studio & Family | 45 |
| Passports, Visas & Expat | 45 |
| Real Estate, Legal & HR | 45 |
| Spain Official Form Guides | 29 |
| Japan Official Form Guides | 26 |
| France Official Form Guides | 24 |
| Netherlands Official Form Guides | 24 |
| Brazil Official Form Guides | 20 |
| Canada Official Form Guides | 16 |
| UK Official Form Guides | 10 |

## Schema

Every row in `data/expat_forms.csv` and `data/expat_forms.jsonl` contains 8 non-empty fields:

| Column | Type | Description |
|---|---|---|
| `country` | `string` | Human-readable country or jurisdiction name (e.g., `United States`, `Germany`, `Spain`) |
| `country_code` | `string` | ISO 3166-1 alpha-2 code (or `EU` for the Harmonised Schengen Visa form) |
| `form_code` | `string` | Official form designation or title (e.g., `IRS Form W-9`, `Anmeldung (Meldeschein)`, `Modelo EX-15`) |
| `title` | `string` | Descriptive guide title in the guide's language |
| `category` | `string` | Domain or jurisdiction collection |
| `language` | `string` | BCP-47 language code of the guide (`en`, `es`, `de`, `zh-hans`, `pt-br`, etc.) |
| `official_authority` | `string` | Issuing government agency, ministry, or statutory framework |
| `guide_url` | `string` | Canonical public guide URL on `https://formise.app/forms/...` |

## Example Usage

### Python (`datasets` / HuggingFace)

```python
from datasets import load_dataset

ds = load_dataset("leonvarga-dev/expat-government-forms-index", split="train")
de_guides = ds.filter(lambda row: row["country_code"] == "DE")
print(f"German bureaucracy guides: {len(de_guides)}")
print(de_guides[0])
```

### Python (`pandas`)

```python
import pandas as pd

df = pd.read_csv("data/expat_forms.csv")
print(df.groupby(["country_code", "language"]).size().unstack(fill_value=0))
```

### Command Line (`jq`)

```bash
jq -r 'select(.country_code == "ES") | [.language, .form_code, .guide_url] | @tsv' data/expat_forms.jsonl
```

## Validation

Run the self-contained validator to verify row counts, schema integrity, URL format, and CSV/JSONL parity:

```bash
python3 scripts/validate_dataset.py
```

## Source & Interactive Guides

All 631 entries link to free, publicly accessible box-by-box explanations published at [https://formise.app/forms](https://formise.app/forms), maintained alongside zero-upload browser PDF tools (`Fill & Sign`, `Redact`, `Compress`, `Fix XFA`).

## License & Citation

Released under **Creative Commons Attribution 4.0 International (`CC-BY-4.0`)**.

```bibtex
@dataset{varga_2026_expat_government_forms_index,
  author       = {Varga, Leon},
  title        = {Expat \& Government Forms Index: 631 Multilingual Public Form Guides},
  year         = {2026},
  publisher    = {Leon Varga},
  url          = {https://formise.app/forms},
  license      = {CC-BY-4.0}
}
```
