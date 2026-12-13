# Roadmap

Where bildr is going, up to 1.0.0. Each version links to its GitHub milestone, which lists the
deliverables and when the version counts as done. The current release is 0.4.1.

## What 1.0 means

A stable, documented project format and agent API with a guaranteed upgrade path:

- the `.bildr/` model format, published as a JSON Schema;
- the action catalog over HTTP and MCP, and its events;
- the shape of the generated code, upgraded by bildr from any earlier version;
- the public exports of the packages, the `@bildr/nuxt` options and the `create-bildr` flags.

Not in 1.0: hosting. The editor stays a local development tool under `nuxt dev`.

## Versions

| Version | Theme |
|---|---|
| [0.5.0](https://github.com/webbegg/bildr/milestone/1) | **Release hygiene.** One publish path, a CHANGELOG and GitHub releases, migration notes, peer dependencies |
| [0.6.0](https://github.com/webbegg/bildr/milestone/2) | **Public surface.** Which exports are public, a reference for the action and MCP catalog, a JSON Schema for `.bildr/`, contract tests |
| [0.7.0](https://github.com/webbegg/bildr/milestone/3) | **Test breadth.** The editor browser suites, packed installs, macOS and the minimum Node version in CI |
| [1.0.0](https://github.com/webbegg/bildr/milestone/4) | **Stable.** 1.0 generator and schema versions, upgrades tested from older projects, a security review, a release candidate |

The roadmap changes as the project does; the milestones are the source of truth for what is in
each version.
