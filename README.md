<div align="center">

# vivekpanchal.dev

### Senior Android Engineer · SDE-2 at Dario · eight years shipping Kotlin and Java apps

[![Deploy](https://img.shields.io/github/actions/workflow/status/vivekpanchal/vivekpanchal.github.io/deploy.yml?branch=main&style=for-the-badge&label=deploy&logo=githubactions&logoColor=white)](https://github.com/vivekpanchal/vivekpanchal.github.io/actions/workflows/deploy.yml)
[![Astro](https://img.shields.io/badge/Astro-7-BC52EE?style=for-the-badge&logo=astro&logoColor=white)](https://astro.build)
[![Lighthouse](https://img.shields.io/badge/Lighthouse-93--100-0cce6b?style=for-the-badge&logo=lighthouse&logoColor=white)](#-lighthouse)
[![Pages](https://img.shields.io/badge/GitHub_Pages-live-222?style=for-the-badge&logo=github&logoColor=white)](https://vivekpanchal.dev)

**[Live site](https://vivekpanchal.dev)** &nbsp;·&nbsp; [Blog](https://vivekpanchal.dev/blog) &nbsp;·&nbsp; [Resume](https://drive.google.com/file/d/1LRgtobUcutRahsjbtUsRk1HcSNrNTEJn/view?usp=sharing) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/vivekpanchal-developer/)

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/hero-desktop-dark.png" />
  <img src=".github/assets/hero-desktop-light.png" alt="Home page hero on desktop: headline, role line, buttons and two Kotlin code windows" width="74%" />
</picture>
&nbsp;
<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/hero-mobile-dark.png" />
  <img src=".github/assets/hero-mobile-light.png" alt="Home page hero on a phone: headline, buttons and a code window" width="21%" />
</picture>

<sub>The screenshots follow your GitHub theme. Switch between light and dark to see both.</sub>

</div>

<br />

## ⚡ Lighthouse

<div align="center">

<img src=".github/assets/lighthouse-performance.svg" alt="Performance 93" width="110" />
<img src=".github/assets/lighthouse-accessibility.svg" alt="Accessibility 100" width="110" />
<img src=".github/assets/lighthouse-best-practices.svg" alt="Best Practices 100" width="110" />
<img src=".github/assets/lighthouse-seo.svg" alt="SEO 100" width="110" />

<sub>Home page, mobile, measured on the live site with Lighthouse 12.8</sub>

| Page | Performance<br /><sub>mobile / desktop</sub> | Accessibility | Best Practices | SEO |
|:--|:-:|:-:|:-:|:-:|
| Home | **93** / **99** | 100 | 100 | 100 |
| Blog index | **99** / **100** | 100 | 100 | 100 |
| Blog post | **99** / **100** | 100 | 100 | 100 |

</div>

Layout shift is 0 on every page, and total blocking time stays under 100 ms on mobile. Mobile uses Lighthouse's simulated slow 4G and 4× slower CPU, which stretches the home hero's 1.1 s entrance animation. That is the only thing between it and 100.

## 🧭 A quick tour

<table>
  <tr>
    <td width="50%"><img src=".github/assets/tour-expertise.png" alt="Expertise section: seven areas of Android engineering, each with its tools" /></td>
    <td width="50%"><img src=".github/assets/tour-career.png" alt="Career section: timeline chart of eight years from Stackfusion to Dario" /></td>
  </tr>
  <tr>
    <td align="center"><b>Expertise</b><br /><sub>Seven areas, each with the real tools' icons</sub></td>
    <td align="center"><b>Career</b><br /><sub>A timeline chart, then roles grouped by company</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src=".github/assets/tour-projects.png" alt="Projects section: open-source Android apps in a tabbed window" /></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><b>Open source</b><br /><sub>Repositories in a tabbed window, each linked to GitHub</sub></td>
  </tr>
</table>

## ✨ Highlights

| | |
|:-:|:--|
| 🪶 | **Static by default.** Every page is plain `.astro` output. The interactive parts (theme switch, scrollspy, repository tabs, tag filter, diagram) are small scripts. |
| 🎨 | **One design system.** Tokens, grid, buttons, motion and UI fragments come from a design kit in `public/assets`; page styles live in `public/site.css`. |
| 🌗 | **Theme follows the OS.** A two-state switch pins the other theme in `localStorage` before first paint, so there is no flash. Without JavaScript, CSS still follows the system. |
| 🤖 | **Real Android material.** Kotlin code windows, a career timeline chart, open-source repositories and a stack diagram with the tools' own icons. |
| 🔀 | **Smooth navigation.** Cross-document view transitions between pages, turned off under reduced motion. |
| ♿ | **Accessible.** WCAG AA contrast in both themes, a skip link, 44px touch targets on phones, `aria-current` on the section in view. |
| 🔎 | **SEO.** JSON-LD (Person on the home page, Article on posts), Open Graph and Twitter cards, canonical URLs, sitemap and RSS. |
| 🔤 | **Self-hosted fonts.** Epilogue and JetBrains Mono latin subsets (about 66 KB together), no third-party requests on first paint. |

## 🛠 Tech stack

<p>
  <img src="https://img.shields.io/badge/Astro-BC52EE?style=flat-square&logo=astro&logoColor=white" alt="Astro" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/CSS-663399?style=flat-square&logo=css&logoColor=white" alt="CSS" />
  <img src="https://img.shields.io/badge/Markdown-000?style=flat-square&logo=markdown&logoColor=white" alt="Markdown" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/GitHub_Pages-222?style=flat-square&logo=githubpages&logoColor=white" alt="GitHub Pages" />
</p>

| | |
|---|---|
| Framework | [Astro 7](https://astro.build), static output |
| Styling | Design-kit CSS (`public/assets`) plus page CSS (`public/site.css`), no CSS framework |
| Type | Epilogue and JetBrains Mono, self-hosted woff2 |
| Content | Markdown blog via Astro content collections (`glob()` loader) |
| Hosting | GitHub Pages, deployed by GitHub Actions |

## 🚀 Run locally

Requires **Node 22.22+**.

```bash
npm ci
npm run dev       # http://localhost:4321
npm run build     # outputs to dist/
npm run preview   # serve the production build
```

<details>
<summary><b>📁 Project structure</b></summary>
<br />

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

</details>

<details>
<summary><b>✏️ Editing content</b></summary>
<br />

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

</details>

<details>
<summary><b>🚢 Deployment</b></summary>
<br />

```text
feature branch ──PR──▶ dev ──PR──▶ main ──▶ GitHub Pages
```

Work goes to `dev` through pull requests, then `dev` is merged into `main`. Every push to `main` builds and deploys through [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml). Pull requests into `main` run the same build as a check, without deploying.

</details>

<br />

<div align="center">

### 📬 Let's talk

Open to senior Android roles and collaborations.

<a href="mailto:vivekpanchal64@gmail.com"><img src="https://img.shields.io/badge/Email-vivekpanchal64%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://www.linkedin.com/in/vivekpanchal-developer/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://vivekpanchal.dev"><img src="https://img.shields.io/badge/Website-vivekpanchal.dev-0cce6b?style=for-the-badge&logo=android&logoColor=white" alt="Website" /></a>

</div>
