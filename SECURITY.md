# Security

## Reporting a vulnerability

Please don't open a public issue. Report it privately through
[GitHub's private vulnerability reporting](https://github.com/webbegg/bildr/security/advisories/new),
with what you found, how to reproduce it, and what it lets an attacker do. You'll get a reply as
soon as possible, and credit in the fix if you want it.

## What matters most

bildr is pre-1.0 and only the latest release gets fixes. These are the boundaries we care about
most:

- **The editor API.** `/__bildr` writes the project's files, so it answers only loopback clients
  with a loopback `Host` header (against DNS rebinding), refuses cross-origin writes, and needs
  the per-session token from the dev server log, compared in constant time. The editor link
  turns the token into an HttpOnly, `SameSite=Strict` cookie scoped to `/__bildr`; MCP clients
  must send it as the `x-bildr-token` header. The token is kept in
  `.bildr/.cache/editor-session.json`, readable by the user only. A way to call an action
  without the token, from another machine, or from another origin is a vulnerability.
- **Dev only.** `@bildr/nuxt` registers nothing outside `nuxt dev`, so a built app never serves
  the editor or its actions. A build that does is a vulnerability.
- **File access.** The API writes and deletes only model files under `.bildr/`, and checks that
  each write resolves inside the project once symlinks are followed, so a committed symlink
  can't send a write, or the session token, elsewhere.
- **Secrets.** A data source's secret is an env var (from the environment or the project's
  `.env`), never a value in the model. Actions say whether a secret is set, never what it is;
  `api_try` masks it and leaves cookies and authorization headers out of what it returns. A
  browser-runtime API source gets no secret. Any path that shows a secret to the editor, an
  agent or the visitor's browser is a vulnerability.
- **Outbound requests.** `datasource_preview`, `repository_endpoint_test` and `api_try` call a
  data source only under its base URL, refuse redirects off it (and any redirect of a write),
  stop after 10 s or 1 MB, and send a write only with `confirm`.
- **Running project code.** Health runs the project's own lint, tests, typecheck and build, and
  migrations run the project's schema, each in a child Node process with a timeout. That is
  project code by design, as with `pnpm test`: open the editor only on projects you trust.
