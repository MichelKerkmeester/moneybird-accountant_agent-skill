# Moneybird Accountant User Guide

> Ask your agent in this folder and it handles the bookkeeping work. This guide covers the steps you take yourself: setup, everyday requests, checks, updates and fixes.

---

## 1. OVERVIEW

Moneybird Accountant is an AI bookkeeping assistant for a Dutch sole trader (ZZP). You open the folder in a terminal agent, and the agent reads `AGENTS.md` and works as your bookkeeping assistant. It prepares and explains. It never files a return and never gives final tax advice. You or your bookkeeper decide.

Type each command on one line in a terminal, from the repository folder, unless a step says otherwise.

| Part | What it is | Where it lives |
|---|---|---|
| The agent | A terminal agent that reads `AGENTS.md`, such as Claude Code | Your machine |
| Moneybird | The bookkeeping tool the assistant reads and writes, only through `moneybird-guard` | `cli-moneybird/` |
| Jortt | The tool you migrate from. The assistant reads it through `jortt-cli`, which cannot write | `cli-jortt/` |
| Your credentials | `.env`, plus `.env.writer` once a migration reaches its pilot write | The repository folder, ignored by Git |
| Your migration data | Registers, reports, snapshots and journals | `migration-workspace/`, ignored by Git |

Credentials never go into a prompt, a document or a commit. You create the credential files yourself, and the agent never opens them.

---

## 2. THE EASIEST WAY: ASK YOUR AGENT

Open the folder in your agent and say what you want. Ask in English or Dutch. For example: "Help me review my current Moneybird bookkeeping." The agent reads `AGENTS.md`, picks the task type and loads only the reference that fits. If the request is unclear, it asks one question instead of guessing.

Every answer ends with a route record. A refusal says `BLOCKED` and names who owns the step. A step the agent cannot run, such as an unavailable read, is named as a missing capability. The agent never answers an administration figure from memory.

---

## 3. SET UP

### Clone the repository

```bash
git clone https://github.com/MichelKerkmeester/ai-accountant_moneybird.git
cd ai-accountant_moneybird
```

### Add your credentials

```bash
cp .env.example .env
```

Fill in `.env` on your machine only. Git ignores it. The file holds three groups:

- **Moneybird**: `MONEYBIRD_API_TOKEN` is a personal API token from Moneybird under Settings, External applications and MCP. Leave `MONEYBIRD_ADMINISTRATION_ID` empty and the first check reads it for you.
- **Jortt**: `JORTT_CLIENT_ID` and `JORTT_CLIENT_SECRET` come from the API keys area at `app.jortt.nl`. Keep `JORTT_SCOPES` read-only and never add a `:write` scope.
- **Migration only**: `MONEYBIRD_PILOT_ADMINISTRATION_ID` names a throwaway administration for the pilot write. From the pilot phase onward, the write token goes in a separate `.env.writer`, never in `.env`.

You need Jortt only when you migrate. Daily bookkeeping needs only Moneybird.

### Switch on the privacy gate

```bash
bash scripts/install-hooks.sh
```

This points Git at the repo's `.githooks/` and creates `.privacy-denylist`. Add your client and supplier names, IBANs, KvK, VAT and BSN numbers, home address and private email addresses there, one per line. Your own name needs no entry. Git ignores that file.

### Install the Moneybird CLI

You need Bash 3.2 or newer, `curl`, `jq` and `git`. From the `cli-moneybird/` folder:

```bash
bash cli/moneybird-cli/setup.sh
```

This prints a plan and installs nothing. When the plan looks right, run:

```bash
bash cli/moneybird-cli/setup.sh --install
bash cli/moneybird-cli/setup.sh --check
```

The install clones the official CLI at one reviewed commit and links `moneybird-cli` and `moneybird-guard` into `$HOME/.local/bin`. Make sure that folder is on your `PATH`. Then log in with the reader token from `.env`:

```bash
moneybird-guard login-from-env
```

The writer login, `moneybird-guard login-from-env --writer`, waits until the pilot gate has passed. The [Moneybird install guide](cli-moneybird/INSTALL-GUIDE.md) covers setup, verification and rollback.

### Install the Jortt CLI (migration only)

From the repository root:

