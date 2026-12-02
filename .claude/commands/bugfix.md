---
description: "Fix a bug: research finds the relevant code, debug finds the root cause when it is unclear, dev writes a failing test first and then fixes, review checks"
argument-hint: "[ID] <symptom>"
---

<!-- dev-team-kit v3 -->
Fix a bug: $ARGUMENTS

Talk to the user in their language (Thai or English, matching their last message). Delegate, process, and write working documents in English. You are the coordinator. You do not change code yourself.

## Preflight

Read `.claude/dev-team/PROJECT.md`. If it is missing or its Status is not `applied`, stop and tell the user to run `/adopt` (existing project) or `/kickoff` (new project). Resolve every path below through its path map.

## 1. Identify the ticket

- If the arguments start with an ID, use it.
- Otherwise search the ticket register and ask the user, following section 4 of the team rules.
- A bug found during QA of an unfinished ticket keeps that ticket's ID.
- A bug after release gets a new ticket of type `bug` with Related pointing to the original. Have `plan` create the card and a short plan with the symptom, the expected behavior, and the ACs.

If the symptom is not enough to reproduce, ask the user for: steps, expected result, actual result, environment, and the log path. **Stop and wait.**

## 2. Find the relevant code

Send **research** the symptom, key terms, and any class or endpoint the user named. It returns the relevant code locations and the tests covering them.

## 3. Decide whether debug is needed

Send **debug** when:

- The bug is intermittent or hard to reproduce
- It involves concurrency, performance, memory, or timeouts
- The `research` result points to more than one possible cause
- The user asked for the root cause

If the cause is clear from the symptom and the `research` result, go to step 4.

When `debug` finishes, give the user the root cause, the confidence, and the proposed fix. If confidence is not high, or there are several fixes with different consequences, **stop and ask the user** before handing on.

## 4. Fix and check

1. **dev**: send the symptom, the locations from `research`, and the debug report path if any. It writes a failing test that reproduces the bug, runs it to see it fail, then fixes.
2. **review**: checks the diff, confirming the new test really catches the bug and the fix matches the root cause. Send **sec** in parallel if the fix touches auth, permissions, PII, file upload, or crypto.
3. On a fail, send it back to `dev`. At most 3 rounds, then stop and report to the user.

If the fix requires changing the design, the API, or the data model, stop and ask whether `arch` should update the design first.

## Final summary

- Root cause in one or two sentences, with `file:line`
- What was fixed and the files changed
- Tests added and the test results
- Other places that may have the same problem, if `debug` reported any
- Next step: `/qa <ID>` for regression, then `/check`

Add a line to the card history. Commit locally only if the user asks. Never push; a developer reviews the diff and pushes (team rules, section 13.1).
