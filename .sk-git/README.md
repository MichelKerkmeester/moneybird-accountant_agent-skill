---
title: "Moneybird Accountant Commit Rules"
description: "The commit message rules sk-git applies in this repository."
trigger_phrases:
  - "moneybird commit rules"
  - "sk-git rulebook"
---

# sk-git Rules

> The commit message rules for this repository.

---

## 1. OVERVIEW

`commit-message-template.md` is the rulebook the sk-git hooks read when a commit is made here. Without this folder the repository has no sk-git rules. The template declares `Privacy-Gate-Change` as a trailer key, so it may sit beside `Spec:` in a commit's last paragraph. It asks for no `Commit-Id`, because this repository ships no allocator.

---

## 2. USAGE

Edit the template to change the rules. sk-git reads the file by name, so this README is never read as a rule.

---

## 3. RELATED RESOURCES

| Resource | What it is |
| --- | --- |
| [`commit-message-template.md`](./commit-message-template.md) | The rulebook |
| [`../scripts/README.md`](../scripts/README.md) | The privacy gate that runs beside these rules |
