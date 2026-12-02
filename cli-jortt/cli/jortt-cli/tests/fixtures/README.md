---
title: "Jortt CLI Test Fixtures"
description: "The trimmed OpenAPI document the offline Jortt CLI tests read."
trigger_phrases:
  - "jortt cli fixtures"
---

# Fixtures

> The trimmed Jortt OpenAPI document the offline tests run against.

---

## 1. OVERVIEW

`openapi-trimmed.json` is a cut-down copy of the Jortt OpenAPI document. `../run-tests.sh` reads it, so the suite needs no network and no Jortt account. Set `JORTT_OPENAPI_FILE` to run the suite against another copy.

---

## 2. USAGE

Run the suite from the repository root:

```bash
bash cli-jortt/cli/jortt-cli/tests/run-tests.sh
```

Expected output: a `Result:` line with `0 failed`.

---

## 3. RELATED RESOURCES

| Resource | What it is |
| --- | --- |
| [`../../README.md`](../../README.md) | The Jortt CLI |
