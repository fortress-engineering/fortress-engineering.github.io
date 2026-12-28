# Agent navigation

## Repository purpose

This repository owns the canonical public website, user documentation,
standard reference, rule catalog, adoption and learning material, and upgrade
guides for Fortress.

It does not own normative Fortress product meaning, standard source,
implementation architecture, schemas, conformance meaning, certification
evidence, or core project governance. Those belong to
[`fortress`](https://github.com/fortress-engineering/fortress). Organization
community defaults belong to
[`fortress-engineering/.github`](https://github.com/fortress-engineering/.github).

## Authority

- Start with [README.md](README.md) for identity, status, branch policy, and
  repository boundaries.
- Follow [docs/CONTENT_CHARTER.md](docs/CONTENT_CHARTER.md) for content classes,
  source authority, and publication discipline.
- Treat normative source in `fortress` as authoritative over website
  projections. Do not infer stable features, releases, compatibility,
  certification, install commands, or deployment state from plans.
- Generated or adapted public content must name its authoritative source and
  must not silently redefine it.

## Working safely

Inspect the remote, branch, status, recent history, and untracked files before
editing. Work directly on `main`, preserve unrelated work, never rewrite
published history, and validate each coherent change before committing and
pushing it.

Keep the static site and GitHub Actions publication described in README.md.
Do not select a new framework, hosting provider, deployment architecture, analytics
service, authentication system, or design system without explicit authority.
Do not fabricate a logo asset. Do not add a license without owner approval. Add
only scaffolding with immediate content or an authorized near-term purpose.
