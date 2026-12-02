# <Project name>

<One or two sentences: what the system does, for whom, and its main parts.>

This repo uses the dev team workflow. Team rules load automatically from `.claude/rules/dev-team.md`. Project facts, path map, and decisions: `.claude/dev-team/PROJECT.md`. Every change starts from a ticket ID.

## Commands

Run from the repo root. Verified by running on <YYYY-MM-DD>.

| Task | Command |
|---|---|
| Install dependencies | `<command>` |
| Build | `<command>` |
| All tests | `<command>` |
| One test | `<command>` |
| Lint and format check | `<command>` |
| Format (auto-fix) | `<command>` |
| Run locally | `<command>` |
| SIT deploy | `./deploy/deploy.sh sit <version>` |

Done means `<the single command that must pass before reporting a task finished>` passes. Show its real output.

## Layout

- `<path>`: <what lives there>
- `<path>`: <what lives there>
- `<path>`: generated, never edit by hand

## Conventions

Only what a reader cannot infer from the code or the linter.

- <convention>
- <convention>

## Gotchas

Mistakes that have already happened here. Add one each time Claude repeats a mistake.

- <gotcha>

## Local environment

- Services needed: <database, cache, queue, and how to start them>
- Environment variable names (values are never in this file): <NAME>, <NAME>
- Test data: <how to seed or reset>
