<div align="center">

# bildr

**A visual app builder for Nuxt 4, where an agent can do everything the editor does.**

A bildr project is a normal Nuxt 4 app plus a `.bildr/` folder of JSON files that describe its
data, pages, components, layouts and theme. The editor runs inside the app's own `nuxt dev`,
and it and your coding agents edit those files through one set of actions, over HTTP or MCP.
bildr regenerates clean-architecture Nuxt code from them, and a built app never includes bildr.

[![ci](https://github.com/webbegg/bildr/actions/workflows/ci.yml/badge.svg)](https://github.com/webbegg/bildr/actions/workflows/ci.yml)
![Node 22.18+](https://img.shields.io/badge/node-22.18%2B-green)
![Nuxt 4](https://img.shields.io/badge/nuxt-4-00DC82)
![platform: Linux | macOS](https://img.shields.io/badge/platform-Linux%20%7C%20macOS-lightgrey)
![status: pre-1.0](https://img.shields.io/badge/status-pre--1.0-yellow)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

<img alt="The bildr editor's Canvas workspace: a blog home page on the desktop breakpoint with a card selected, and the properties panel on the right showing its layout, spacing, fill, border, shadow, radius and typography, set with theme tokens as overrides for that breakpoint" src="docs/images/bildr-canvas-style-dark.png" width="800">

</div>

> [!NOTE]
> bildr is young and moves fast. The packages are at 0.4 on npm, and the model and the
> generated code can still change between versions. Each project records the generator that
> wrote it, and [MIGRATING.md](MIGRATING.md) says what changes when you upgrade.

> [!WARNING]
> The editor API (`/__bildr`) writes your project's files. It only answers loopback clients that
> hold the session token from the dev server log, but it is meant for local development only:
> do not expose `nuxt dev` on a network.

## Why use bildr

- **The editor and agents share one API.** Every editor operation is a typed action with a
  schema. The UI, HTTP and MCP call the same actions, so an agent can do anything the editor
  can, and an open editor shows an agent's edit within a moment.
- **The output is a plain Nuxt app.** bildr generates clean-architecture code per module, as
  Nuxt layers under `layers/`, on Nuxt 4 and Nuxt UI. `@bildr/nuxt` registers nothing for
  `nuxt build`, so the built app builds and runs the same without it.
- **The model is JSON in your repository.** `.bildr/` is the source of truth: validated files
  you can diff and review. Every edit is one undo step.
- **It runs in your own `nuxt dev`.** No hosted service. Edits are live in the running app next
  to the editor.
- **Data from where it lives.** An app database (sqlite, with Drizzle, libSQL and migrations),
  REST sources, in-memory sources, and API sources with queries, actions and models. Secrets
  are env vars only, never values in the model.
- **Your code stays yours.** The root `app/`, `nuxt.config.ts` and `package.json` are yours.
  Edit a generated file and it detaches from the editor, which reports it as drift.

## A tour

| | |
| --- | --- |
| <img alt="The Canvas workspace with a Text element selected and the variable picker open in its properties panel, listing the queries, store, computed values and API sources the page reads" src="docs/images/bildr-canvas-text-dark.png"> **Content binding**: any text or property can read a query, store, computed value or API field from the page | <img alt="The Canvas workspace with a List selected: layers on the left, the live page in the middle, and the properties panel with its query bindings on the right" src="docs/images/bildr-canvas-dark.png"> **Data binding**: a list reads a query picked by a condition, with sorting, filtering and a limit |
| <img alt="The Data workspace with the quotes REST connection: base URL, bearer auth read from an environment variable, and a tested list endpoint" src="docs/images/bildr-api-connection-dark.png"> **API connection**: a REST source with its base URL, auth from env vars and a live test of each endpoint | <img alt="The mapping dialog of the quotes list endpoint, with the response fields mapped to a model and a live preview of the result" src="docs/images/bildr-api-endpoint-dark.png"> **API mapping**: map an endpoint's response to a model, with a live preview of the result |
| <img alt="The Data workspace: a Post collection with its live rows, queries, actions and state" src="docs/images/bildr-data-dark.png"> **Data**: collections with their live rows, plus the queries, actions and state that pages bind to | <img alt="The Code screen showing the Vue page generated from a model file" src="docs/images/bildr-code-dark.png"> **Code**: the Nuxt code bildr generates from each model file |

The images are the editor on the golden blog project that `pnpm e2e:module` boots
([`fixtures/codegen/blog`](fixtures/codegen/blog)), with four posts added and the About card styled in the editor. The `quotes`
connection reads the public [dummyjson](https://dummyjson.com) API.

## Quick start

You need Node 22.18 or newer and pnpm.

```bash
pnpm create bildr my-app
cd my-app
pnpm install
pnpm dev          # nuxt dev
```

`nuxt dev` prints the editor link, `/__bildr?token=…`. Open it: the token becomes an HttpOnly
cookie for that session, and a new `nuxt dev` mints a new token. The app itself runs at
<http://localhost:3000/>, next to the editor.

`create-bildr` takes `--name`, `--module`, `--database sqlite|none` and `--bildr <spec>` (see
[packages/create-bildr](packages/create-bildr/README.md)).

To build bildr itself from source:

```bash
git clone https://github.com/webbegg/bildr
cd bildr
pnpm install
pnpm build:editor      # packages/editor/dist, which @bildr/nuxt serves
pnpm build:packages    # each package's build: tsc to dist/, vite for the editor
```

## How it works

### What a project holds

```text
.bildr/
  bildr.json, theme.json, manifest.json
  datasources/        # sqlite, rest, memory or api sources
  layouts/
  modules/<module>/   # module.json, entities/, repositories/, queries/, actions/,
                      # state/, components/, pages/, fixtures/
layers/<module>/      # generated Nuxt layer: pages, components, server code
layers/core/          # generated shared kernel, theme and app shell
```

`.bildr/` is the source of truth. Files under `layers/` that bildr generated carry a header and
are rewritten on every change; edit one and it detaches from the editor, which reports it as
drift. The root `app/` folder and `nuxt.config.ts` are yours.

### The editor

The editor is a Vue and Nuxt UI single-page app that `@bildr/nuxt` serves at `/__bildr` while
`nuxt dev` runs. Its menu has **Canvas** (pages, components and layouts on a canvas with device
frames, an inspector and the variant board), **Design system** (the theme and the design
library), **Data** (State,
APIs, and the advanced workspace of data sources, entities, repositories, all model files and
the pending database migration), **Code** (the generated files and which ones you changed),
**Checks** (lint, types, tests and build) and **Settings**. ⌘K opens quick actions.
[docs/editor.md](docs/editor.md) walks through each one, through building app behaviour, and
through connecting an API.

The editor only turns on for projects made from the starter kit; on any other project
`nuxt dev` logs why and leaves it off. `bildr: { enabled: false }` in `nuxt.config.ts` turns it
off without removing the module. When a model change needs a database migration, bildr writes
and applies it, and waits for your confirmation when the migration would drop data.

### Agents

- HTTP: `POST /__bildr/api/actions/<name>` with a JSON body and the session token in the
  `x-bildr-token` header.
- MCP: `/__bildr/mcp`, with the same header. For example,
  `claude mcp add --transport http bildr http://localhost:3000/__bildr/mcp --header "x-bildr-token: <token>"`.
- Events: `/__bildr/api/events` streams changes.

`model_get` returns the loaded model and its problems, `model_file_put` writes a model file, and
the node, page, component, layout, theme, entity and data-source actions edit it in a validated
way. [docs/agents.md](docs/agents.md) has more.

## What's inside

This repository is a pnpm workspace; the root is not an app.

| Path | What it is |
| --- | --- |
| [`packages/codegen`](packages/codegen) | `@bildr/codegen`: the `.bildr/` model, the editing operations, the generator and the starter kit. Pure TypeScript. |
| [`packages/editor`](packages/editor) | `@bildr/editor`: the editor SPA and its canvas. Built to `packages/editor/dist`. |
| [`packages/editor-core`](packages/editor-core) | The editor's format-independent logic: geometry, handles, style fields, colour. Workspace only. |
| [`packages/nuxt`](packages/nuxt) | `@bildr/nuxt`: the dev-only Nuxt module that serves the editor and the actions. |
| [`packages/create-bildr`](packages/create-bildr) | `create-bildr`: the `pnpm create bildr` scaffolder. |
| [`fixtures/codegen`](fixtures/codegen) | The golden generated apps, outside the workspace: `blog`, a standalone pnpm project, and `api-only`, its model and README only. |
| [`e2e`](e2e) | The browser suites. |
| [`scripts`](scripts) | The release script, and the scripts that regenerate the golden fixtures, the starter's embedded core files and the palette table. |

`pnpm palettes` regenerates the Tailwind palette table in
`packages/codegen/src/design/palettes.ts` after a Tailwind update.

## Testing

```bash
pnpm test         # vitest: packages/*/test and scripts/test (the editor package runs in happy-dom)
pnpm lint
pnpm typecheck    # every package
pnpm e2e:module
pnpm e2e:generated                   # create, model, build, boot and smoke a generated app
pnpm e2e:generated --packed          # the same from the packed npm tarballs (real install)
pnpm e2e:generated --database none   # the same for an API-only project, against a stub REST source
```

The golden fixture is a standalone pnpm project. Install it once
(`pnpm --dir fixtures/codegen/blog install`): the migration tests use its drizzle-kit.

### Browser tests

`e2e/` holds the browser suites. They add no dependency: they load a `playwright-core` and a
Chromium that are already on your machine.

| Variable | Default |
| --- | --- |
| `PLAYWRIGHT_CORE` | `~/.t3/runtime/versions/0.1.6/node_modules/playwright-core/index.mjs` |
| `CHROMIUM` | `~/.cache/ms-playwright/chromium-1194/chrome-linux/chrome` |
| `E2E_TMP` | the OS temp dir (where the suites create their projects) |

If either binary is missing, the suite stops and names the variable to set.

- `pnpm e2e:module` drives the editor at `/__bildr`. It boots one project (create-bildr, the
  golden blog model, `nuxt dev` on a free port), runs each script in `e2e/module/` against it
  and prints PASS and FAIL counts per script. Name scripts to run some of them:
  `pnpm e2e:module shell visual-editor`. `node e2e/module/serve.mjs` keeps that project
  running, and prints the `E2E_MODULE_URL` and `E2E_MODULE_DIR` lines a single script takes
  (`node e2e/module/shell.mjs`).
- `pnpm e2e:generated` creates a project, models it through the editor's actions, builds and
  boots the generated app, and smoke-tests list, detail and create in a browser. It also takes
  `--install` (a real install), `--packed` (the packed npm tarballs) and `--database none`.

`e2e/module/parity-index.md` is a historical note: the differences accepted when the module
editor was compared with the hosted editor it replaced.

## Status and platforms

- **Pre-1.0.** `@bildr/codegen`, `@bildr/editor`, `@bildr/nuxt` and `create-bildr` are
  released together on npm. A project's `.bildr/bildr.json` records its `generatorVersion`,
  and a newer bildr does not regenerate it until you upgrade it ([MIGRATING.md](MIGRATING.md)).
  The path to 1.0 is in [ROADMAP.md](ROADMAP.md).
- **Local development only.** The editor and its API exist only under `nuxt dev`, for
  loopback clients with the session token.
- **Platforms.** The packages need Node 22.18 or newer. CI runs the checks and the generated
  app's browser test on Ubuntu with Node 24. Nothing is tested on Windows.

## Documentation

- [docs/editor.md](docs/editor.md): the editor's screens, building app behaviour, connecting an API
- [docs/agents.md](docs/agents.md): editing a project through HTTP or MCP
- [docs/data-sources.md](docs/data-sources.md): projects with or without a database, and REST, memory and API sources
- [MIGRATING.md](MIGRATING.md): upgrading a project to a newer generator
- [packages/create-bildr/README.md](packages/create-bildr/README.md): the scaffolder's options
- [packages/editor-core/README.md](packages/editor-core/README.md): the editor core's modules and rules
- [docs/releasing.md](docs/releasing.md): how the packages are released

## Contributing

bildr is a personal project. Issues are welcome: bug reports, feature requests and questions.
Pull requests from outside are not accepted (only collaborators can open them), so if you have
a fix in mind, describe it in an issue. [CONTRIBUTING.md](CONTRIBUTING.md) says how to file a
good one. Security reports go through [SECURITY.md](SECURITY.md), not public issues.

## License

[MIT](LICENSE). The license also carries the copyright of Nuxt UI Templates, whose MIT-licensed
work part of bildr builds on.

## Acknowledgements

bildr generates apps on [Nuxt](https://nuxt.com), [Vue](https://vuejs.org) and
[Nuxt UI](https://ui.nuxt.com), with [Tailwind CSS](https://tailwindcss.com),
[TanStack DB](https://tanstack.com/db) and, for the app database,
[Drizzle ORM](https://orm.drizzle.team) and [libSQL](https://github.com/tursodatabase/libsql).
The editor is built with [Vite](https://vite.dev), Nuxt UI, [Lucide](https://lucide.dev) icons
and the [Inter](https://rsms.me/inter/) typeface. Models are validated with
[Zod](https://zod.dev), and agents connect through the
[Model Context Protocol TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk).
