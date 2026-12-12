# Releasing

This is the maintainer's release process, kept here for reference.

`@bildr/codegen`, `@bildr/editor`, `@bildr/nuxt` and `create-bildr` are released together, from the maintainer's machine:

```bash
npm login                         # once
pnpm release patch --dry-run      # the whole gate, then packs the tarballs to a temp dir; commits and publishes nothing
pnpm release patch                # or minor, major, or an explicit x.y.z
```

`pnpm release` needs a clean `main` that matches `origin/main`. It sets the new version in every `packages/*/package.json` (the private `editor-core` too), then runs the CI gate: install, build, lint, typecheck and tests. Only then does it commit `release: v<version>`, tag it, publish to npm (npm asks for your 2FA code) and push `main` and the tag together. A failed check reverts the version bump; a failed publish leaves the commit and tag local and prints how to finish or undo.

[`.github/workflows/release.yml`](../.github/workflows/release.yml) runs the same gate on a pushed `v*` tag, checks that the tag matches every package version, and then publishes the packages with `pnpm -r --filter './packages/**' publish`.

To look at a package before releasing it: `pnpm --filter <package> pack`, then list the tarball.
