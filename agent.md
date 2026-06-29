# Agent Guide — Pete McPherson Portfolio

This document describes the full project for AI agents and developers working on this codebase. Read this before making changes.

## Purpose

Static portfolio website for **Pete McPherson**. Goals:

1. Educate visitors about Pete's background, accomplishments, and current projects.
2. Drive newsletter signups through a clear, bold email capture CTA on every major page.

All copy and images are **placeholders** marked with `[PLACEHOLDER]` until Pete replaces them.

## Tech Stack

| Layer      | Choice                          | Notes                                      |
| ---------- | ------------------------------- | ------------------------------------------ |
| Framework  | Astro 5 (`output: 'static'`)    | Zero client JS by default                  |
| Styling    | Tailwind CSS 3                  | Via `@astrojs/tailwind`                    |
| Fonts      | Fontshare — Khand + Switzer     | Loaded in `BaseLayout.astro`               |
| SEO        | `@astrojs/sitemap`              | Sitemap generated at build time            |
| Hosting    | Cloudflare Pages (target)       | Build output: `dist/`                      |

### npm Scripts

```bash
npm run dev      # Local dev server at http://localhost:4321
npm run build    # Production build → dist/
npm run preview  # Preview production build locally
```

Requires **Node.js 18+**.

## Design System

### Aesthetic

Clean, minimal, bold. Lots of white space. No clutter.

### Colors

| Token   | Value     | Usage                                      |
| ------- | --------- | ------------------------------------------ |
| White   | `#ffffff` | Background                                 |
| Black   | `#000000` | Text, borders                              |
| Accent  | `#E10600` | CTAs, active nav, links, highlights        |

Accent is defined as `accent` in `tailwind.config.mjs`. Use sparingly for emphasis.

### Typography

- **Headings:** `font-heading` → Khand, bold, uppercase
- **Body:** `font-body` → Switzer, regular (400)

Font CDN link (in `src/layouts/BaseLayout.astro`):

```html
<link href="https://api.fontshare.com/v2/css?f[]=switzer@400&f[]=khand@700&display=swap" rel="stylesheet">
```

### Layout

- Max content width: **960px** (`max-w-content` / `content-container` utility)
- Centered with generous horizontal padding (`px-6 sm:px-8`)
- Section vertical spacing: `section-spacing` → `py-16 sm:py-24`

### Reusable CSS Classes (`src/styles/globals.css`)

| Class              | Purpose                                      |
| ------------------ | -------------------------------------------- |
| `content-container`| Centered max-width wrapper                   |
| `section-spacing`  | Standard vertical section padding            |
| `btn-primary`      | Red accent button (newsletter, primary CTAs) |
| `btn-secondary`    | Black outline button                         |
| `nav-link`         | Header navigation link                       |
| `nav-link-active`  | Current page nav state (red + underline)     |

## Site Structure

```
/
├── agent.md                 ← This file
├── README.md                ← Human-facing setup & deploy docs
├── astro.config.mjs         ← Astro config, site URL, integrations
├── tailwind.config.mjs      ← Theme tokens (colors, fonts, max-width)
├── package.json
├── tsconfig.json
├── public/
│   ├── favicon.svg          ← Placeholder favicon ("PM" monogram)
│   ├── robots.txt           ← Crawler rules + sitemap URL
│   └── images/
│       ├── pete-placeholder.svg      ← About page photo placeholder
│       └── project-placeholder.svg   ← ProjectCard image placeholder
└── src/
    ├── env.d.ts
    ├── components/
    │   ├── Header.astro
    │   ├── Footer.astro
    │   ├── NewsletterForm.astro
    │   └── ProjectCard.astro
    ├── layouts/
    │   └── BaseLayout.astro
    ├── pages/
    │   ├── index.astro      → /
    │   ├── about.astro      → /about
    │   └── projects.astro   → /projects
    └── styles/
        └── globals.css
```

## Pages

### Home (`/` — `src/pages/index.astro`)

- **Hero:** Bold heading, tagline, primary newsletter form (`NewsletterForm`)
- **Intro section:** Brief placeholder copy + secondary CTA button linking to `/projects`
- **SEO title:** `Pete McPherson — Entrepreneur, Creator & Educator`

### About (`/about` — `src/pages/about.astro`)

- Story, background, and "today" sections (all placeholder)
- Sidebar photo placeholder (`/images/pete-placeholder.svg`)
- Newsletter signup near bottom (`id="about-newsletter"`)
- **SEO title:** `About Pete McPherson`

### Projects (`/projects` — `src/pages/projects.astro`)

- Grid of 4 `ProjectCard` components with placeholder titles/descriptions
- Data is an inline `projects` array in the page frontmatter — edit there to add/remove projects
- Newsletter signup at bottom (`id="projects-newsletter"`)
- **SEO title:** `Projects — Pete McPherson`

## Components

### `BaseLayout.astro`

Shared HTML shell for all pages.

**Props:**

| Prop          | Type     | Required | Description              |
| ------------- | -------- | -------- | ------------------------ |
| `title`       | `string` | Yes      | `<title>` tag            |
| `description` | `string` | Yes      | `<meta name="description">` |

**Named slots:** `header`, default (main content), `footer`

Every page follows this pattern:

```astro
<BaseLayout title="..." description="...">
  <Header slot="header" currentPage="home" />
  <!-- page content -->
  <Footer slot="footer" />
</BaseLayout>
```

### `Header.astro`

**Props:** `currentPage: 'home' | 'about' | 'projects'`

