# qontinui wrappers registry

The canonical index of installable `@qontinui` wrappers, consumed by the
[qontinui-runner](https://github.com/qontinui/qontinui-runner) **Browse** tab.

A wrapper is a small Node package that exposes typed actions (with
parameter schemas) to the runner. The runner spawns each installed
wrapper as a subprocess and routes workflow steps and agent tool calls
through it. Think of wrappers as MCP servers for the runner — but typed,
versioned, and discoverable.

## What lives here

```
registry.json                          # the index — one entry per wrapper
schemas/wrapper-entry.schema.json      # JSON Schema for a single entry
validator/validate.mjs                 # CI lint for registry.json
.github/PULL_REQUEST_TEMPLATE.md       # checklist for new submissions
.github/workflows/validate.yml         # runs validator on PRs
```

The runner fetches `registry.json` from `main` once every 24 hours,
caches it locally, and renders the entries in the **Wrappers → Browse**
tab.

## Submitting a wrapper

Outside pull requests are not accepted at present (see [CONTRIBUTING.md](CONTRIBUTING.md)). The steps below are the ones that apply if outside contributions open.

1. Publish your wrapper to npm under a stable scope.
2. Make sure your package's `package.json` declares a `qontinui.wrapper`
   manifest field — see the
   [wrapper authoring guide](https://github.com/qontinui/qontinui-wrappers#authoring)
   for the exact shape.
3. Fork this repo, add one entry to `registry.json` matching the
   [schema](schemas/wrapper-entry.schema.json), and open a PR.
4. Sign the CLA as [CLA.md](CLA.md) §7 describes, if you have not signed it already; [CONTRIBUTING.md](CONTRIBUTING.md) sets out the contribution terms, and [CLA.md](CLA.md) is the agreement itself.
5. The PR template walks through the checklist (LICENSE, README, no
   `postinstall`, etc.). Maintainers review and merge.

A new entry typically appears in users' Browse tabs within 24 hours of
merge.

## Entry shape (quick reference)

```json
{
  "id": "my-wrapper",
  "package": "@your-scope/wrapper-my-wrapper",
  "version": ">=0.1.0",
  "displayName": "My Wrapper",
  "description": "One-line description shown in Browse",
  "categories": ["productivity"],
  "transport": "api",
  "author": { "name": "you", "url": "https://github.com/you" },
  "repo": "https://github.com/you/wrapper-my-wrapper",
  "license": "MIT"
}
```

Required fields: `id`, `package`, `version`, `displayName`, `description`,
`categories`, `transport`, `author`, `repo`, `license`.

Optional: `verified` (defaults to `false`).

`id` must be lowercase kebab-case (`^[a-z0-9][a-z0-9-]*[a-z0-9]$`).

`transport` is one of `api`, `headless`, `headed`, `live`. Today the
runner only enables `api`; the other three are reserved for forward
compatibility.

## Verification policy

The `verified: true` flag means the qontinui maintainers have audited
the wrapper's source and behavior. The runner shows a verified badge in
the Browse tab.

Everything without the flag is unverified: it passed the review of the change that added it (LICENSE present, no `postinstall`, README documents the action list, declared transport works in our smoke test), but the maintainers haven't deeply audited the code. Treat unverified wrappers the way you'd treat any npm dependency: read the source, check the issues, install with eyes open.

To request the verified badge for a listed wrapper, open an issue in this repo naming the entry's `id`.

## Validating locally

```bash
cd validator
npm install
node validate.mjs
```

The same script runs in CI via `.github/workflows/validate.yml`, on pull
requests that touch `registry.json`, `schemas/**`, `validator/**` or the
workflow file itself.

## Schema versioning

`registry.json` carries a `manifestVersion` field. We're at version `1`.
Backwards-incompatible changes to the entry shape will bump this; the
runner refuses to load registries with a `manifestVersion` newer than it
understands, so old runners stay safe.

## License

The contents of this repo (the index, schema, and tooling) are licensed under the GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later). See [LICENSE](LICENSE) for full terms.
Individual wrappers carry their own licenses — see each entry's `license`
field and the wrapper's repo.

## Links

- Runner: https://github.com/qontinui/qontinui-runner
- Wrapper framework + reference wrappers: https://github.com/qontinui/qontinui-wrappers
- Issues with this registry: file in this repo
- Issues with a specific wrapper: file in the wrapper's repo
