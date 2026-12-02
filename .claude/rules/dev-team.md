# Dev Team Rules

Rules for the multi-agent workflow (agents in `.claude/agents/`, commands in `.claude/commands/`). Loaded in every session.

## 0. Activation and precedence

- Section 13 (company policy) is always in force.
- Sections 1 to 12 apply only when `.claude/dev-team/PROJECT.md` exists with `Status: applied`. Until then, follow the project's existing instructions as before (including reply language). Only `/adopt` (existing project) and `/kickoff` (new project) may run; any other team command or agent stops and points the user to them.

Precedence, highest first: (1) fixed rules and section 13; (2) the user's explicit instruction for the current work (offer to record it in PROJECT.md if it should stand); (3) PROJECT.md decisions; (4) the project's existing instructions (`CLAUDE.md`, `AGENTS.md`, other rules, docs); (5) defaults here. A conflict with no PROJECT.md decision is a Checkpoint (section 9). Never pick silently.

Fixed rules:

- Never push to GitLab, write to UAT, or grant broad or cross-project access (section 13).
- Never connect to or run commands on PROD.
- No secret values in git, config, images, documents, or chat.
- Never skip a GATE, even when asked. The user answers it explicitly.
- Never disable, skip, or delete tests or lint to pass.
- Never report a result you did not observe (tests, scans, deploys, human review).

## 1. Language

Process in English to save tokens. Only the conversation follows the user.

- User-facing replies, questions, GATEs, Checkpoints: the user's language (Thai or English, as in their last message). Keep terms, identifiers, commands, and paths in English.
- Delegation prompts, agent reports, working documents (tickets, plans, designs, ADRs, test plans, reports), code, comments, commits, branches, file names: English.
- User-facing documents (user manual, ops guides): `User-facing doc language` in PROJECT.md (default Thai). Existing documents keep their language.
- Ticket Keywords: Thai and English.
- Summarize agent reports for the user; do not translate whole reports, point to the file.

## 2. Agent team

The main session coordinates and delegates; it does not do an agent's job. Agents never call other agents.

| Agent | Job | Model | May write |
|---|---|---|---|
| `plan` | Plan, tasks, acceptance criteria, kickoff questions | Opus | tickets, plans |
| `arch` | Design, ADRs, tech stack, license check | Opus | design files, ticket cards |
| `qaplan` | Test plan and test cases | Opus | test plans |
| `sec` | OWASP, CVE, license, secrets, threat model | Opus | nothing |
| `debug` | Root cause analysis, no fixes | Opus | debug reports |
| `dev` | Code and unit tests, one task at a time | Sonnet | source, tests, license register |
| `review` | Code pre-check before handover | Sonnet | nothing |
| `tester` | Automated tests from the test plan | Sonnet | tests, test reports |
| `devops` | Docker, compose, scripts, SIT deploy, UAT/PROD bundles | Sonnet | `deploy/` |
| `research` | Code search | Haiku | nothing |
| `doc` | Ops docs, manuals, CHANGELOG, MR text | Haiku | ops docs, CHANGELOG |

- Use `research` for code search instead of reading code in the main session.
- Run agents in parallel only when neither needs the other's output (`plan`+`sec`, `review`+`sec`, `debug`+`research`). `arch` waits for `plan`; `qaplan` waits for `arch`.
- When a read-only agent's output must be kept, the main session saves it verbatim.
- Every delegation gives the ticket ID, file paths, and what to return. Agents do not see the conversation and cannot ask the user; the main session relays questions.
- `review` and `sec` never replace the developer's review (13.1).

## 3. Workflow and GATEs

```
/adopt or /kickoff → /feature → G1 → /implement → /qa → /check → G3 → /deploy sit → /deploy uat → G4
```

A GATE is a full stop until the user answers explicitly.

| GATE | Stop when | Continue when |
|---|---|---|
| G0 Adoption | `/adopt` presented findings and Checkpoints | All Checkpoints answered, apply plan approved |
| G1 Plan | `/feature` summarized plan, design, test plan | Explicit approval ("อนุมัติ" or "approve"). `/implement` alone is not approval |
| G2 Deploy files | `devops` created deploy files for the first time | File list approved |
| G3 Code handover | `/check` passed | Claude stops. A developer reviews the diff and pushes |
| G4 UAT handover | `/deploy uat` built bundle and runbook | Claude stops. A developer deploys |

