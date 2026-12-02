---
title: "Route Replay"
description: "The offline runner that scores the router against a gold corpus and replays the guard's refusals."
trigger_phrases:
  - "route replay"
  - "routing gold corpus"
---

# Route Replay

> Scores every corpus prompt's route offline, and replays the guard's refusals against a stub.

---

## 1. OVERVIEW

`route-replay.py` has two modes. `resolve` reads the task-type table in `../../ROUTER.md` and resolves each prompt in `routing-gold.json` with a fixed signal scorer. It scores each row against the gold mode, task type, paths, facts and token ceiling. `replay` runs the guard in test mode against the stub CLI and checks the command line and exit code of every refusal row and hostile invoice case. No model answers a question.

---

## 2. FILES

| File | What it is |
| --- | --- |
| `route-replay.py` | The runner: resolve mode scores routes, replay mode replays refusals |
| `routing-gold.json` | The gold corpus of prompts and expected routes |
| `route-replay-test.sh` | The suite that checks the runner |

---

## 3. USAGE

Run both modes from the repository root. `resolve` needs the pinned `o200k_base` cache in `TIKTOKEN_CACHE_DIR`:

```bash
TIKTOKEN_CACHE_DIR=<cache> python3 -I sk-moneybird-accountant/scripts/route-replay/route-replay.py --mode resolve
python3 -I sk-moneybird-accountant/scripts/route-replay/route-replay.py --mode replay
```

Each run writes `results.csv` and `report.md` into a fresh temp folder, so the tree stays clean.

---

## 4. RELATED RESOURCES

| Resource | What it is |
| --- | --- |
| [`../README.md`](../README.md) | The other skill scripts |
| [`../../ROUTER.md`](../../ROUTER.md) | The task-type table it scores |
