---
title: "Moneybird Accountant GitHub Configuration"
description: "The GitHub Actions workflows that check every push, and the Dependabot settings for them."
trigger_phrases:
  - "moneybird github configuration"
  - "moneybird ci"
---

# GitHub

> The checks GitHub runs on every push, and how their actions stay current.

---

## 1. OVERVIEW

GitHub reads this folder. `workflows/` holds the three CI workflows. `dependabot.yml` asks Dependabot to check the GitHub Actions those workflows use once a week.

Dependabot pull requests fail the privacy gate, because they carry no approval line. Apply an action bump by hand instead and close the pull request.

---

## 2. STRUCTURE

```text
.github/
├── dependabot.yml   weekly update checks for the GitHub Actions in use
└── workflows/       the three CI workflows
```

---

## 3. RELATED RESOURCES

| Resource | What it is |
| --- | --- |
| [`workflows/README.md`](./workflows/README.md) | What each workflow checks |
| [`../scripts/README.md`](../scripts/README.md) | The privacy gate the workflows run |
