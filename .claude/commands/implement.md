---
description: "Implement an approved plan one task at a time: dev writes, review checks, and sec checks the risky tasks"
argument-hint: "<ID> [task <number or range>]"
---

<!-- dev-team-kit v3 -->
Implement: $ARGUMENTS

Talk to the user in their language (Thai or English, matching their last message). Delegate, process, and write working documents in English. You are the coordinator. You do not write code yourself.

## Preflight

Read `.claude/dev-team/PROJECT.md`. If it is missing or its Status is not `applied`, stop and tell the user to run `/adopt` (existing project) or `/kickoff` (new project). Resolve every path below through its path map.

## Before starting

1. Parse the arguments: the first is the ticket ID; `task 1-3` or `task 2` selects tasks. With no selection, do every unfinished task.
2. If there is no ID, ask the user.
3. Read the card and the plan. The plan, design, and test plan must all exist.
4. Check G1: the status must be `approved` or `in-dev`. If it is `planned` and the user explicitly approved ("อนุมัติ" or "approve") in this message or right after the `/feature` summary, set it to `approved`. Otherwise stop and ask for approval. Running `/implement` is not approval by itself. Do not start coding.
5. Set the status to `in-dev` in both the card and the register.

## Loop over tasks in plan order

1. **dev**: send the ID, the task number, and the paths of the plan, the design, and the security requirements file if any.
2. **review**: send the ID, the task number, and the files `dev` changed.
3. Also send **sec**, in parallel with `review`, when the plan marks the task as needing `sec`, when the task touches auth, sessions, permissions, PII, file upload, crypto, keys, certificates, or external calls, or when `review` recommends it.
4. If `review` returns `CHANGES REQUESTED` or `sec` returns `FAIL`: send the items back to `dev`, then review again. At most **3 rounds** per task.
5. After 3 rounds without a pass, stop the whole command, report the open items and both sides' positions, and let the user decide.
6. On a pass, tell the user in one line which task is done, then start the next.

Stop and ask the user immediately when:

- An agent returns a Checkpoint (`C-n`) or a question
- `dev` needs a library whose license requires ⚠
- `dev` reports that the plan or design cannot be followed. Ask whether `plan` or `arch` should update the document first.
- The project's build or tests break for a reason outside the task

Do not run several tasks at once unless the plan says they are independent and touch different files.

## Final summary

- Tasks done, and tasks left with the reason
- Review rounds per task
- Files changed overall
- New libraries, config keys, and secrets. For new config or secrets, offer to have `devops` add them to the YAML and the manifest.
- `should-fix` items not yet fixed
- Next step: `/qa <ID>`

Add a line to the card history. Commit locally only if the user asks. Never push; a developer reviews the diff and pushes (team rules, section 13.1).
