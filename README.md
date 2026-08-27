# Fortress Engineering website

This repository is the canonical public website, documentation, standard
reference, rule catalog, adoption and learning surface, and upgrade-guide home
for [Fortress](https://github.com/fortress-engineering/fortress).

Fortress is an executable engineering control plane for software repositories.
It models a codebase as a governed engineering system, unifies development and
operational tooling, enforces architectural and quality standards, and produces
content-addressed certification from development through release.

The project is developing toward the **Fortress Engineering Standard 1.0.0**.
Until its release gates are met, public material must describe that standard as
draft or pre-release and must not claim stable 1.0 certification.

## Repository boundary

This repository owns public presentation and learning material, including:

- the public website and navigation;
- user documentation and adoption paths;
- rendered standard reference and rule catalog;
- tutorials, examples, and conceptual learning material;
- upgrade and migration guides;
- public release and compatibility communication once authorized.

The [`fortress`](https://github.com/fortress-engineering/fortress) repository
owns product meaning, normative standard source, implementation, schemas,
conformance suites, developer architecture, and canonical project governance.
This website may render or adapt those sources for its audience, but it must not
silently create a competing standard or infer implemented behavior from plans.

## Current state

This is a documented content skeleton. No web framework, hosting provider,
deployment architecture, analytics service, authentication system, or design
system has been selected. Those choices require explicit authority and an
immediate implementation need.

The first content structure is described in [docs/CONTENT_CHARTER.md](docs/CONTENT_CHARTER.md).
Scaffolding should be added only when it carries real content or supports an
authorized near-term implementation.

## Brand application

Public copy uses the approved product identity:

- **Organization:** Fortress Engineering
- **Product:** Fortress
- **Formal standard:** Fortress Engineering Standard
- **CLI:** `fortress`
- **Category:** engineering standard and control plane, not primarily a
  cybersecurity product

Approved textual color references are Foundry Gold `#C88A18`, Structural
Graphite `#202327`, Blueprint Paper `#F5F3ED`, and Machine Steel `#9CA3A8`.
The canonical mark is a minimal abstract architectural lattice. No production
logo asset has been supplied, so this repository must not fabricate or publish
one. The controlling brand authority remains in the `fortress` repository.

## Contribution and governance

- Follow the organization [contribution guide](https://github.com/fortress-engineering/.github/blob/main/CONTRIBUTING.md).
- Follow the [governance policy](https://github.com/fortress-engineering/.github/blob/main/GOVERNANCE.md)
  and this repository's authority boundary.
- Report vulnerabilities privately under the organization
  [security policy](https://github.com/fortress-engineering/.github/blob/main/SECURITY.md).
- Follow the organization [Code of Conduct](https://github.com/fortress-engineering/.github/blob/main/CODE_OF_CONDUCT.md).

Work directly on `main`, preserve published history, validate coherent changes,
and do not deploy or publish externally without separate authorization.

## License status

No repository license has been selected. The absence of a `LICENSE` file is
intentional and does not grant permission to use, modify, or redistribute this
repository's content. License selection remains an owner decision.