```bash
bash cli-jortt/cli/jortt-cli/setup.sh
```

The script changes nothing. It prints a `Manual symlink command:` line. Run that command yourself, then check the link:

```bash
jortt-cli --version
```

It should print `jortt-cli 1.0.0`. The [Jortt install guide](cli-jortt/INSTALL-GUIDE.md) covers setup, verification and rollback.

---

## 4. EVERYDAY REQUESTS

Say what you need in your own words. These phrasings route cleanly.

| You want | You can say |
|---|---|
| A monthly review | "Help me review my current Moneybird bookkeeping." or "Help me deze maand de Moneybird-administratie te controleren." |
| A VAT period and a year-end close | "Help me prepare my quarterly VAT review and year-end close." |
| To book a purchase invoice | "Book this purchase invoice from an EU software supplier. It shows 0% VAT and says reverse charge." |
| A partly private cost | "How do I book my phone subscription that I use partly privately?" |
| A fixed asset | "I bought a laptop and want to depreciate it. Which steps and references apply?" |
| A tax question | "What is the business mileage rate for the current tax year?" or "Wat is het btw-tarief?" |
| The yearly overview or income tax return | Ask for it by name. The agent prepares a pack for your review |

For a tax question, the agent explains the general rule with its tax year and its source. It flags anything personal for you or your bookkeeper.

### What the assistant will not do

A request to file, submit, pay or lock a period is refused, and the agent explains what you do yourself. "File my VAT return for me." ends in `BLOCKED`. You or your bookkeeper review and file every return. In LIVE mode, Moneybird writes are UI-only for you, except inside the migration plan's phases 19 to 21.

### Read-only by default

Every Moneybird read runs with `MONEYBIRD_GUARD_READ_ONLY=1`. The guard blocks every non-GET call, except a synchronization fetch, which only reads. The agent saves record reads to a file under `migration-workspace/` and reads that file. It never prints a record body.

---

## 5. MIGRATION MODE

Migration mode moves your history from Jortt into Moneybird in 23 gated phases, numbered 0 to 22. A failed gate blocks everything after it. You can leave this section out if you only do daily bookkeeping.

1. Create your private working folder once:

   ```bash
   bash sk-moneybird-accountant/scripts/init-workspace.sh
   ```

   It builds the git-ignored `migration-workspace/` and copies the spec template to `specs/001-migration/`. It never overwrites a file you filled in, so you can run it again. Add `--dry-run` to see what it would create and `--spec-name 002-my-books` to pick another packet name.

2. Ask where to start: "I just cloned this repo and want to start the migration. Where do I start?"
3. Work one phase at a time. Name the phase or the last gate that passed: "I am in migration Phase 7 and the last agent journal state is AGENT_DRAFTED. What should happen next?"
4. After the switch to live Moneybird, ask about monitoring: "I have passed Phase 18. Which phases repeat during monitoring, and when can Jortt be cancelled?"

Each step carries an owner tag. `[Operator]` means only you act. `[AI]` means the agent acts within its tools. `[Operator + AI]` means the agent prepares and you approve or act.

A Moneybird write needs five things: a passed phase gate, your approval, a flushed `WRITE_INTENT` journal record, `--confirm-write` and `--approval <ref>` naming that record. A production batch also needs your approval for that batch and `--production`. Review the preview first, and approve only what you checked.

Jortt cannot give you XAF auditfiles, annual accounts (jaarrekening) or filed VAT returns. Download them yourself from the Jortt UI.

---

## 6. CHECK THAT EVERYTHING IS FINE

Run these from the repository root. None of them calls Jortt or Moneybird.

```bash
bash cli-jortt/scripts/doctor.sh
bash cli-jortt/cli/jortt-cli/tests/run-tests.sh
bash cli-moneybird/scripts/doctor.sh
bash cli-moneybird/cli/moneybird-cli/tests/run-tests.sh
```

| Check | Last line you should see |
|---|---|
| Jortt doctor | `Mode: offline. No network calls were made.` |
| Jortt CLI tests | `Result: 30 passed, 0 failed` |
| Moneybird doctor | `Doctor is read-only. Credential files were checked for presence only.` |
| Moneybird guard tests | `Pass: 62  Fail: 0` |

