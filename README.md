# Fortress Engineering

[fortress-engineering.github.io](https://fortress-engineering.github.io/) is the public landing page
for [Fortress Engineering](https://github.com/fortress-engineering).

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