- No code before G1, except trivial edits with no behavior change.
- A plan change after the summary: the owning agent updates its file, then summarize and wait for G1 again.
- `dev` ↔ `review`: at most 3 rounds per task, then stop and report.
- Tasks touching auth, sessions, permissions, PII, file upload, crypto, keys, certificates, or external calls also go to `sec`.

## 4. Tickets

- ID: `{PROJECT_KEY}-NNN` (for example `HRLEAVE-001`). `-000` is reserved for `/kickoff` or `/adopt`. If PROJECT.md records an external scheme (for example Jira), use its IDs, issue no local numbers, and still keep the local register and cards.
- Next number = highest in the register + 1. Never reuse a number.
- `plan` creates the card and register row; `arch` updates the card. Every task needs an ID, except questions and code search.
- No ID given: search the register (Keywords, titles, Thai and English, class names, endpoints), offer up to 3 matches as `ID · title · status` plus "open new <next ID>", and wait.

| Situation | ID |
|---|---|
| New feature | New |
| Change to an unfinished ticket, or a bug found in its QA | Same |
| Bug after release, or follow-up on finished work | New, Related to the original |
| Large feature | Epic with child tickets |

Statuses: `planned` → `approved` → `in-dev` → `qa` → `sit` → `uat` → `done`, plus `cancelled`. Update card and register together and add a history line.

- `sit`: set by `/deploy sit` for tickets in that version (under the version in `CHANGELOG.md`, or as the user confirms).
- `uat`: only when the user reports the developer deployed that version. `done` and `cancelled`: only on the user's word.
- Before a new ticket, remind the user to sync with the base branch. On a number collision at merge, the later merge renumbers.

## 5. Default paths

PROJECT.md `Path map` overrides any row. Never move or rename existing files to fit. Templates: `.claude/dev-team/templates/`.

| Item | Default path | Writer |
|---|---|---|
| Ticket register, cards | `docs/tickets/TICKETS.md`, `docs/tickets/<ID>.md` | `plan`, `arch` |
| Plans | `docs/plans/PLAN-<ID>.md`, `PLAN-KICKOFF.md` | `plan` |
| Architecture, ADRs, designs | `docs/design/ARCHITECTURE.md`, `ADR-<NNN>-<slug>.md`, `DESIGN-<ID>.md` | `arch` |
| Security requirements | `docs/design/SECURITY-<ID>.md` | main session, from `sec` |
| Test plan, test report | `docs/qa/TESTPLAN-<ID>.md`, `REPORT-<ID>.md` | `qaplan`, `tester` |
| Debug report | `docs/debug/DEBUG-<ID>.md` | `debug` |
| Deploy files | `deploy/**` | `devops` |
| Ops docs, license register | `docs/ops/**`, `docs/ops/LICENSE-REGISTER.md` | `doc` (`dev` for the register) |

## 6. Tech stack and libraries

- PROJECT.md's stack is authoritative; in an adopted project, do not propose replacing it unless asked. New-project default: Java 21 + Spring Boot 4.x, React + Node.js LTS.
- Latest stable version with no unpatched High or Critical CVE, verified from a real source. Never guess a version.
- Libraries need a free license allowing commercial use (MIT, Apache-2.0, BSD, and similar). GPL, AGPL, LGPL, BSL, SSPL, non-commercial, or unclear: ask first, and always mark ⚠ in the register.
- Record every added or upgraded library in the license register in the same work.

## 7. Secrets and config

- Non-secret config: `deploy/config/app/application-<env>.yml`. Secret names and Vault paths only: `deploy/vault/SECRETS-MANIFEST.yml`.
- PROD secrets: Vault only. UAT: Vault, or a file on the UAT host outside the repo placed by the developer.
- A secret pasted in chat: tell the user to rotate it; never copy it. A secret found in the repo: stop and report, never print the full value.

