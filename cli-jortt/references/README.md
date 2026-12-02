---
title: "Jortt Skill References"
description: "The references the cli-jortt skill loads: the CLI, the REST API and troubleshooting."
trigger_phrases:
  - "cli-jortt references"
---

# References

> How the `cli-jortt` skill works with Jortt, one topic per file.

---

## 1. OVERVIEW

`../ROUTER.md` loads the file a request needs.

| File | What it covers |
| --- | --- |
| [`cli.md`](./cli.md) | Every command, setting and safety rule of the OpenAPI-driven Jortt CLI |
| [`rest-api.md`](./rest-api.md) | Authentication, scopes, the endpoint catalogue and extraction patterns from the local OpenAPI snapshot |
| [`exports-and-limits.md`](./exports-and-limits.md) | The confirmed export routes and limits for migration source records |
| [`troubleshooting.md`](./troubleshooting.md) | Ordered checks for authentication, scopes, output paths and API limits |

---

## 2. USAGE

Keep each file to one topic. Add a new file to `../ROUTER.md`, or the router never loads it.

---

## 3. RELATED RESOURCES

| Resource | What it is |
| --- | --- |
| [`../SKILL.md`](../SKILL.md) | The rules these references serve |
| [`../ROUTER.md`](../ROUTER.md) | Which request loads which file |
