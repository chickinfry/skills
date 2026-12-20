---
name: chickinfry-workflow
description: Build, validate, generate, run, and deploy Chickinfry applications using the chik CLI and chik/*.chik declarations. Use when creating a Chickinfry project, editing declarations, generating server or SDK code, running locally, or preparing deployments.
license: Apache-2.0
compatibility: Requires the verified 0.6.0 chik CLI with its matching TypeScript runtime, Node.js, and Go (when generating Go client SDKs). Older CLIs reject new .chik input.
metadata:
  author: Chickinfry
  version: "0.1.0"
---

# Chickinfry

Use this skill when creating, modifying, validating, running, or deploying a Chickinfry application.
Work through the `chik` CLI and the project declarations in `chik/*.chik`.

Published documentation:
- Docs index for agents: `https://chickinfry.dev/llms.txt`
- Product bundles: `https://chickinfry.dev/llms/<product>.txt` (`auth`, `database`, `storage`, `secrets`, `clients`, `deployments`, `domains`, `operations`)
- CLI command reference: `https://chickinfry.dev/reference/cli/chik/`
- Single-page Markdown: append `.md` to any docs path (for example `https://chickinfry.dev/tutorials/first-app.md`).

## Core workflow

1. Check the installed CLI version before any .chik work. The verified combination is the 0.6.0 CLI with its matching TypeScript runtime (see https://chickinfry.dev/reference/support/). Older CLIs reject the new .chik declarations, so if `chik --version` reports anything older than 0.6.0, stop and tell the user to update the CLI instead of proceeding:

```sh
chik --version
```

2. Initialize a new project in an empty directory (no sign-in required):

```sh
chik init
```

`chik init` creates `chik/project.chik`, the `server/` workspace, `go.mod`, and a project-local `.agents/skills/chickinfry/SKILL.md`.

3. Edit declarations under `chik/*.chik` (`project.chik`, `schema.chik`, `api.chik`, `auth.chik`, `clients.chik`), then validate, format, and generate code:

```sh
chik check
chik fmt
chik generate
```

4. Install workspace dependencies and run locally:

```sh
npm install
chik dev
```

5. For linked projects, preview changes before applying migrations or deployments:

```sh
chik status
chik database migrate --dry-run
chik deploy --dry-run
```

## Non-negotiable rules

- **Never edit generated directories**: Never modify `server/generated/` or `client/generated/`. Edit `chik/*.chik` declarations and run `chik generate` (use `chik generate --check` in CI or before finishing to verify generated files are up to date).
- **Do not mix declaration formats**: A project uses either `.chik` files (recommended) or legacy YAML files, never both in the same project.
- **Never handle user credentials or secrets**: Ask the user to run `chik auth login`, `chik auth signup`, `chik link`, `chik add database`, or `chik secret` in their own terminal. Never request, store, or print passwords, tokens, API keys, or database connection strings, and never put them in `chik/*.chik` or source control.
- **Require explicit approval before remote mutations**: Before running `chik database migrate --saved-plan`, `chik deploy`, `chik deploy --saved-plan`, or `chik deploy rollback`, run `--dry-run`, summarize the exact target and expected changes for the user, and wait for explicit approval.
- **Use `chik` for all project operations**: Do not bypass `chik` with raw SQL migrations, cloud provider dashboards, or direct infrastructure APIs.
- **Identify agent-run deployments**: When running `chik deploy`, set `CHIK_AGENT=<tool-name>` if your tool does not already export a marker (`CLAUDECODE=1`, `CODEX_THREAD_ID`, `CURSOR_AGENT`, `GEMINI_CLI=1`, or `AI_AGENT`). Users can set `DO_NOT_TRACK=1` to omit agent metadata.

## Useful diagnostic commands

- `chik check` — Validate all `chik/*.chik` declarations.
- `chik fmt --check` — Verify canonical formatting without rewriting files.
- `chik explain` — List declaration error codes, or `chik explain <number>` to inspect a specific error.
- `chik generate --check` — Verify generated server and SDK artifacts match declarations without writing files.
