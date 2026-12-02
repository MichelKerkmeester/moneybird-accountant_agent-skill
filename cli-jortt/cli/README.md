---
title: "Jortt CLI Folder"
description: "The folder that holds jortt-cli, the read-only command-line client for the Jortt REST API."
trigger_phrases:
  - "jortt cli folder"
---

# CLI

> The command-line client the `cli-jortt` skill drives.

---

## 1. OVERVIEW

`jortt-cli/` is a local client built from the Jortt OpenAPI document, because Jortt has no official CLI. It only reads. Every call that is not a GET exits 3, and no flag lifts that lock.

---

## 2. STRUCTURE

```text
cli/
└── jortt-cli/
    ├── jortt-cli   the command
    ├── lib/        the code behind it
    ├── setup.sh    the install step
    └── tests/      the offline test suite and its fixture
```

---

## 3. RELATED RESOURCES

| Resource | What it is |
| --- | --- |
| [`jortt-cli/README.md`](./jortt-cli/README.md) | How to install, configure and run the CLI |
| [`../references/README.md`](../references/README.md) | The references the skill loads |
