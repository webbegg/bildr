# Using the editor

The editor runs at `/__bildr` inside your app's own `nuxt dev`. `nuxt dev` prints the link,
`/__bildr?token=…`; open it and the token becomes an HttpOnly cookie for that session. A new
`nuxt dev` mints a new token.

## The screens

The editor is a Vue and Nuxt UI single-page app (`@bildr/editor`) that `@bildr/nuxt` serves while `nuxt dev` runs. The top bar's menu:

- **Canvas**: pages, layers, components and layouts on a canvas with device frames and an inspector for props and styles; a component shows its variants on the variant board. Edits are live in the running app.
- **Design system**: the theme and the design library.
- **Data**: the simple section for State (page and app state) and APIs (remote sources with a base URL, queries, actions and models). **Advanced data** (`/data/advanced`) keeps the full workspace: data sources, entities and their fields, repositories and their endpoints, State, the rows the app reads (read-only there), **All model files** (the `.bildr/` files as they are, with their validation problems) and, when the project has a database, the pending **Migrations**.
- **Code**: the generated files and which ones you changed.
- **Checks**: the project's checks (lint, types, tests, build) and their results.
- **Settings**: the project's settings.

Undo and redo (Ctrl/Cmd+Z, Shift+Ctrl/Cmd+Z) work on every edit. Cmd+K opens the quick actions.

## App behaviour

What the app remembers, what a control does and which list a page shows are set in the editor, not only in JSON. The drafts toggle of the blog (a "Show drafts" checkbox that switches a list between the featured posts and all of them) is built in five steps:

1. **Define State.** In Data, the State section (after Actions) has a "+". Name the State and choose how long it keeps its values: "Forgotten on reload", "Kept for this tab" or "Kept in this browser". Its Fields tab sets each field's name, type, default and whether it is required, and Save writes them. Used in lists the pages that read or set it. A State that is used can't be deleted, and a field that is used can't be renamed.
2. **Give a control steps.** Select a button, a checkbox or a form (on a page, layout or component) and open Interactions in the inspector. "+" adds an event: Click, Change, Submit, Mouse enter or Mouse leave. Appear is shown as not generated yet. Add steps to it: Set state, Run action, Go to page or Show message. Set state and Run action are page-only, because State and actions belong to a page: on a layout or component you can add Go to page and Show message. A Run action step gives the action its input (the values of the form around the control, or its one parameter); an action that takes no input runs with nothing to choose. A Set state step sets a field to the control's value, to a fixed value or to the opposite of its current value. The value picker offers only what is in scope.
3. **Bind a prop to a State field.** The dot beside a prop opens the binding menu, which lists State fields. Picking one binds the prop and adds the State to the page's uses; unbinding it takes the State off the page again when nothing else on the page reads or sets it. A State in the page's "Data this page uses" list has an × too: the module refuses it while the page still reads the State.
4. **Make a List depend on a condition.** Select the List and set Items to "Depends on a condition": If a State's Toggle field is on (or off), Then one query, Otherwise another. A State with no Toggle field has nothing to depend on: add one in Data. The page keeps this as a computed value, and editing the source edits it.
5. **Preview it.** Turn on Interact in the Design toolbar. The canvas holds each State field's default and applies Set state when you click, so the toggle switches the list. Reset state puts the values back. They are also dropped when preview ends or the editor reloads, and a field's value starts again at its new default when you change that default in Data.

The actions behind these steps are listed in [agents.md](agents.md#the-actions-behind-app-behaviour).

## Connect an API

1. **Add the API.** In Data, the APIs section has a "+". Give it a name and a base URL, choose where it runs ("On the server (can use a secret key)" or "In the visitor's browser (no secret key)") and how it signs in. The secret is never typed into the editor: the panel names the env var to set in `.env` and says whether it is set.
2. **Add a query.** In the API's Queries, "+" opens the query editor: its path (`/products/:id` suggests the `id` parameter) and its query parameters. Try it calls the API and shows the answer; Use this answer adds the models it proposes and fills in the result. Save keeps the query.
3. **Add an action.** Actions work the same way, with a method and a body model (from a model or a pasted sample). Try it asks before it sends a real write.
4. **Show it on a page.** Select a List in Design and pick the query in Items ("<API> · <query>"). A route parameter of the same name fills its parameter; others ask for a value or a State field. The canvas shows sample rows; the app shows the real answer, with loading, error and empty states. The query's row in Data then says where it is used.

How API sources, REST sources, memory sources and the app database are generated is in
[data-sources.md](data-sources.md).
