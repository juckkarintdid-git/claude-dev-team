# Dev Team Kit

A multi-agent workflow for Claude Code that keeps development inside company policy: 11 agents, 8 slash commands, and one rules file. Claude processes in English to save tokens and talks to the developer in Thai or English.

## Company policy built in

These hold in every session, before and after adoption, and nothing in a project can relax them (rules section 13):

1. **GitLab**: Claude never pushes, opens or merges MRs, or calls GitLab. A developer reviews the diff personally, then pushes.
2. **Access per project**: no bypass mode, no catch-all permissions, no access to other projects' folders, no credentials shared across projects.
3. **UAT**: Claude has no write access. It builds the bundle and runbook on the developer's machine; a developer deploys.

## Contents

| Path | What it is |
|---|---|
| `.claude/rules/dev-team.md` | Team rules. Loaded automatically. Sections 1 to 12 stay inactive until the project is adopted or kicked off; section 13 (company policy) is always active |
| `.claude/agents/*.md` | plan, arch, qaplan, sec, debug, dev, review, tester, devops, research, doc |
| `.claude/commands/*.md` | adopt, kickoff, feature, implement, qa, check, deploy, bugfix |
| `.claude/dev-team/templates/` | Project profile, ticket register, ticket card, `CLAUDE.md` template and filled example, project `settings.json`, and `managed-settings.json` for IT |
| `.claude/dev-team/CLAUDE-MD-GUIDE.md` | Guide for developers (Thai) on writing and maintaining the project's `CLAUDE.md` |

The kit does not contain a root `CLAUDE.md`, `docs/`, `deploy/`, or `.claude/settings.json`, so it does not overwrite those. `/kickoff` creates `CLAUDE.md` from the template; `/adopt` creates it only if the project has none and the user approves.

## Install

Unpack at the project root **without overwriting**:

```bash
unzip -n claude-dev-team.zip -d /path/to/project
```

`-n` skips files that already exist. On Windows, run the same command in Git Bash or WSL, or use 7-Zip and choose "Skip" when it asks about existing files. Do not extract with Windows Explorer, which offers to replace files.

Then start a new Claude Code session at the project root.

## First run

| Project | Run | What happens |
|---|---|---|
| Existing project | `/adopt` | Reads every existing `.md` and the existing `.claude/` setup, reports conflicts as Checkpoints, waits for your answers, then activates the rules and merges the deny rules into `.claude/settings.json` |
| New, empty project | `/kickoff <name> <description>` | Asks the first questions, then sets up plan, architecture, deploy files, ops docs, and the deny rules |

## Enforcement

The rules file tells Claude what not to do. These layers stop it even if it tries:

| Layer | Who sets it | What it does |
|---|---|---|
| Project `.claude/settings.json` | `/adopt` or `/kickoff` merges the template | Denies `git push`, `glab`, `ssh`, `scp`, `sftp`, `rsync`, remote Docker, and the UAT ship and install scripts. Disables bypass mode |
| Managed settings | Company IT deploys `templates/managed-settings.json` | The same core denies, on every machine, and no project or user can override them |
| GitLab | GitLab admins | Protected branches, MR approval required from a developer, no tokens issued to Claude |
| UAT | Infrastructure team | Claude's machine has no credentials for UAT hosts |

Deny rules match command text, so a determined workaround (a script that calls `ssh` inside) can slip past the project settings. The managed settings, GitLab protections, and missing UAT credentials are what make the policy hold.

## Files created in the project

- `.claude/dev-team/PROJECT.md`: project profile, path map, and decision log. Overrides the defaults in the rules file, except section 13.
- `.claude/dev-team/ADOPTION-INVENTORY.md`: every `.md` file `/adopt` read, with what it found (adopted projects only).

## Turning it off

Set `Status` to `pending` in `.claude/dev-team/PROJECT.md`. Section 13 stays in force while the rules file is present. To remove the kit, delete the files listed under Contents.
