---
title: "Migration Spec Templates"
description: "The nine packet doc templates the plan kit generator renders into the migration template packet."
trigger_phrases:
  - "migration spec templates"
---

# Spec Templates

> The nine templates the plan kit generator fills for each migration phase.

---

## 1. OVERVIEW

`generate-plan-kit.py` writes these files and renders them into `specs/000-migration-template/` at the repository root. Two are for the parent packet and seven for each phase packet.

| Template | Used for |
| --- | --- |
| `parent-spec.md.tmpl`, `parent-goal.md.tmpl` | The phase parent |
| `spec.md.tmpl`, `plan.md.tmpl`, `tasks.md.tmpl` | Each phase packet's spec, plan and tasks |
| `acceptance-criteria.md.tmpl`, `decision-record.md.tmpl` | Each phase packet's closure and decisions |
| `implementation-summary.md.tmpl`, `goal.md.tmpl` | Each phase packet's summary and goal |

---

## 2. USAGE

Never edit a template by hand. Change the phase contracts in `references/migration/`, then regenerate from the repository root:

```bash
python3 -I sk-moneybird-accountant/scripts/generate-plan-kit.py
python3 -I sk-moneybird-accountant/scripts/generate-plan-kit.py --check
```

Expected output: the `--check` run prints the file count and `generated files match`.

---

## 3. RELATED RESOURCES

| Resource | What it is |
| --- | --- |
| [`../README.md`](../README.md) | The migration plan kit |
