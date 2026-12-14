# Contributing

Thanks for your interest in contributing to qontinui. This document explains how to submit changes and what you're agreeing to when you do.

**Outside pull requests are not accepted at present.** Every change to this repository comes from a branch of this repository, pushed by the maintainer or the maintainer's automation, and a pull request from a fork will not be merged. The terms and steps below are the ones that apply if outside contributions open.

## License: AGPL-3.0-or-later

This project is licensed under the **GNU Affero General Public License v3 or later** (`AGPL-3.0-or-later`). The full text is in [`LICENSE`](LICENSE).

What this means for you as a contributor:

- Anyone can use, modify, and redistribute the code under the same AGPL terms.
- If you (or anyone else) runs a modified version of qontinui as a network service, the AGPL requires you to publish your modifications under AGPL too — this is the "network copyleft" provision and the reason this project chose AGPL.
- For typical self-hosting, internal use, forking, or contributing back, AGPL is no different from GPL in practice.

If your employer has policies about contributing to AGPL projects, please confirm with them before you submit a PR.

## Contributor License Agreement (CLA)

All non-trivial contributions require signing the qontinui CLA before they can be merged. The CLA grants Joshua Spinak (the project author) the right to relicense your contribution under any future license — this is the standard open-core pattern (Apache, Google, MongoDB, GitLab all use a similar CLA) and exists so the project can adapt its license posture in the future without re-litigating contributor consent.

The CLA does **not** transfer copyright. You retain copyright in your contributions; you grant a relicensing right.

**How to sign:** follow [`CLA.md`](CLA.md) §7 — a pull request that adds your name and the date to a `CONTRIBUTORS` file. There is no CLA bot. A signature applies across all qontinui repositories.

Trivial changes (typo fixes, single-line documentation tweaks) do not require a CLA, at the maintainer's discretion.

## Code style

This repository follows these conventions:

- Edit existing files in preference to creating new ones; keep changes scoped to the task.
- No comments unless the *why* is non-obvious. Don't narrate what well-named code already says.
- No backwards-compatibility shims unless explicitly requested.
- This repository is data, not a code package: `registry.json` is the index and `schemas/wrapper-entry.schema.json` is the JSON Schema each entry must match. The one local check is the validator, `validator/validate.mjs`: run `cd validator && npm install && node validate.mjs` (the README's Validating locally section lists the same commands). It checks the entries against the schema and also rejects duplicate `id`s and `package` values that do not look like npm package names. There is no formatter, linter, type-checker, test suite or pre-commit config here.
- On a pull request, the `validate` workflow (`.github/workflows/validate.yml`) runs that same validator, but only when the change touches `registry.json`, `schemas/**`, `validator/**` or the workflow file itself. The `qontinui CI` workflow (`.github/workflows/qontinui-ci.yml`) runs on every pull request but is a placeholder that checks nothing. No format, lint, type-check or test runs on a pull request automatically, so run the validator yourself before opening one.

## Submitting a change

1. Fork the repository and create a feature branch.
2. Make your change. There is no test suite to extend; the validator in step 3 is the check.
3. Run the local check (the registry validator) — the Code style section above names the command.
4. Open a pull request against `main`. Describe the *why* in the PR body, not the *what* — the diff already shows the *what*.
5. Sign the CLA as [`CLA.md`](CLA.md) §7 describes, if you have not signed it already.
6. A maintainer will review. Expect feedback; we keep the bar high because every change becomes part of the shipped product.

## Reporting bugs / requesting features

Open a GitHub issue. For security vulnerabilities, please email the maintainers directly rather than filing a public issue.

## Code of conduct

Be kind. Be specific. No harassment. Discussions stay on the technical merits.
