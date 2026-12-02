---
title: "Yearly Overview Template"
description: "The HTML template the yearly overview is filled into."
trigger_phrases:
  - "yearly overview template"
---

# Yearly Overview (jaaroverzicht)

> The HTML template behind the yearly overview of a tax year.

---

## 1. OVERVIEW

`yearly-overview-template.html` lays out the yearly overview (jaaroverzicht): the balance sheet, the profit and loss account (winst- en verliesrekening) and the year-end items. Its header declares a closed list of brace tokens, and the template holds those tokens only, never a figure. `../../scripts/yearly-overview-template-fill.py` checks the structure with a synthetic fill in memory and writes nothing.

---

## 2. USAGE

Keep figures out of the template. A filled copy belongs in the git-ignored workspace, never here. Run the suite from the repository root:

```bash
bash sk-moneybird-accountant/scripts/yearly-overview-template-test.sh
```

Expected output: a `Result:` line with `0 failed`.

---

## 3. RELATED RESOURCES

| Resource | What it is |
| --- | --- |
| [`../../references/yearly-overview/README.md`](../../references/yearly-overview/README.md) | How the yearly overview (jaaroverzicht) is prepared |
| [`../README.md`](../README.md) | The skill assets |
