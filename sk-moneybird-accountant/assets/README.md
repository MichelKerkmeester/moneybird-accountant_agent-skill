---
title: "Moneybird Accountant Assets"
description: "The data files the skill's checks and builders read, the migration plan kit and the yearly overview template."
trigger_phrases:
  - "moneybird accountant assets"
---

# Assets

> The data the skill's scripts read, and the templates they fill.

---

## 1. OVERVIEW

An asset holds data or a template, where a reference explains how the skill works. Each JSON file belongs to the scripts that read it.

| File | What reads it |
| --- | --- |
| `english-first-exceptions.json` | `check-english-first.py`, the Dutch words allowed where English comes first |
| `hostile-invoice-cases.json` | `check-hostile-invoice-set.py` and `route-replay.py`, synthetic invoices for the untrusted-content rule |
| `source-library.json` | `build-source-library.py` and `read-pdf-source.py`, the official tax sources |
| `source-watchlist.json` | `build-source-library.py`, the sources the monthly check watches |
| `source-watch-state.json` | `build-source-library.py`, the last state of each watched source |
| `term-map.json` | `build-reference-index.py` and `build-source-library.py`, the Dutch term map |

Every value in `hostile-invoice-cases.json` is a braced placeholder, so no real invoice data sits here.

---

## 2. STRUCTURE

```text
assets/
├── migration/         the migration plan kit and its templates
├── yearly-overview/   the HTML template of the yearly overview
└── *.json             the data files above
```

---

## 3. RELATED RESOURCES

| Resource | What it is |
| --- | --- |
| [`migration/README.md`](./migration/README.md) | The migration plan kit |
| [`yearly-overview/README.md`](./yearly-overview/README.md) | The yearly overview (jaaroverzicht) template |
| [`../scripts/README.md`](../scripts/README.md) | The scripts that read these files |
