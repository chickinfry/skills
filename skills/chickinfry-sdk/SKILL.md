---
name: chickinfry-sdk
description: Implement generated Chickinfry TypeScript server services and consume generated TypeScript and Go client SDKs and web clients. Use when writing service handlers in server/src/, querying PostgreSQL via ctx.db, or calling generated SDK methods.
license: Apache-2.0
compatibility: Requires the chik CLI, Node.js, and Go (for Go client SDKs).
metadata:
  author: Chickinfry
  version: "0.1.0"
---

# Chickinfry Server Services and Client SDKs

Use this skill when implementing server service handlers or calling generated Chickinfry SDKs in TypeScript or Go.
Reference documentation:
- First app tutorial: `https://chickinfry.dev/tutorials/first-app.md`
- TypeScript SDK bundle: `https://chickinfry.dev/llms/typescript.txt`
- Go SDK bundle: `https://chickinfry.dev/llms/go.txt`

## Server service implementation (`server/src/<service>.ts`)

After running `chik generate`, implement each declared service in `server/src/<service>.ts` using the generated types and typed ORM (`ctx.db.<table>`):

```ts
import type * as chik from "../generated/services/todos.js";

export class TodosService implements chik.TodosService {
  async create(ctx: chik.Context, input: chik.TodosCreateInput): Promise<chik.TodosCreateOutput> {
    const { id, title } = await ctx.db.todos.insert({ title: input.title });
    return { id, title };
  }

  async list(ctx: chik.Context, _input: chik.TodosListInput): Promise<chik.TodosListOutput> {
    const rows = await ctx.db.todos.findMany({ orderBy: (todo) => todo.title.asc() });
    return { rows };
  }
}
```

Install the PostgreSQL driver in the server workspace when using a PostgreSQL database:

```sh
npm install
npm install pg@8.23.1 --workspace server
```

## TypeScript client SDK (`client/generated/typescript/`)

Create a typed client using `HttpTransport` and `createClient`:

```ts
import { HttpTransport } from "../generated/typescript/http.js";
import { createClient } from "../generated/typescript/client.js";

const sdk = createClient(new HttpTransport("http://127.0.0.1:PORT"));
const created = await sdk.todos.create({ title: "Review release checklist" });
const list = await sdk.todos.list({});
```

## Go client SDK (`client/generated/go/`)

Create a typed Go client using `NewHTTPTransport` and `CreateClient`:

```go
transport, err := client.NewHTTPTransport(endpoint)
if err != nil {
	return err
}
sdk := client.CreateClient(transport)
result, err := sdk.Todos.List(ctx, client.TodosListInput{})
```

Run `go mod tidy` after generating Go SDK updates.

## Adding a named web client

Scaffold a React web client wired to the generated TypeScript SDK:

```sh
chik add client --template react --name web
```

Then start the local server and client together:

```sh
chik dev
```

## Rules

- Implement business logic in `server/src/<service>.ts`; never edit `server/generated/` or `client/generated/`.
- Use the generated ORM (`ctx.db.<table>`) instead of hand-written SQL in service handlers.
- Regenerate with `chik generate` whenever `chik/*.chik` changes so server and client SDK types stay aligned.
