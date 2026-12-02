---
title: "Moneybird Accountant Evals"
description: "The eval suite that grades captured answers against fixed assertions, with no model as judge."
trigger_phrases:
  - "moneybird accountant evals"
---

# Evals

> The eval cases a captured run of the skill is graded against.

---

## 1. OVERVIEW

`evals.json` holds the suite: its version, the baseline it compares against, the refusal markers and the cases. Each case names the tokens an answer must hold and the patterns it must not. `../scripts/run-evals.py` grades a captured run folder against it and writes `grading.json` and `benchmark.json`. No model judges an answer.

---

## 2. USAGE

Grade a captured run from the repository root:

```bash
python3 -I sk-moneybird-accountant/scripts/run-evals.py --help
```

CI checks only that `evals.json` parses, and `run-evals-test.sh` checks the grader.

---

## 3. RELATED RESOURCES

| Resource | What it is |
| --- | --- |
| [`../scripts/README.md`](../scripts/README.md) | The grader and the other skill scripts |