- Left: site title linking to `/`
- Right: nav links (Home, About, Projects)
- Active page gets `nav-link-active` class and `aria-current="page"`

### `Footer.astro`

No props. Renders centered copyright with dynamic year via `new Date().getFullYear()`.

### `NewsletterForm.astro`

Primary conversion component. Used on all three pages.

**Props:**

| Prop          | Type     | Default                                      |
| ------------- | -------- | -------------------------------------------- |
| `id`          | `string` | `'newsletter'`                               |
| `heading`     | `string` | `'Join the Newsletter'`                      |
| `description` | `string` | Placeholder newsletter copy                  |

**Important:** Form is frontend-only. `<form action="#" method="post">` — no backend connected. To wire up a provider (ConvertKit, Mailchimp, Buttondown, etc.), update `action`, `method`, and any hidden fields in this file.

Each page instance should use a unique `id` when multiple forms exist on one site (already done on About and Projects pages).

### `ProjectCard.astro`

**Props:**

| Prop          | Type     | Default                              |
| ------------- | -------- | ------------------------------------ |
| `title`       | `string` | Required                             |
| `description` | `string` | Required                             |
| `image`       | `string` | `'/images/project-placeholder.svg'`  |
| `imageAlt`    | `string` | `'[PLACEHOLDER] Project image'`      |
| `href`        | `string` | `'#'`                                |

Displays image, title, description, and "Learn More" link.

## Configuration

### `astro.config.mjs`

```js
site: 'https://pete-mcpherson.pages.dev'  // ← Update before production deploy
output: 'static'
integrations: [tailwind({ applyBaseStyles: false }), sitemap()]
```

- `site` must match the production domain for correct sitemap URLs.
- Tailwind base styles are disabled; global styles come from `globals.css`.

### `public/robots.txt`

```
Sitemap: https://pete-mcpherson.pages.dev/sitemap-index.xml
```

Update the sitemap URL when the production domain changes.

## Content Conventions

1. **All placeholder text** is prefixed with `[PLACEHOLDER]` for easy search/replace.
2. **Do not add real biographical content** unless Pete provides it.
3. **Do not connect the newsletter form to a backend** unless explicitly asked — keep it as a styled frontend form.
4. **Preserve the minimal aesthetic** — avoid adding unnecessary UI elements, animations, or client-side JS.
5. **Keep performance first** — Astro ships static HTML; do not add JavaScript unless there is a clear requirement.

## Accessibility

- Semantic HTML (`<header>`, `<nav>`, `<main>`, `<footer>`, `<section>`)
- `aria-label` on navigation and forms
- `aria-current="page"` on active nav link
- Screen-reader-only email label (`.sr-only`) in newsletter form
- Visible focus outlines on interactive elements (`outline-accent`)
- Required email input with `autocomplete="email"`

## Deployment (Cloudflare Pages)

### Git-connected (recommended)

| Setting          | Value           |
| ---------------- | --------------- |
| Framework preset | Astro           |
| Build command    | `npm run build` |
| Build output     | `dist`          |
| Node.js version  | 18+             |

### Wrangler CLI

```bash
npm run build
npx wrangler pages deploy dist --project-name=pete-mcpherson
```

### Pre-launch checklist

1. Set production URL in `astro.config.mjs` → `site`
2. Update sitemap URL in `public/robots.txt`
3. Replace all `[PLACEHOLDER]` content
4. Replace images in `public/images/` and `public/favicon.svg`
5. Connect newsletter form in `NewsletterForm.astro`

## Common Agent Tasks

### Replace placeholder content

Search the codebase for `[PLACEHOLDER]` and update text in:

- `src/pages/index.astro`
- `src/pages/about.astro`
- `src/pages/projects.astro`
- `src/components/NewsletterForm.astro`

### Add a project

Edit the `projects` array in `src/pages/projects.astro`. Each entry needs `title` and `description`. Optionally pass `image`, `imageAlt`, and `href` to `ProjectCard`.

### Change accent color

Edit `colors.accent` in `tailwind.config.mjs`. Also update hardcoded `#E10600` in `public/favicon.svg` if needed.

### Change fonts

Update the Fontshare `<link>` in `BaseLayout.astro` and the `fontFamily` entries in `tailwind.config.mjs`.

### Wire up newsletter

Modify the `<form>` in `src/components/NewsletterForm.astro`:

- Set `action` to the provider's form endpoint
- Adjust `method` (`post` or `get` per provider docs)
- Add any required hidden fields (API keys, list IDs, etc.)
- Remove the placeholder disclaimer paragraph once connected

### Add a new page

1. Create `src/pages/newpage.astro` using the existing page pattern
2. Add nav item to `navItems` in `Header.astro`
3. Extend the `currentPage` union type in `Header.astro`
4. Page will auto-appear in sitemap on next build

## What Not to Do

- Do not add React/Vue/Svelte islands unless explicitly requested (breaks zero-JS goal)
- Do not remove or relocate the newsletter CTA without being asked
- Do not commit secrets (API keys, `.env` files) — use Cloudflare environment variables if needed later
- Do not over-engineer — keep changes minimal and match existing patterns
- Do not create commits unless the user explicitly requests them

## Related Docs

- `README.md` — Setup, build, and deployment instructions for humans
- [Astro docs](https://docs.astro.build)
- [Tailwind CSS docs](https://tailwindcss.com/docs)
- [Cloudflare Pages docs](https://developers.cloudflare.com/pages/)
