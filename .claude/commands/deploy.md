---
description: "Deploy with Docker: sit runs on this machine; uat and prod only build the bundle and runbook locally for a developer or the operations team to deploy"
argument-hint: "<sit|uat|prod> <version>"
---

<!-- dev-team-kit v3 -->
Deploy: $ARGUMENTS

Talk to the user in their language (Thai or English, matching their last message). Delegate, process, and write working documents in English. You are the coordinator. Follow the team rules on deploy (section 8), secrets (section 7), GATEs (section 3), and company policy (section 13).

## Preflight

Read `.claude/dev-team/PROJECT.md`. If it is missing or its Status is not `applied`, stop and tell the user to run `/adopt` (existing project) or `/kickoff` (new project). Resolve every path below through its path map. If PROJECT.md records an existing deploy process, follow it as far as section 13 allows; any step of it that pushes to GitLab or writes to UAT is done by the developer.

## Before starting

1. Parse the arguments: first the environment (`sit`, `uat`, or `prod`), second the version, for example `1.2.0`.
2. If the environment is not one of the three, stop and ask. If there is no version, ask. Never make one up.
3. Check that the working tree has no uncommitted changes. If it has, tell the user and ask whether to continue.
4. If the deploy files are incomplete, have `devops` create what is missing, then show the file list for approval (G2). **Stop and wait** before running anything.

## sit

SIT is the developer's own machine, where Claude Code runs.

1. **devops**: preflight → build → scan → `docker compose up -d` on this machine → health check
2. On success, **doc** updates the SIT sections of the ops docs if config, ports, or services changed.
3. Set the tickets in this version to `sit` (section 4 of the team rules says which tickets).

## uat

Claude has no write access to UAT (section 13.3). This command builds the bundle and runbook on this machine. A developer deploys.

1. **sec**: pre-release review of the whole project (OWASP, CVEs, licenses, secrets). On `FAIL`, stop and report.
2. **devops** in bundle mode for UAT: preflight (local checks only) → build → scan → package. No connection to any UAT host.
3. **doc**: update the UAT sections of the deployment guide and `CHANGELOG.md`.
4. **Handover (G4)**: give the user, in their language:
   - Bundle path and SHA256
   - Image scan summary and the `sec` result
   - Migrations included
   - Names of secrets the UAT host must already have (names only)
   - The runbook path, and the commands the developer runs, in order: ship, install, health check, rollback
   - `TBD` items to fill in first

End with the G4 line in the user's language. Thai: `⛔ ส่งต่อให้ dev: Claude ไม่ deploy เข้า UAT เอง dev ตรวจ bundle แล้ว deploy ตาม runbook` English: `⛔ Handover: Claude does not deploy to UAT. A developer checks the bundle and deploys with the runbook.`

**Stop here.** When the user later reports that the developer deployed this version to UAT, set its tickets to `uat` (section 4). A ticket becomes `done` when the user reports that it passed UAT or was released.

## prod

Claude does not connect to or run anything on a PROD host.

1. **sec**: pre-release review of the whole project. On `FAIL`, stop.
2. **devops** in bundle mode for PROD: build, scan, and package. Complete `docker-compose.prod.yml`, `application-prod.yml`, and `SECRETS-MANIFEST.yml`.
3. **doc**: update the PROD runbook in the deployment guide, the configuration guide, and the secrets and Vault guide.
4. Give the operations team this checklist:
   1. Put every secret in the manifest into Vault at its path.
   2. Check the URLs and config in `application-prod.yml` and `docker-compose.prod.yml`.
   3. Load or pull the image, then run `docker compose up -d`.
   4. Check health. On a problem, roll back to the previous image version.
5. Report the bundle path and SHA256, and the `TBD` items that must be filled in before the real deploy.

## When something fails

- **SIT**: show the failing step, the relevant log lines with the path of the full log, and the fix or rollback. **Stop and wait** for the user's decision. Do not retry by skipping a check.
- **UAT, after the developer deployed**: Claude cannot reach UAT. Ask the developer for the log as a file, have `debug` analyze it if the cause is unclear, and give the developer the rollback or fix steps to run.

## Final summary

- Result of each step and of the health check (SIT)
- Bundle path and SHA256 (UAT, PROD)
- Documents updated
- Commands the developer can copy and run
