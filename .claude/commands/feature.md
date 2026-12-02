---
description: "Start a new feature: plan, arch, and qaplan prepare the plan, design, and test plan, then stop for approval before any code"
argument-hint: "[ID] <requirement>"
---

<!-- dev-team-kit v3 -->
Plan a feature: $ARGUMENTS

Talk to the user in their language (Thai or English, matching their last message). Delegate, process, and write working documents in English. You are the coordinator. No code is written in this command.

## Preflight

Read `.claude/dev-team/PROJECT.md`. If it is missing or its Status is not `applied`, stop and tell the user to run `/adopt` (existing project) or `/kickoff` (new project). Resolve every path below through its path map.

## 1. Identify the ticket

- If the arguments start with an ID in the project's ticket scheme, use it. If that ticket exists, read its card first and treat this as a change or addition to its requirement.
- With no ID, follow section 4 of the team rules: search the ticket register, then ask the user which ticket this belongs to or is closest to, with the option to open a new one and the next number. **Stop and wait.**

## 2. Delegate

Normal order:

1. **plan**: send the ID, type, Related tickets, and the full requirement. It produces the card and the plan. If `plan` returns questions, ask the user and pass the answers back.
2. **arch**: produces the design and any ADRs. If `arch` reports an impact on the plan, send it back to `plan` to adjust before continuing.
3. **qaplan**: produces the test plan.

When the requirement touches auth, PII, file upload, crypto, signing, or payments, or the user asks for `sec` at planning time:

1. Run `plan` and `sec` (threat model mode) **in parallel**.
2. Save the `sec` output to the security requirements file (default `docs/design/SECURITY-<ID>.md`) exactly as received.
3. **arch** uses both results.
4. **qaplan** uses the design and the security requirements to write security test cases.

If the user specified an order or parallelism in the requirement, follow it, unless it would start an agent before the output it depends on exists.

If any agent returns a Checkpoint (`C-n`), stop and ask the user immediately.

## 3. Summarize and wait for approval (G1)

Summarize for the user:

- Ticket ID and title
- Files produced
- In scope and out of scope
- Task list in brief, and which tasks need `sec`
- Main design decisions
- Main security requirements, if any
- Number of test cases
- Assumptions made and open questions

End with the G1 line in the user's language. Thai: `⛔ รออนุมัติ: ตอบ "อนุมัติ" แล้วสั่ง /implement <ID> หรือบอกสิ่งที่ต้องการแก้` English: `⛔ Waiting for approval: reply "approve" and run /implement <ID>, or say what to change.`

**Stop here.** If the user asks for a change, have the owning agent update its file, check that the downstream files (design, test plan) still agree, then summarize again and wait again.

When the user approves, set the ticket status to `approved` in both the card and the register, and add a line to the card history.
