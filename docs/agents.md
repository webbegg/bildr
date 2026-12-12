# Editing through HTTP or MCP

The editor's operations are plain actions. Each one is a typed function with a schema, and the UI, HTTP and MCP all call the same ones, so an agent can do anything the editor can.

- HTTP: `POST /__bildr/api/actions/<name>` with a JSON body. Send the session token in the `x-bildr-token` header (or use the editor's cookie). `GET /__bildr/api/actions` lists them.
- MCP: `/__bildr/mcp`, with the same header (the cookie alone is not enough there). For example, `claude mcp add --transport http bildr http://localhost:3000/__bildr/mcp --header "x-bildr-token: <token>"`.
- Events: `/__bildr/api/events` streams changes, so an open editor shows an agent's edit within a moment.

The token is the one in the editor link that `nuxt dev` prints (`/__bildr?token=…`). The API
only answers loopback clients with a loopback `Host` header, and refuses cross-origin writes.

`model_get` returns the loaded model and its problems, `model_file_put` writes a model file, and the node, page, component, layout, theme, entity and data-source actions edit it in a validated way. Every edit is one undo step.

## The actions behind App behaviour

The steps in [Using the editor: App behaviour](editor.md#app-behaviour) map to these actions: `state_create`, `state_update`, `state_rename` and `state_delete` for State; `node_interaction_add`, `node_interaction_update` and `node_interaction_remove` for a node's interactions; `page_use_add` and `page_use_remove`, which also take a `state`, for a page's use of a State; `page_computed_set` and `page_computed_remove` for the condition behind a List.

The data actions (`datasource_*`, `entity_*`, `entity_field_*`, `api_*`) are described in
[data-sources.md](data-sources.md).
