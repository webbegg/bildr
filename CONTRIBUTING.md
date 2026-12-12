# Contributing to bildr

bildr is a personal project. Issues are welcome; pull requests from outside are not accepted
(the repository only lets collaborators open them). If you have a fix in mind, describe it in an
issue, with the code if it helps, and it can land from there.

## Filing an issue

- **A bug?** Use the bug report form. Include the smallest steps that show it, the bildr
  version (`pnpm list @bildr/nuxt` in your project, or the commit from
  `git rev-parse --short HEAD` if you built bildr from source), your Node version and your
  platform. The `nuxt dev` log, the problems the editor's Model screen lists, and the failing
  check in Health say more than a description. Leave the session token out of anything you
  paste.
- **A screen, control, data source or action you need?** Use the feature request form, and say
  what you are building and where bildr gets in the way.
- **A bug in Nuxt or Nuxt UI itself?** If it reproduces in a plain Nuxt app without bildr,
  report it to [Nuxt](https://github.com/nuxt/nuxt/issues) or
  [Nuxt UI](https://github.com/nuxt/ui/issues).
- **A security problem?** Never in a public issue: see [SECURITY.md](SECURITY.md).

## Building it locally

You need Node 22.18 or newer and pnpm (the version is pinned in `package.json`'s
`packageManager`).

```bash
pnpm install
pnpm build:editor                              # packages/editor/dist, which @bildr/nuxt serves
pnpm --dir fixtures/codegen/blog install       # once: the migration tests use its drizzle-kit
```

The checks CI runs on every push:

```bash
pnpm lint
pnpm typecheck
pnpm test
pnpm --dir fixtures/codegen/blog run typecheck
pnpm --dir fixtures/codegen/blog run lint
pnpm --dir fixtures/codegen/blog run test
pnpm --dir fixtures/codegen/blog run build
pnpm e2e:generated --install                   # needs playwright-core and Chromium, see the README
```

The browser suites (`pnpm e2e:module`, `pnpm e2e:generated`) and the variables they read are
described in the README's [Testing](README.md#testing) section.

After a deliberate change to the generated output, `node scripts/regenerate-fixture.ts [blog|api-only]`
rewrites a golden fixture from its model; review the fixture diff and commit it with the
generator change.

## License

bildr is [MIT](LICENSE) licensed.
