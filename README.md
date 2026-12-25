# workspace-fetch-patched-scoped-registry

## Feature exercised
A multi-importer pnpm workspace whose lockfile carries a
`patchedDependencies` entry (patch-hashed snapshot keys) and
workspace `link:` edges, plus a scoped-registry `.npmrc` with no
credentials. This is the lockfile-only state that `pnpm fetch
--filter` would consume.

## Provenance (unverified)
Pattern approved by the requester from a user-supplied release
notification, "pnpm 12.31". The notification text was NOT
independently verified against official pnpm release notes. The
probe pins pnpm 9.15.2 (lockfileVersion 9.0), not 12.31.

## Expected dependency tree
Importers: `.` (qa-patched-scoped-root), `packages/app`
(`@qa/app`), `packages/lib` (`@qa/lib`).

- root (dev): `is-positive@3.1.0`
- `@qa/app` -> `@qa/lib` (`workspace:*`, local `link:../lib`),
  `is-odd@3.0.1` (patched), `is-positive@3.1.0`
- `@qa/lib` -> `@trpc/server@10.45.2`, `is-odd@3.0.1` (patched)
- `is-odd@3.0.1` -> `is-number@6.0.0` (transitive)

Mend must report `is-odd` as `3.0.1` (no `(patch_hash=...)`
suffix), once, under both `@qa/app` and `@qa/lib`. Workspace
members are `source: local`. `@trpc/server` stays `registry`.

## Patched dependency
`package.json` `pnpm.patchedDependencies` maps `is-odd@3.0.1` to
`patches/is-odd@3.0.1.patch`. The patch only adds a new file
(`QA-PATCHED.md`), so it applies cleanly regardless of upstream
file contents. The lockfile `patchedDependencies.hash` is the
sha256 hex of the patch file; whether pnpm 9.15.2 uses exactly this
hash format in `(patch_hash=...)` is unverified.

The notification's `patchedDependencies.unused` prune mode has no
confirmed on-disk manifest key, so it is NOT encoded.

## Scoped registry
`.npmrc` sets `@trpc:registry=https://registry.npmjs.org/` and
contains no `_auth`, tokens, or secrets. The scoped registry
resolves to the default registry, so the lockfile records no
custom tarball URL.

## Not represented (unverified / no on-disk dependency form)
- `aqua:` and `gh-release:` mirror support: not configured; no
  on-disk dependency representation was confirmed.
- `pnpm permissions check`: a command, not a manifest or lockfile
  feature; not verified.
- Deprecation of `_auth`-inferred routes: avoided by shipping no
  `_auth`.
- `pnpm fetch --filter` is an install-time command; the probe only
  supplies the lockfile it would read.

## Known limitations
- `integrity` values in `pnpm-lock.yaml` are well-formed
  PLACEHOLDERS (no registry access was allowed). Regenerate with
  `pnpm install --lockfile-only` before a real install; the tree
  structure and versions are what the probe asserts.
- Versions of `is-odd`, `is-number`, `is-positive`,
  `@trpc/server` come from the author's knowledge, not a registry
  lookup.

## Mend config
Bucket A -- default-emit with `pnpm, node` pinned to
`9.15.2` and `20.11.1` in `.whitesource`
(`scanSettings.versioning`). No `whitesource.config` is shipped, so
`configMode` is `AUTO`. No additional dimensions.

Resolver notes (javascript.md section 6): `PnpmLockCollector`
reads `importers` and `packages`/`snapshots` for lockfile v9;
the `packages: ['packages/*']` glob in `pnpm-workspace.yaml` and
the root `packageManager: pnpm@9.15.2` mark the members as part of
the root workspace. The resolver file does not mention
`patchedDependencies`, patch-hash keys, or scoped-registry
`.npmrc`, so those aspects are exploratory, not regression-bound.