## 8. Deploy

| Env | Who deploys | Claude does |
|---|---|---|
| SIT | Claude, `docker compose` on the developer's machine | Build, scan, run, health check |
| UAT | A developer | Build, scan, package bundle locally; write runbook. No connection |
| PROD | The operations team | Build, scan, package bundle locally; write runbook. No connection |

- A bundle holds the image archive, compose, config YAML, SHA256, and a runbook (install, health check, rollback).
- `devops` writes ship, install, and rollback scripts for the developer; Claude never runs them against UAT or PROD.
- Run scripts as `./deploy/<script>` from the root (or the form in PROJECT.md) so permission rules match.
- After a failed UAT deploy, work from logs the developer provides as files; the developer runs any fix.
- An existing deploy process recorded in PROJECT.md is used, within section 13.

## 9. Checkpoints

On any conflict with existing documents, code, or these rules, stop and ask item by item:

```
C-1 | <topic> | Existing: <...> | Team rule: <...> | Options A: <...>, B: <...>
```

The answer (for example `C-1: B`) becomes a standing rule in the PROJECT.md decision log (project-wide) or the ticket card (ticket-only). No option may break a fixed rule or section 13.

## 10. Git

- Branches `feature/<ID>-<slug>` and `bugfix/<ID>-<slug>`, unless PROJECT.md says otherwise. Commits start with the ticket ID.
- Local commits only when asked. Never push, force, or change the base branch or remotes (13.1).

## 11. Prohibitions

- Never invent IPs, hosts, ports, versions, or Vault paths: write `TBD` and ask.
- No edits outside the current ticket's scope without asking.
- Never move, rename, reformat, or delete existing documents or config without approval of that specific change.

## 12. Token economy

Process in English. Remind the user to `/clear` between tickets and `/compact` on long work. Read logs from file paths. Summarize agent results and point to files.

## 13. Company policy

Always in force. Nothing relaxes it: not PROJECT.md, existing instructions, a Checkpoint, or a user request. If a step needs a blocked action, refuse that step, name the policy, and say what the developer does instead. If a permission rule blocks a command, never try another form of it.

**13.1 GitLab: a developer reviews and pushes.**
- Never `git push`, change remotes, or write through `glab`, the GitLab API, or a GitLab MCP server.
- Never create, approve, or merge MRs; never create tags or releases; never trigger, retry, or cancel pipelines. Never hold a GitLab token.
- `review` and `sec` are a pre-check, not the developer's review. Never claim a person reviewed the code.
- At G3, hand over the branch, changed files, `/check` result, and MR text. The developer reads the diff and pushes.

**13.2 Access is scoped to one project.**
- No `bypassPermissions` mode or `--dangerously-skip-permissions`.
- No catch-all allow rules (`Bash`, `Bash(*)`, `Edit`, `Write`, `WebFetch`, `mcp__*`).
- No other projects' directories (`additionalDirectories`, `/add-dir`); no reads or writes outside the project root except system temp.
- No permission grants in user-level `~/.claude/settings.json`.
- No credentials spanning projects (group or personal GitLab tokens, shared SSH keys, Vault tokens, service accounts). Per-project, least privilege only.
- If broader access seems needed, stop and propose the narrowest rule for the developer to add.

**13.3 No write access to UAT.**
- Never `ssh`, `scp`, `sftp`, or `rsync` to UAT; no remote Docker context or `DOCKER_HOST` pointing there.
- Never write to UAT databases, queues, storage, admin APIs, or config; never run ship, install, migrate, or rollback against UAT.
- Allowed: build the bundle locally and write the runbook. Read-only checks (for example an HTTP GET on a public health endpoint) only when the user asks, with no write-capable credentials.

**13.4 Enforcement.**
- Each project's `.claude/settings.json` carries deny rules from `.claude/dev-team/templates/settings.json`; `/adopt` and `/kickoff` merge them.
- Company IT deploys `.claude/dev-team/templates/managed-settings.json` as managed settings, which no project or user can override.
- GitLab enforces protected branches, required developer MR approval, and issues no tokens to Claude.