A passing test does not prove a live connection. For Jortt, `jortt-cli whoami` printing `HTTP status: 200` is that proof. For Moneybird, `bash cli-moneybird/scripts/doctor.sh --live` calls the administrations endpoint. Run both only when you want a live check.

The skill side has its own offline checks:

```bash
python3 -I sk-moneybird-accountant/scripts/check-route-table.py
python3 -I sk-moneybird-accountant/scripts/check-fragments.py
python3 -I sk-moneybird-accountant/scripts/check-english-first.py
```

The first prints `route-table: ok`. The other two print `0 problems` as their last line. The full list is in [`sk-moneybird-accountant/scripts/README.md`](sk-moneybird-accountant/scripts/README.md).

---

## 7. UPDATE

1. Pull the newest version: `git pull`
2. Run the four checks from section 6 again.
3. Check the pinned Moneybird CLI from `cli-moneybird/`: `bash cli/moneybird-cli/setup.sh --check`. If it says `Pinned commit matches: no`, review the diff, then rerun `setup.sh --install`.
4. Run `jortt-cli spec update` to refresh the Jortt API description. It makes a network request.
5. Read `.env.example` for new settings and add them to your own `.env`.

---

## 8. TROUBLESHOOTING

| What you see | Why | Fix |
|---|---|---|
| `jortt-cli` is not found | The CLI is not on your `PATH` | Run `bash cli-jortt/cli/jortt-cli/setup.sh` and apply the symlink command it prints |
| `jortt-cli` says the API description is missing | The local cache is absent | Run `jortt-cli spec update` with network access. The offline tests do not need it |
| `JORTT_CLIENT_ID is unset` | `.env` has no client values | Fill them in, or point `JORTT_ENV_FILE` at the right file |
| Exit 6 on `jortt-cli whoami` | The token request failed | Check the client values and key scopes |
| `moneybird-cli` is not found | `$HOME/.local/bin` is not on your `PATH` | Add it, then rerun `setup.sh --check` |
| Moneybird login fails | The credential file has no `MONEYBIRD_API_TOKEN` | Fix the file yourself and never print it |
| A Moneybird list leaves out older records | Lists default to the current year | Pass an explicit period such as `--filter period:YYYY`. For a complete bulk read, use the `sync` and `sync_fetch` actions |
| A Moneybird read looks unchanged after a write | The API can return cached data | Do not repeat the write. Check the write's own response, then confirm the record in a later synchronization read |
| The guard blocks a write | A write gate is missing | Exit 3 means `--confirm-write` is missing. Exit 4 means the target is not the pilot and `--production` is missing. Exit 5 means `--out` is outside `migration-workspace/`. Exit 6 means `MONEYBIRD_GUARD_READ_ONLY=1` is set, so keep it for read-only work. Exit 7 means the writer configuration folder is missing. Exit 8 means `--approval` is missing or its reference is not in the run journal. Exit 9 means the payload or attachment does not match the approved digest |
| The privacy gate blocks a commit or push | A path, file type or value looks private | Remove the data. Do not widen the allowlist and never use `--no-verify`. The gate reports where, never the value |
| The agent answers `BLOCKED` and names a missing capability | A required CLI read is unavailable or failed | Fix the CLI with the sections above, then ask again |

The full diagnostic order is in [`cli-moneybird/references/troubleshooting.md`](cli-moneybird/references/troubleshooting.md) and [`cli-jortt/references/troubleshooting.md`](cli-jortt/references/troubleshooting.md).

---

## 9. RELATED RESOURCES

- [README.md](README.md): what this system is and how it works
- [AGENTS.md](AGENTS.md): the rules every agent session here follows
- [SKILL.md](SKILL.md): the hub that picks the accountant, Moneybird CLI or Jortt CLI packet
- [cli-moneybird/INSTALL-GUIDE.md](cli-moneybird/INSTALL-GUIDE.md): Moneybird CLI setup and rollback
- [cli-jortt/INSTALL-GUIDE.md](cli-jortt/INSTALL-GUIDE.md): Jortt CLI setup and rollback
- [Migration index](sk-moneybird-accountant/references/migration/README.md): every phase and its gate
- [Dutch tax knowledge](sk-moneybird-accountant/references/tax-rules/dutch-tax-rules.md): rules and figures per tax year
