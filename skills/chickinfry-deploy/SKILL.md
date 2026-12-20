---
name: chickinfry-deploy
description: Link a Chickinfry project, preview and apply PostgreSQL schema migrations, deploy server and web clients, inspect status, and roll back safely using the chik CLI. Use when linking, migrating, deploying, or inspecting remote Chickinfry environments.
license: Apache-2.0
compatibility: Requires the verified 0.6.0 chik CLI (matching TypeScript runtime) and an authenticated Chickinfry account for remote operations. Older CLIs reject new .chik input; see https://chickinfry.dev/reference/support/.
metadata:
  author: Chickinfry
  version: "0.1.0"
---

# Chickinfry Deployments and Migrations

Use this skill when linking a project, registering resources, migrating PostgreSQL schemas, deploying, or rolling back with `chik`.
Reference documentation:
- Deployments guide: `https://chickinfry.dev/guides/deployments.md`
- Deployment security: `https://chickinfry.dev/guides/deployment-security.md`
- CLI deployment data: `https://chickinfry.dev/reference/cli-deployment-data.md`

## 1. Authentication and project linking

Check authentication state without touching credentials:

```sh
chik auth status
```

If the user is not signed in or the project is not linked, ask the user to run these commands in their own terminal:

```sh
chik auth login
chik link
```

To inspect local vs. remote settings without writing anything:

```sh
chik status
chik diff
```

## 2. Database migrations (preview first)

Migrations inspect the registered database. If the project has no registered database yet, register a development database first (the user runs this in their own terminal):

```sh
chik add database
```

Before applying any schema change, preview and save the migration plan:

```sh
chik database migrate --dry-run
```

Review the generated plan with the user (especially any destructive table/column changes). Apply only after explicit user approval:

```sh
chik database migrate --saved-plan
```

## 3. Deployments (preview first)

Always preview merged settings, migration plans, and target diffs before deploying:

```sh
CHIK_AGENT=codex chik deploy --dry-run
```

Replace `codex` with your agent name (or omit `CHIK_AGENT` if your environment already sets `CLAUDECODE=1`, `CODEX_THREAD_ID`, `CURSOR_AGENT`, `GEMINI_CLI=1`, or `AI_AGENT`). Set `DO_NOT_TRACK=1` to omit agent metadata from deployment audit records.

Summarize the target and every planned change for the user, and wait for explicit approval before applying. Pass the same `CHIK_AGENT` marker on the apply command so the deployment audit record identifies the agent run; `DO_NOT_TRACK=1` is read again at apply time:

```sh
CHIK_AGENT=codex chik deploy --saved-plan
```

Check the active release status after deployment:

```sh
chik deploy status
```

## 4. Safe rollback

`chik deploy rollback [release-id] [flags]` accepts an optional target release ID (check release details with `chik deploy status`). Preview the rollback plan first, confirm the target release and plan with the user, then apply the saved plan with the same arguments:

```sh
chik deploy rollback [release-id] --dry-run
```

After the user approves the previewed plan:

```sh
chik deploy rollback [release-id] --saved-plan
```

## Rules

- Never ask for or enter the user's passwords, tokens, or database connection strings.
- Never run `chik deploy`, `chik deploy --saved-plan`, `chik database migrate --saved-plan`, or `chik deploy rollback --saved-plan` without first running `--dry-run` and receiving explicit user approval.
- Never replace `chik` commands with direct cloud provider CLI calls, raw SQL against production databases, or dashboard workarounds.
