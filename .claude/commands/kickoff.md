---
description: "Start a new project (run once): plan asks the first questions, then arch, sec, devops, and doc lay the project's foundation. For an existing project use /adopt instead"
argument-hint: "<project name> <short description>"
---

<!-- dev-team-kit v3 -->
Start a new project: $ARGUMENTS

Talk to the user in their language (Thai or English, matching their last message). Delegate, process, and write working documents in English. You are the coordinator: delegate in the order below and summarize each step briefly.

## Before starting

- If the repository already has source code, documents, or a `CLAUDE.md` of its own (the kit's own files under `.claude/` do not count), this is an existing project: stop and tell the user to run `/adopt`. Continue only if the user confirms the repository is meant to start fresh.
- If `.claude/dev-team/PROJECT.md` exists with Status `applied`, kickoff or adoption already ran. Stop and ask whether to continue from there, redo it, or cancel.
- If the arguments have no project name, ask for it.

## Steps

1. **plan asks**: send the project name and description to `plan` in kickoff mode, round one, to get the question list. Ask the user item by item, offering defaults. **Stop and wait.** Anything the user does not know yet is `TBD`.
2. **Project profile**: create `.claude/dev-team/PROJECT.md` from `.claude/dev-team/templates/PROJECT.md` with `Mode: new` and `Status: pending`, filled from the answers.
3. **plan writes**: send all answers to `plan`, round two. It creates the ticket register (from `.claude/dev-team/templates/TICKETS.md`), the `{PROJECT_KEY}-000` card, and `docs/plans/PLAN-KICKOFF.md`.
4. **arch**: writes `docs/design/ADR-001-tech-stack.md` with real version numbers and licenses, and `docs/design/ARCHITECTURE.md`. Copy the chosen stack into the Tech stack table of PROJECT.md.
5. **sec**: checks CVEs, support status, and licenses for everything in ADR-001. On `FAIL`, send it back to `arch` and have `sec` re-check. A license that needs ⚠ goes to the user as a Checkpoint.
6. **devops**: creates the `deploy/` skeleton from ADR-001 and the environment data, then show the file list for the user's approval (G2). No build and no deploy yet.
7. **doc**: creates every ops document from PLAN-KICKOFF, ADR-001, ARCHITECTURE, and `deploy/`.
8. **Permissions**: merge `.claude/dev-team/templates/settings.json` (its `deny` and `ask` entries and `disableBypassPermissionsMode`) into `.claude/settings.json` (create it if absent; never drop existing entries). Show the change.
9. **Project instructions**: if there is no root `CLAUDE.md`, create one from `.claude/dev-team/templates/CLAUDE.md` (see `.claude/dev-team/templates/CLAUDE.example.md` for the level of detail). Fill the Commands table from ADR-001 and `deploy/`, including a single-test command and the "Done means" command. Commands that cannot run yet because no code exists are written as planned and marked `(not yet verified)`; never claim a command was verified that was not run. Fill Layout from ARCHITECTURE.md. Leave Gotchas empty. No secret values, hosts, or versions. Do not copy the team rules or PROJECT.md into it; they load on their own. Keep it under about 100 lines.
10. **Activate**: set `Status: applied` with today's date in PROJECT.md.

Steps 6 and 7 run only after step 5 passes. Tell each agent the call is part of `/kickoff`, since the rules are not active until step 10.

## Final summary

- Files created, by agent
- Tech stack and versions chosen
- Every `TBD`, the file it sits in, and who may know the answer
- Next step: `/feature <requirement>` for the first feature

No application code is written in `/kickoff`.
