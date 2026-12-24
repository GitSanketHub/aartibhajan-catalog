---
license: cc-by-4.0
task_categories:
  - text-retrieval
  - question-answering
language:
  - mr
  - hi
  - sa
  - te
  - kn
  - en
pretty_name: AartiBhajan Open Catalog of Hindu Devotional Texts & 2027 Vrat Calendar
tags:
  - hinduism
  - aarti
  - stotra
  - chalisa
  - mantra
  - wikidata
  - panchang
  - metadata
size_categories:
  - n<1K
---

# AartiBhajan — Open Catalog of Hindu Devotional Texts (CC-BY 4.0)

An open, structured metadata index of **307 complete Hindu devotional texts** (aartis, bhajans, mantras, chalisas, stotras, shlokas and vrat kathas) in Marathi, Hindi and Sanskrit — plus Telugu and Kannada script editions, **14 printable festival pothis**, and a **2027 Hindu Festival & Vrat Calendar (95 events, Drik Panchang Pune)** — maintained by [AartiBhajan.com](https://aartibhajan.com/).

- **Live canonical catalog:** https://aartibhajan.com/catalog.json
- **Live 2027 festival calendar (.ics):** https://aartibhajan.com/calendar/aartibhajan-2027.ics
- **Editorial verification standard:** https://aartibhajan.com/about/#editorial
- **Release:** v6.2.8 (generated 2026-12-24)
- **License:** [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/) (attribution to AartiBhajan.com)

> **Metadata only:** This repository contains structured catalog metadata, verse counts, scriptural provenance, verified Wikidata links, and canonical/PDF URLs. Complete distraction-free texts, Roman transliterations, meanings, and printable A4 PDFs are served live at [aartibhajan.com](https://aartibhajan.com/).

## Coverage

| Type | Count | Canonical Hub |
|---|---:|---|
| Aartis (आरती) | 106 | https://aartibhajan.com/aarti/ |
| Stotras (स्तोत्र) | 97 | https://aartibhajan.com/stotra/ |
| Bhajans (भजन) | 28 | https://aartibhajan.com/bhajan/ |
| Mantras (मंत्र) | 25 | https://aartibhajan.com/mantra/ |
| Kathas (कथा) | 23 | https://aartibhajan.com/katha/ |
| Chalisas (चालीसा) | 21 | https://aartibhajan.com/chalisa/ |
| Shlokas (श्लोक) | 7 | https://aartibhajan.com/shloka/ |

- **Wikidata entity links (API-verified):** 18 deities, 10 classical composers, 33 canonical works
- **Documented scriptural/traditional provenance (`source`):** 307 texts
- **Regional script editions:** [Telugu (/te/)](https://aartibhajan.com/te/) and [Kannada (/kn/)](https://aartibhajan.com/kn/)
- **Printable PDFs indexed:** 307 text PDFs + 14 pothi booklets

## Files in this repository

| File | Description |
|---|---|
| `catalog.json` | Full structured catalog (307 texts, 14 pothis, 22 festivals) |
| `catalog.csv` | Flat UTF-8 CSV table for pandas, R, DuckDB, Excel, and Kaggle |
| `deities.json` | All 18 deities with Devanagari names, Wikidata Q-IDs, and text counts |
| `calendar-2027.ics` | RFC 5545 iCalendar of 95 Hindu festivals, Ekadashis, Sankashtis (Pune moonrise) and Pradosh dates |
| `datapackage.json` | Frictionless Data Package descriptor |
| `CITATION.cff` | Citation metadata |
| `.zenodo.json` | Zenodo DOI metadata descriptor |

## Quick usage

```python
import json, urllib.request

data = json.loads(urllib.request.urlopen("https://aartibhajan.com/catalog.json").read())
print(f"{data['count']} texts · license: {data['license']}")
for t in data["texts"][:5]:
    print(t["title"]["latn"], "—", t["verseCount"], "verses —", t["url"])
```

## Attribution

If you build on this dataset or calendar, please credit **AartiBhajan.com** with a link to https://aartibhajan.com/ (or the individual text URLs in `url`).
