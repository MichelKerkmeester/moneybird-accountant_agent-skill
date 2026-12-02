---
title: "Moneybird CLI Folder"
description: "The folder that holds moneybird-guard, the write guard in front of the official Moneybird CLI."
trigger_phrases:
  - "moneybird cli folder"
---

# CLI

> The guard the `cli-moneybird` skill runs every Moneybird command through.

---

## 1. OVERVIEW

`moneybird-cli/` holds `moneybird-guard`. It wraps the official Moneybird CLI, pinned at a reviewed commit. The guard adds dry-run inspection, a read-only lock, explicit write confirmation, a pilot gate and safe output paths.

---

## 2. STRUCTURE

```text
cli/
└── moneybird-cli/
    ├── moneybird-guard   the guard command
    ├── setup.sh          installs only when passed --install
    └── tests/            the offline stub suite
```

---

## 3. RELATED RESOURCES

| Resource | What it is |
| --- | --- |
| [`moneybird-cli/README.md`](./moneybird-cli/README.md) | How to install and run the guard |
| [`../references/README.md`](../references/README.md) | The references the skill loads |
