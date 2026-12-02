---
description: "Pre-handover check: review and sec inspect the current branch's diff against the base branch, in parallel, then hand over to a developer to review and push"
argument-hint: "[ID]"
---

<!-- dev-team-kit v3 -->
Pre-PR check: $ARGUMENTS

Talk to the user in their language (Thai or English, matching their last message). Delegate, process, and write working documents in English. You are the coordinator. This command changes no code.

## Preflight

Read `.claude/dev-team/PROJECT.md`. If it is missing or its Status is not `applied`, stop and tell the user to run `/adopt` (existing project) or `/kickoff` (new project). Resolve every path below through its path map.

## Before starting

1. Take the base branch from PROJECT.md and the ticket ID from the arguments or the branch name. If neither gives an ID, ask the user.
2. List the files changed against the base branch, including uncommitted ones. If nothing changed, say so and finish.
3. If the branch is behind the base branch, note it in the summary.

## Steps

Send **review** and **sec** in parallel. Give both: the ticket ID, the base branch, the list of changed files, and the paths of the plan, the design, and the security requirements file if any.

- `review`: the whole branch diff against every AC, and run the build, tests, and lint
- `sec`: the diff against OWASP, leaked secrets, dependencies added or upgraded, and licenses against the license register

## Summary

- **Overall**: ready for developer review when `review` returns `APPROVED` and `sec` does not return `FAIL`. Otherwise not ready.
- Build, test, and lint results
- What must be fixed before the PR, merged from both agents, most severe first, with `file:line`
- What should be fixed but does not block the PR
- Topics `sec` did not check, if any
- ACs with no code or no test behind them

If not ready, ask whether to send `dev` to fix the blocking items. **Stop and wait.** After fixes, run `/check` again.

If ready, this is the code handover (G3):

1. Have `doc` write the MR description and commit message text.
2. Give the developer: the branch name, the list of changed files, the `/check` result, and the MR description.
3. End with the G3 line in the user's language. Thai: `⛔ ส่งต่อให้ dev: Claude ไม่ push เข้า GitLab เอง dev ต้อง review diff ด้วยตัวเองก่อน แล้วจึง push และเปิด MR` English: `⛔ Handover: Claude does not push to GitLab. A developer reviews the diff personally, then pushes and opens the MR.`

**Stop here.** Never push, open an MR, or call GitLab (team rules, section 13.1). The `review` and `sec` results are a pre-check, not the developer's review.
