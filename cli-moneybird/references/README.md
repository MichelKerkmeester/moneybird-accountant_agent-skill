---
title: "Moneybird Skill References"
description: "The references the cli-moneybird skill loads: the CLI, the REST API and troubleshooting."
trigger_phrases:
  - "cli-moneybird references"
---

# References

> How the `cli-moneybird` skill works with Moneybird, one topic per file.

---

## 1. OVERVIEW

`../ROUTER.md` loads the file a request needs.

| File | What it covers |
| --- | --- |
| [`cli.md`](./cli.md) | Adoption notes, command flags, guard behavior, exit codes and the Moneybird CLI survey |
| [`rest-api.md`](./rest-api.md) | Authentication, scopes, periods, paging, caching, synchronization, request limits and deletion for REST API v2 |
| [`migration-recipes.md`](./migration-recipes.md) | Guarded command sequences for pilot writes, documents, payments, reports, auditfiles and corrections |
| [`troubleshooting.md`](./troubleshooting.md) | Quick diagnosis and recovery for CLI, REST API and guard failures |

---

## 2. USAGE

Keep each file to one topic. Add a new file to `../ROUTER.md`, or the router never loads it.

---

## 3. RELATED RESOURCES

| Resource | What it is |
| --- | --- |
| [`../SKILL.md`](../SKILL.md) | The rules these references serve |
| [`../ROUTER.md`](../ROUTER.md) | Which request loads which file |
