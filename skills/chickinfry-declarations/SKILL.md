---
name: chickinfry-declarations
description: Author, format, and validate Chickinfry .chik declarations (project.chik, schema.chik, api.chik, auth.chik, clients.chik). Use when defining database tables, service operations, types, authentication, or client SDK targets in a Chickinfry project.
license: Apache-2.0
compatibility: Requires the chik CLI.
metadata:
  author: Chickinfry
  version: "0.1.0"
---

# Chickinfry Declarations (`.chik`)

Use this skill when writing or editing declarations in `chik/*.chik`.
Reference documentation:
- `.chik` language guide: `https://chickinfry.dev/guides/chik-language.md`
- `.chik` language reference: `https://chickinfry.dev/reference/chik-language.md`

## Standard declaration files

- `chik/project.chik` — Project name, server language (`"typescript"`), and client SDK targets (`["go", "typescript"]`).
- `chik/schema.chik` — PostgreSQL database profile, tables, columns, defaults, and primary keys.
- `chik/api.chik` — Shared types and service operations with typed inputs and outputs.
- `chik/auth.chik` — Authentication methods (add via `chik add auth`).
- `chik/clients.chik` — Named web client applications (add via `chik add client --template react --name web`).

## Verified starter declarations

### `chik/project.chik`

```chik
project {
  name: "my-app"
  server: "typescript"
  clients: ["go", "typescript"]
}
```

### `chik/schema.chik`

```chik
database {
  profile: "postgresql"
  tables {
    todos {
      columns {
        id: { type: id, default: { kind: uuid } }
        title: { type: string }
      }
      primary_key: ["id"]
    }
  }
}
```

### `chik/api.chik`

```chik
types {
  Todo = { id: id, title: string }
}
services {
  todos {
    operations {
      create(title: string) -> { id: id, title: string }
      list() -> { rows: Todo[] }
    }
  }
}
```

## Validation and generation loop

After every declaration edit, run:

```sh
chik check
chik fmt
chik generate
```

If `chik check` reports an error number, inspect its full explanation:

```sh
chik explain <number>
```

## Rules

- Keep all contract changes in `chik/*.chik`; never edit `server/generated/` or `client/generated/`.
- Never mix `.chik` and `.yml` declaration files in the same project.
- Never place secrets, credentials, or database connection URLs inside `chik/*.chik`.
- Keep `.chik` files canonically formatted with `chik fmt` (2-space indentation, no semicolons).
