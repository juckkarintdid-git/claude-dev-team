---
description: "Adopt the dev team workflow in an existing project: read every existing .md file first, report conflicts with the team rules, wait for decisions, then activate the rules"
argument-hint: "[resume | status]"
---

<!-- dev-team-kit v3 -->
Adopt the dev team workflow in this existing project. Arguments: $ARGUMENTS

Talk to the user in their language (Thai or English, matching their last message). Delegate, process, and write working documents in English. You are the coordinator.

The point of this command: the team rules in `.claude/rules/dev-team.md` must not change how this project works until everything the project has already written down has been read and every conflict has been decided by the user. Until step 6, the rules are **not in force** and the only files you may create or edit are `.claude/dev-team/ADOPTION-INVENTORY.md` and `.claude/dev-team/PROJECT.md`.

## 0. Check state

- `status` argument: report the Activation table of `.claude/dev-team/PROJECT.md` and the inventory progress, then stop.
- If PROJECT.md exists with Status `applied`: tell the user adoption is already done and ask whether they want to re-run it (for example after large documentation changes). Stop unless they say yes.
- If `ADOPTION-INVENTORY.md` exists and PROJECT.md is `pending` or missing: this is a resume. Re-run the file listing of step 1, add new files, mark deleted ones, and set `Read: no` on any file whose current hash differs from its `Hash` column. Then continue from the first file not marked `read`.
- If the repository has no source code and no documents of its own, this is a new project: tell the user to run `/kickoff` instead and stop.

## 1. Inventory

List every Markdown file in the repository. Nothing is sampled or skipped by judgment.

Include:

- All `**/*.md` and `**/*.mdx`, at any depth
- `CLAUDE.md`, `CLAUDE.local.md`, `AGENTS.md` at the root and in subdirectories, and `.claude/CLAUDE.md`
- Existing `.claude/rules/**`, `.claude/agents/**`, `.claude/commands/**`, `.claude/skills/**`

Exclude only:

- The kit's own files: `.claude/rules/dev-team.md`, `.claude/dev-team/**`, and any file under `.claude/agents/` or `.claude/commands/` that contains the marker `dev-team-kit`. A file there without the marker belongs to the project and is inventoried, even if it has the same name as a kit agent or command (that means the kit's copy was skipped at install).
- Dependency and build output directories: `node_modules`, `target`, `build`, `dist`, `out`, `vendor`, `.git`, `.venv`, `.gradle`, `.next`, and anything matched by `.gitignore`, except `CLAUDE.local.md` and `.claude/settings.local.json`, which are usually gitignored and are always included

Also read, as non-Markdown context: `.claude/settings.json`, `.claude/settings.local.json`, the build files (`pom.xml`, `build.gradle`, `package.json`), existing deploy files (Dockerfiles, compose files, deploy scripts, CI config), and `git branch -a` plus the last 30 commit subjects to see the branch and commit conventions actually in use.

**Collision check:** run `git status --porcelain .claude` and `git diff --stat .claude`. Any kit agent or command that shows as *modified* (not new) overwrote a file the project already had. List these. Read the original with `git show HEAD:<path>` and include it in the inventory.

Write `.claude/dev-team/ADOPTION-INVENTORY.md` with one row per file: `# | Path | Lines | Hash | Kind | Read | Findings`. `Hash` is the output of `git hash-object <path>` (or `sha256sum` outside git), so a resume can tell which files changed. `Read` starts as `no`. Tell the user how many files were found, grouped by directory.

## 2. Read everything

Read **every** inventoried file completely, start to end. A file longer than one read is read in consecutive chunks until its last line. Headings, a search hit, or the first screen do not count as reading.

- Up to about 25 files: read them yourself.
- More than that: split into batches by directory and send each batch to `research` (run batches in parallel). Tell each `research` call that this is part of `/adopt`, list the exact files, and require a per-file extraction in the format below. If a batch comes back missing a file, send that file again.

For each file, record in the inventory row: `Read: yes` and a short Findings entry covering whatever the file states about:

1. Instructions to Claude or other agents, and house rules
2. Language used for documents and for replies
3. Ticket or issue scheme, IDs, and where work is tracked
4. Where plans, designs, ADRs, test plans, test reports, and ops docs live, and their naming
5. Branch, commit, PR, and review conventions
6. Tech stack and versions, build and test commands
7. Library and license policy
8. Secrets and config handling
9. Environments, hosts, deploy process, rollback
10. Testing strategy and quality gates
11. Existing agents, commands, skills, hooks, and permission settings
12. Decisions already made (ADRs, decision logs) and open TODO or TBD items

Write "nothing relevant" when a file has none of these. Never record a secret value; note its location and tell the user.

For files read by `research`, a `yes` needs the agent's confirmation that it reached the last line, and its extraction must cover the file's line count from the inventory. Before raising a Checkpoint or recording a convention that rests on a `research` extraction, open the cited lines yourself and confirm the wording.

Do not go to step 3 while any row is `Read: no`. If a file cannot be read, stop and ask the user whether to exclude it; record the exclusion and the reason in the inventory.

## 3. Compare with the team rules

Now read `.claude/rules/dev-team.md` against the findings, section by section. Classify every topic:

