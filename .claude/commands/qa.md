---
description: "Test a ticket whose code is done: tester writes and runs automated tests from the test plan and produces the test report"
argument-hint: "<ID>"
---

<!-- dev-team-kit v3 -->
QA: $ARGUMENTS

Talk to the user in their language (Thai or English, matching their last message). Delegate, process, and write working documents in English. You are the coordinator.

## Preflight

Read `.claude/dev-team/PROJECT.md`. If it is missing or its Status is not `applied`, stop and tell the user to run `/adopt` (existing project) or `/kickoff` (new project). Resolve every path below through its path map.

## Before starting

1. If there is no ticket ID, ask the user.
2. The test plan must exist. If it does not, tell the user and offer to have `qaplan` write it first.
3. Read the card. If tasks in the plan are unfinished, tell the user and ask whether to test what is done or wait.
4. Set the status to `qa` in both the card and the register.

## Steps

1. Send **tester** the ID and the paths of the test plan and design. It produces the test report.
2. Summarize for the user: counts passed, failed, blocked, and manual, with a short bug list.

## When bugs are found

Show the bug list and ask the user, per bug or for all:

- **`dev` fixes directly**: when the cause is clear from the report
- **`debug` finds the cause first**: when the failure is intermittent, hard to reproduce, or unexplained

Offer `tester`'s recommendation as the default, then **stop and wait**. Bugs found during QA keep the same ticket ID.

After the user chooses:

1. If `debug`: it produces the debug report. Summarize the root cause for the user before handing on.
2. **dev** fixes, writing the failing test first, then **review** checks. At most 3 rounds.
3. **tester** re-runs only the test cases that failed and the related regression, and updates the same report.

## Final summary

- Overall `PASS` or `FAIL` by the test plan's pass criteria
- Bugs fixed and bugs still open
- Test cases that need manual testing
- Next step: on a pass, `/check`, then handover to a developer for review and push; otherwise what must happen first

Add a line to the card history. Never report a pass while a P1 test case is failing or blocked.
