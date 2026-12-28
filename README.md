# Fortress Engineering

[fortress-engineering.github.io](https://fortress-engineering.github.io/) is the public landing page
for [Fortress Engineering](https://github.com/fortress-engineering).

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

See the [public content charter](docs/CONTENT_CHARTER.md) for publication
rules and [open a site issue](https://github.com/fortress-engineering/fortress-engineering.github.io/issues)
for documentation or presentation problems.

## Local development

Serve the static directory from the repository root with Python 3.

```sh
python -m http.server 8000 --bind 127.0.0.1 --directory site
```

Open <http://127.0.0.1:8000/>. Edit `site/index.html` and `site/site.css`,
then refresh. Paths start at the host root. The site uses system fonts,
requires no JavaScript and has no package install or build step.

The [official GitHub avatar](https://avatars.githubusercontent.com/u/321581333?v=4)
is stored unchanged as `site/emblem.png`. The decorative illustration is
`site/fortress.svg`. Keep essential information in the HTML.

Use the [organization profile](https://github.com/fortress-engineering),
the [Fortress project](https://github.com/fortress-engineering/fortress)
and the [public benchmark methodology](https://github.com/fortress-engineering/benchmark)
for status. Describe goals as goals. Publish only reviewed public material.

## Checks and publication

1. Tab through the skip link, navigation and content. Test the section
   links after a reload.
2. Check a narrow phone and a desktop viewport for overflow and visible
   focus. Verify the emblem, illustration, repository links, canonical URL,
   `robots.txt` and `sitemap.xml`.
3. Push the reviewed changes to `main`. Keep **Settings → Pages → Source**
   set to **GitHub Actions** and HTTPS enforced. The
   [workflow](.github/workflows/pages.yml) checks and uploads only `site/`,
   then publishes it through the `github-pages` environment. You can also
   dispatch it manually from `main`.
4. Confirm the [deployment](https://github.com/fortress-engineering/fortress-engineering.github.io/actions/workflows/pages.yml)
   succeeded and verify the public URL in a fresh browser. To undo a change,
   revert the offending commit and push the revert to `main`.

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
The canonical mark is a minimal abstract architectural lattice. Use the official avatar described above and do not invent a new mark. The controlling brand authority remains in the `fortress` repository.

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

## Provenance

The original content plan, contributor guidance and charter are preserved
at [6f3db23](https://github.com/fortress-engineering/fortress-engineering.github.io/tree/6f3db233008239287a9d67b48c5bb47b137c53b5)
in the merged history. The static site and publication instructions above
supersede the initial planning assumptions about hosting and design.
