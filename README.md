<div align="center">

# vivekpanchal.dev

**Portfolio of Vivek Panchal: Senior Android Engineer, SDE-2 at Dario, eight years shipping Kotlin and Java apps.**

[![Deploy](https://github.com/vivekpanchal/vivekpanchal.github.io/actions/workflows/deploy.yml/badge.svg)](https://github.com/vivekpanchal/vivekpanchal.github.io/actions/workflows/deploy.yml)
[![Astro](https://img.shields.io/badge/Astro-7-BC52EE?logo=astro&logoColor=white)](https://astro.build)
![Lighthouse Performance](https://img.shields.io/badge/Performance-89--100-3ddc84)
![Lighthouse Accessibility](https://img.shields.io/badge/Accessibility-100-3ddc84)
![Lighthouse SEO](https://img.shields.io/badge/SEO-100-3ddc84)

[**Live site →**](https://vivekpanchal.dev) · [Blog](https://vivekpanchal.dev/blog) · [Resume](https://drive.google.com/file/d/1LRgtobUcutRahsjbtUsRk1HcSNrNTEJn/view?usp=sharing) · [LinkedIn](https://www.linkedin.com/in/vivekpanchal-developer/)

<br />

<img src=".github/assets/desktop-dark.png" alt="Desktop, dark theme: hero with headline, role, buttons and two Kotlin code windows" width="72%" />
&nbsp;
<img src=".github/assets/mobile-light.png" alt="Mobile, light theme: hero with headline, buttons and a code window" width="22%" />

</div>

## Highlights

- **Static by default.** Every page is plain `.astro` output. The interactive parts (theme switch, scrollspy, repository tabs, tag filter, diagram) are small scripts.
- **One design system.** Tokens, grid, buttons, motion and UI fragments come from a design kit in `public/assets`, loaded as plain files; page styles live in `public/site.css`.
- **Theme follows the OS.** A two-state switch pins the other theme in `localStorage`, set before first paint (no flash). Without JavaScript the theme still follows the system, in CSS.
- **Real Android material.** Code windows in the hero, a career timeline chart, roles grouped by company, open-source repositories in a tabbed window, and a stack diagram with the tools' own icons.
- **Smooth navigation.** Cross-document view transitions between pages, off under reduced motion.
- **Accessible.** WCAG AA contrast in both themes, a skip link, 44px touch targets on phones, `aria-current` on the section in view, `aria-pressed` on filters.
- **SEO.** JSON-LD (Person on the home page, Article on posts), Open Graph and Twitter cards, canonical URLs, sitemap and RSS.
- **Self-hosted fonts.** Epilogue and JetBrains Mono latin subsets (about 66 KB together), no third-party requests on first paint.

## Lighthouse

Lighthouse 12.8, default settings (mobile uses simulated slow 4G and a 4× slower CPU).

| Page | Performance (mobile / desktop) | Accessibility | Best Practices | SEO |
|---|:-:|:-:|:-:|:-:|
| Home | 89 / 100 | 100 | 100 | 100 |
| Blog index | 99 / 100 | 100 | 100 | 100 |
| Blog post | 99 / 100 | 100 | 100 | 100 |

Blog pages were measured on the live site. The home page was measured on the production build, served locally, with the scrollspy fix in this change. Total blocking time is 0 ms and layout shift is 0 on every page. On mobile, the home page's LCP is held back by the hero's entrance animation (about 1.1 s), which Lighthouse's slow-device model stretches.

## Tech stack

| | |
|---|---|
| Framework | [Astro 7](https://astro.build), static output |
| Styling | Design-kit CSS (`public/assets`) plus page CSS (`public/site.css`), no CSS framework |
| Type | Epilogue and JetBrains Mono, self-hosted woff2 |
| Content | Markdown blog via Astro content collections (`glob()` loader) |
| Hosting | GitHub Pages, deployed by GitHub Actions |

## Project structure

```text
src/
├── components/
│   ├── SiteNav.astro      # nav, theme switch, scrollspy
│   └── SiteClosing.astro  # contact, resume, footer
├── content/blog/          # blog posts (Markdown)
├── layouts/Site.astro     # head, meta tags, JSON-LD, theme tokens
└── pages/                 # / (all home sections), /blog, /blog/[slug], /rss.xml, 404
public/
├── assets/                # design kit: system.css/js, motion, UI fragments, diagrams, icons
├── fonts/                 # Epilogue, JetBrains Mono
├── site.css               # page styles
└── images/blog/           # blog cover images
```

## Run locally

Requires **Node 22.22+**.

```bash
npm ci
npm run dev       # http://localhost:4321
npm run build     # outputs to dist/
npm run preview   # serve the production build
```

## Editing content

| To change | Edit |
|---|---|
| Roles and what was built in each | `jobs` in `src/pages/index.astro` |
| Career timeline chart | `stints` in `src/pages/index.astro` |
| Expertise rows | `expertise` in `src/pages/index.astro` |
| Open-source repositories | `repos` in `src/pages/index.astro` |
| Contact, resume link, footer | `src/components/SiteClosing.astro` |
| Blog posts | Add a Markdown file to `src/content/blog/` (frontmatter schema in `src/content.config.ts`) |
| Colours (light and dark) | The `:root` block and `darkTokens` in `src/layouts/Site.astro` |
| Page layout and spacing | `public/site.css` |

## Deployment

Work goes to `dev` through pull requests, then `dev` is merged into `main`. Every push to `main` builds and deploys to GitHub Pages through [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml). Pull requests into `main` run the same build as a check, without deploying.

## Contact

Open to senior Android roles and collaborations. Email: [vivekpanchal64@gmail.com](mailto:vivekpanchal64@gmail.com).