- **Same**: the project already does what the team rule says. No action.
- **Gap**: the project says nothing; the team rule would add something new.
- **Conflict**: the project says or does something different.
- **Project-only**: the project has a rule the team rules do not cover. It stays in force.

Also check:

- Existing documents that contradict each other. Report these; do not resolve them yourself.
- Existing agents, commands, or skills with the same name or purpose as the kit's.
- Existing work in progress (open branches, unfinished plans) that the workflow should pick up as tickets.
- Whether the default paths in section 5 would land next to or on top of existing files.
- Anything that breaks company policy (section 13): CI or scripts that would let Claude push or deploy to UAT, existing permission settings that grant broad or cross-project access, credentials stored in the repo. Report these as findings to fix, never as Checkpoint options.

## 4. Report and G0

Present, in the user's language:

1. **What was read**: file count, and the path of the inventory.
2. **How the project works today**: a short profile (stack, ticket scheme, doc locations, branch and deploy conventions), each line citing its source file.
3. **Same** and **Project-only** items, briefly.
4. **Gaps**: what the team rules would newly introduce.
5. **Checkpoints**, one per conflict, numbered:

   ```
   C-1 | <topic> | Existing: <what and where, with file path> | Team rule: <...> | Options A: keep existing, B: use team rule, C: <hybrid, if sensible>
   ```

   For each, give a one-line recommendation. Default recommendations: keep existing for anything that would require moving, renaming, or rewriting existing files or changing a running deploy process; use the team rule for new work where the project has no stated convention; the fixed rules in section 0 are not offered as options, but if the project currently breaks one (for example a secret in the repo), report it as a finding that needs fixing.
6. **Apply plan**: the exact list of files that step 6 will create or edit, with a one-line reason each. If the project has no root `CLAUDE.md`, list creating one from the template as a separate item the user can accept or decline.

End with the G0 line in the user's language. Thai: `⛔ G0: ตอบ Checkpoint ทุกข้อ (เช่น "C-1: A") และอนุมัติ apply plan ก่อน กฎใหม่ยังไม่มีผลจนกว่าจะอนุมัติ` English: `⛔ G0: answer every Checkpoint (for example "C-1: A") and approve the apply plan. The new rules are not in force until then.`

**Stop here.** Do not continue until every Checkpoint has an answer and the user approves the apply plan. If the user asks about an option, explain the trade-off and wait again. If an answer is ambiguous, ask again.

## 5. Record decisions

Create `.claude/dev-team/PROJECT.md` from `.claude/dev-team/templates/PROJECT.md` with `Status: pending`, `Mode: adopted`. Fill in:

- Project table, including the ticket scheme in use and the document language the existing docs use
- Tech stack as actually found in the build files, not the kit defaults
- Path map: one row for every item whose existing location differs from the default
- Existing conventions kept: every Project-only item and every Checkpoint answered "keep existing", with the source file
- Decision log: every Checkpoint answer
- Open items: anything still unknown

Show the user the finished PROJECT.md path and a short summary.

## 6. Apply

Only the changes in the approved apply plan. Typical items:

- Have `plan` create the ticket register and the `{PROJECT_KEY}-000` card for the adoption itself, at the path from the path map (tell it the call is part of `/adopt`). With an external ticket scheme, create only the register, keyed by external IDs. Do not back-fill old work unless the user asked.
- Merge `.claude/dev-team/templates/settings.json` into `.claude/settings.json`: add the missing `deny` and `ask` entries and `disableBypassPermissionsMode`, keep everything else already there, never replace the file. If the project has its own scripts that push to GitLab, ship to UAT, or run against UAT, add `deny` entries for them in the exact form they are run, and record that form in PROJECT.md. Show the diff first.
- Remove nothing from the project's settings on your own. If an existing setting breaks section 13 (for example `bypassPermissions` as default mode, a catch-all allow rule, `additionalDirectories` pointing at another project), report it as a finding and let the developer change it.
- For each kit agent or command that collided with an existing one: apply the user's Checkpoint decision (keep theirs, keep the kit's, or rename one).
- Root `CLAUDE.md`, only if the approved apply plan includes it: when there is none, create it from `.claude/dev-team/templates/CLAUDE.md` with the build, test, single-test, lint, and run commands found in the build files and CI config, the layout, and the conventions already recorded in PROJECT.md. Run each command once and mark any that did not pass as `(not verified: <reason>)`. When a `CLAUDE.md` already exists, do not edit it; the finish report proposes the exact lines to add (the pointer to PROJECT.md, missing commands) for the user to decide.

Never, in this command:

- Edit, move, rename, reformat, or delete any existing document, `CLAUDE.md`, `AGENTS.md`, or existing rule file. If an existing instruction file should point to the team rules or should be corrected, propose the exact edit and let the user decide separately.
- Change source code, build files, deploy files, or CI.
- Commit, push, or touch GitLab in any way.

Last, set `Status: applied` with today's date in PROJECT.md.

## 7. Finish

Report in the user's language: files created and edited, decisions recorded, open items, anything the user should fix by hand (contradicting documents, fixed-rule violations found), and the next step (`/feature <requirement>`, or `/clear` first if this session read many files).
