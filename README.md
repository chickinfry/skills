# Chickinfry Agent Skills & Plugins

Official [Agent Skills](https://agentskills.io) and coding-agent plugin package for [Chickinfry](https://chickinfry.dev).

This repository teaches coding agents how to build, validate, generate, run, and deploy Chickinfry applications using the `chik` CLI, `chik/*.chik` declarations, and generated TypeScript and Go SDKs.

## Install

### Agent Skills CLI (works across Claude Code, Cursor, Codex, VS Code, and more)

```sh
npx skills add chickinfry/skills
```

To list available skills before installing:

```sh
npx skills add chickinfry/skills --list
```

### Universal Plugins CLI

```sh
npx plugins add chickinfry/skills
```

### Claude Code

```sh
claude plugin marketplace add chickinfry/skills
claude plugin install chickinfry@chickinfry
```

Or inside an active Claude Code session:

```text
/plugin marketplace add chickinfry/skills
/plugin install chickinfry@chickinfry
```

### Cursor

```sh
npx plugins add chickinfry/skills --target cursor
```

### Codex

```sh
codex plugin marketplace add chickinfry/skills
codex plugin add chickinfry@chickinfry
```

Or via the universal plugins CLI:

```sh
npx plugins add chickinfry/skills --target codex
```

### VS Code (GitHub Copilot)

```sh
npx plugins add chickinfry/skills --target vscode
```

Or add `"chickinfry/skills"` to `chat.plugins.marketplaces` in your VS Code settings.

## Included skills

| Skill | Purpose |
| --- | --- |
| `chickinfry-workflow` | End-to-end `chik` CLI workflow, safety rules, and machine-readable docs pointers |
| `chickinfry-declarations` | Authoring, formatting, and validating `chik/*.chik` declarations (`project.chik`, `schema.chik`, `api.chik`) |
| `chickinfry-deploy` | Linking projects, previewing and applying PostgreSQL migrations, deploying, and rolling back safely |
| `chickinfry-sdk` | Implementing `server/src/` services with `ctx.db` and consuming generated TypeScript and Go SDKs |

## Project-local skill

Every Chickinfry workspace also receives a project-specific `.agents/skills/chickinfry/SKILL.md` automatically when you run `chik init` or `chik generate`. The public skills in this repository use distinct names (`chickinfry-workflow`, `chickinfry-declarations`, `chickinfry-deploy`, `chickinfry-sdk`) so installing them inside a workspace never overwrites the generated project-local `chickinfry` skill.

## Documentation

- [Chickinfry Documentation](https://chickinfry.dev)
- [Build your first app](https://chickinfry.dev/tutorials/first-app/)
- [CLI reference](https://chickinfry.dev/reference/cli/chik/)
- [`llms.txt`](https://chickinfry.dev/llms.txt)

## License

[Apache-2.0](LICENSE)
