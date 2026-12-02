# Project Profile

Project-specific facts and decisions for the dev team workflow. Written by `/adopt` or `/kickoff`. This file overrides the defaults in `.claude/rules/dev-team.md`.

## Activation

| Item | Value |
|---|---|
| Status | pending |
| Mode | new / adopted |
| Applied on | YYYY-MM-DD |
| Applied by | <user> |
| Inventory | `.claude/dev-team/ADOPTION-INVENTORY.md` (adopted projects only) |

`Status` values: `pending` (rules not in force), `applied` (rules in force).

## Project

| Item | Value |
|---|---|
| Project name | TBD |
| PROJECT_KEY | TBD |
| App name (image and bundle name) | TBD |
| Base branch | TBD |
| Ticket scheme | local `{PROJECT_KEY}-NNN` / external (describe) |
| Next ticket number | 001 |
| Working doc language | English |
| User-facing doc language | Thai |

## Tech stack

Authoritative stack for this project. Versions are the ones actually in use.

| Layer | Technology | Version | Source |
|---|---|---|---|
| Backend | TBD | TBD | |
| Frontend | TBD | TBD | |
| Database | TBD | TBD | |
| Build and test commands | TBD | | |

## Environments

| Env | Host | Notes |
|---|---|---|
| SIT | machine running Claude Code | |
| UAT | TBD | SSH user, port, install path are in `deploy/config/uat.env` |
| PROD | not accessed by Claude | |

## Path map

Only rows that differ from the defaults in section 5 of the team rules. Leave empty if the project uses the defaults.

| Item | Path in this project | Note |
|---|---|---|

## Existing conventions kept

Conventions found in the project's existing documents that stay in force. Each row cites the source file.

| Topic | Convention | Source |
|---|---|---|

## Decision log

Answers to Checkpoints. Each answer is a standing rule.

| ID | Date | Topic | Decision | Decided by |
|---|---|---|---|---|

## Open items

| Item | Missing information | Who may know |
|---|---|---|
