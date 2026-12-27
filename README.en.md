# Tuoling E-commerce Navigation

[中文](./README.md) · **English**

<p align="center"><img src="static/images/TLS-logo.png" alt="Tuoling E-commerce Navigation" width="180" /></p>

A static e-commerce resource directory built with [Hugo](https://gohugo.io/). It organizes seller software, e-commerce helpers, livestreaming tools and other links into categories for easier discovery.

![Main interface preview](static/images/tlsnav.png)

## Features

- YAML-managed link groups and resources;
- local search and pinyin matching, configurable;
- light/dark presentation and responsive layout;
- static generation suited to static hosting.

## Local preview

The original docs recommend Hugo 0.128.0+. The package manifest uses `hugo-bin ^0.128.0` and declares Node.js ≥ 16 for the npm workflow. With Hugo installed:

```bash
git clone https://github.com/ksda9001/Nav.git
cd Nav
hugo server -D
```

Open `http://localhost:1313`. Hugo can be installed through Homebrew on macOS, Chocolatey on Windows or a Linux distribution's package manager. Use `hugo --gc --minify` to build into `public/`; the manifest also provides `npm run serve` and `npm run build`.

## Content and configuration

Edit categories, names and links in [data/webstack.yml](data/webstack.yml). Change the title, base URL and features in [hugo.toml](hugo.toml). The current checked-in values are:

| Setting | Purpose | Current value |
| --- | --- | --- |
| `title` | Site title | 驼铃电商导航 |
| `params.search.enable` | Search switch | `false` |
| `params.darkmode.enable` | Dark-mode setting | `false` |
| `params.pinyin.enable` | Pinyin matching | `true` |
| `params.edit.enable` | Online-edit button | `false` |
| `params.github.enable` | GitHub button | `false` |

See `static/js/local-search.js`, `static/js/nav.js` and `layouts/` for implementation. Preview locally after changing configuration.

## Repository layout

| Path | Purpose |
| --- | --- |
| `archetypes/default.md` | Hugo content template |
| `content/` | About and additional pages |
| `data/webstack.yml` | Categorized directory data |
| `layouts/index.html` | Home template |
| `layouts/_default/`, `layouts/nav/` | Content and navigation templates |
| `layouts/search.html`, `layouts/404.html` | Search and error pages |
| `static/css/`, `static/js/` | Bootstrap, Font Awesome, search, pinyin, navigation and other assets |
| `static/webfonts/`, `static/images/` | Fonts and images |
| `static/_headers`, `static/_redirects` | Static hosting headers and redirects |

## Cloudflare Pages (original deployment option)

The original docs describe connecting the Git repository in [Cloudflare Pages](https://dash.cloudflare.com/) using:

| Configuration | Value |
| --- | --- |
| Build command | `hugo --gc --minify` |
| Output directory | `public` |
| `HUGO_VERSION` | `0.128.0` |

Verify hosting and domain targets independently. This documentation update does not deploy the site.

## Add your first directory card

Open [data/webstack.yml](data/webstack.yml) in your working copy, retain existing YAML records, and append a category:

```yaml
- taxonomy: Study resources
  icon: fas fa-book
  links:
  - title: Example website
    logo: /images/TLS-logo.png
    url: https://example.com/
    description: A local preview link
```

If you want local search, review the existing `enable` setting under `[params.search]` in [hugo.toml](hugo.toml), currently false. Do not duplicate the section. Use Hugo directly, or install the package manifest's npm dependencies and run:

```bash
npm install
npm run serve
```

Open the local port 1313; expect the new category and card. Run `npm run build` (or the direct Hugo build) to generate `public/`. If a category is absent, check YAML indentation and the taxonomy/links fields. If images or styles are missing, compare the base URL with static asset paths.

## Credits and license

The package manifest identifies [TLS-802/TLS-Nav](https://github.com/TLS-802/TLS-Nav) as the source project and TLS as author. Original assets and attribution are retained.

**License metadata needs reconciliation:** the current [LICENSE](LICENSE) file contains Apache License 2.0, while the package manifest and previous README say MIT. Confirm the maintainer's intended terms before relying on the license for redistribution or reuse. Neither the license file nor the manifest was changed.

