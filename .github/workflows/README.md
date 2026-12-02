---
title: "Moneybird Accountant CI Workflows"
description: "The three GitHub Actions workflows: the privacy gate, the skill health suites and the migration plan kit check."
trigger_phrases:
  - "moneybird workflows"
  - "moneybird skill health"
---

# Workflows

> The three checks GitHub runs on every push and pull request.

---

## 1. OVERVIEW

Each workflow runs on every push and pull request. `skill-health.yml` also runs on the first of each month and on demand.

| Workflow | What it checks |
| --- | --- |
| `privacy-gate.yml` | The privacy gate's own pattern test, the whole tree, every past commit and the gate's test suite |
| `skill-health.yml` | The CLI suites, the route table, the generated references, the token baseline and every registered test suite. A monthly run also checks the source links |
| `plan-kit.yml` | That the generated migration plan kit matches its phase contracts |

`skill-health.yml` names every suite on its own line. `check-regression-trailer.py` reads that file to learn which tests are registered, so add a new suite there as a new line.

---

## 2. USAGE

Run the same checks locally from the repository root before a push, for example:

```bash
python3 -I scripts/privacy-gate.py --tree
python3 -I sk-moneybird-accountant/scripts/generate-plan-kit.py --check
```

Expected output: `privacy-gate: clean` and then `generated files match`, each with its file count.

---

## 3. RELATED RESOURCES

| Resource | What it is |
| --- | --- |
| [`../README.md`](../README.md) | The GitHub configuration folder |
| [`../../sk-moneybird-accountant/scripts/README.md`](../../sk-moneybird-accountant/scripts/README.md) | The scripts the suites run |
