# Data sources, with or without a database

`pnpm create bildr <dir> --database sqlite|none` picks the app database of a new generated project (see [`packages/create-bildr`](../packages/create-bildr/README.md)).

- `sqlite` (default): a `main` sqlite data source, Drizzle and libSQL, migrations under `server/database/migrations`, applied when the server starts.
- `none`: an API-only project. Data comes from REST or memory data sources. There is no database code, dependency, drizzle config, migrate plugin or migrations folder, and the editor hides its Migrations screen. `model_get` and `migration_pending_get` return `database: false`.

Entities, repositories, queries, actions and pages are the same model either way. Only the repository adapter differs: Drizzle for a sqlite data source, `fetch` for a REST one, and the in-memory adapter for a `memory` one.

## Memory sources

A `memory` data source (`{ "kind": "memory", "env": {} }`, no settings) keeps its rows in the server process: one store per entity, seeded at boot from `.bildr/modules/<module>/fixtures/<entity>.json` and lost when the server stops. It needs no database and no API, so it suits prototypes and data the app owns but needn't keep. Its repositories have every operation and finders.

## The data actions

The editor's data actions (`datasource_*`, `entity_*`, `entity_field_*`) write these files. `entity_create` writes an entity with its repository, the queries `q_<plural>` and `q_<entity>_by_id`, the action `act_create_<entity>` and, for a memory source, its fixtures. `datasource_preview` and `repository_endpoint_test` GET a REST source's endpoints (under its base URL only, 10 s and 1 MB at most) and propose fields. `env_status` says which env vars the data sources need and whether each is set, never their values. Secrets are env vars only: you set them in `.env`.

## API sources

An `api` data source owns its operations: a `baseUrl`, `models` (fields, nested models, remote keys), `queries` (GET, path and query params, a `one` or `many` result with an `itemsPath`) and `actions` (POST, PUT, PATCH or DELETE with a body model). `runtime: "server"` calls it from the app's server (it may use a secret: `auth` bearer or header, read from `NUXT_APIS_<NAME>_*`); `runtime: "browser"` calls it from the visitor's browser with `runtimeConfig.public.apis.<name>.baseUrl` and no secret. Either way bildr generates it into `layers/apis/` in two layers: the domain (entities, the repository port, use-cases, errors) and the data side (DTOs, validations, mappers, the HTTP repository), plus `use<Api><Query>` composables. The `api_*` actions edit it; `api_try` runs a query (or, with `confirm`, an action) under the base URL and proposes models from the answer. A page uses a query through `uses.apis`, and its Lists and bindings read the answer like any query.

## REST repositories

A REST repository can list, get, create, update and delete. Each operation beyond `list` names its endpoint in `rest`, for example `"get": { "path": "/tasks/:id" }` or `"create": { "path": "/tasks" }`. The default methods are GET, POST, PUT and DELETE, and `method` overrides them. `fieldMap` maps fields both ways.

## Adding or removing the database later

Adding a sqlite data source later turns the database on: the next sync generates the database layer. Removing the last one removes the generated database files, except those you edited (they become orphaned). `package.json` belongs to you, so bildr never changes it after creation. When you add a database, also add `@libsql/client`, `drizzle-orm` and `drizzle-kit` (and the `db:generate` script). The generated project README lists them.
