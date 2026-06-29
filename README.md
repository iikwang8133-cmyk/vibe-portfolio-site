# Pete McPherson Portfolio

A fast, minimal portfolio website built with [Astro](https://astro.build) and [Tailwind CSS](https://tailwindcss.com). Designed for static deployment on [Cloudflare Pages](https://pages.cloudflare.com).

## Features

- Three pages: Home, About, and Projects
- Bold, minimal design with violent red (`#E10600`) accent CTAs
- Newsletter signup form (frontend only — connect your provider later)
- SEO meta tags, sitemap, and `robots.txt`
- Zero JavaScript by default (Astro static output)
- Mobile responsive and accessible

## Prerequisites

- [Node.js](https://nodejs.org/) 18 or later
- npm (included with Node.js)

## Setup

1. Clone or download this repository.

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the development server:

   ```bash
   npm run dev
   ```

4. Open [http://localhost:4321](http://localhost:4321) in your browser.

## Build

Generate the static site for production:

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

The output is written to the `dist/` directory.

## Project Structure

```
src/
  components/       # Header, Footer, NewsletterForm, ProjectCard
  layouts/          # BaseLayout (shared HTML shell)
  pages/            # index.astro, about.astro, projects.astro
  styles/           # globals.css (Tailwind + custom styles)
public/
  images/           # Placeholder images (replace with real assets)
  favicon.svg       # Placeholder favicon
  robots.txt        # Search engine directives
```

All page copy is marked with `[PLACEHOLDER]` for easy find-and-replace.

## Deploy to Cloudflare Pages

### Option A: Connect a Git Repository (recommended)

1. Push this project to GitHub, GitLab, or Bitbucket.

2. Log in to the [Cloudflare Dashboard](https://dash.cloudflare.com/) and go to **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.

3. Select your repository.

4. Configure the build settings:

   | Setting            | Value           |
   | ------------------ | --------------- |
   | Framework preset   | Astro           |
   | Build command      | `npm run build` |
   | Build output dir   | `dist`          |
   | Node.js version    | 18 (or later)   |

5. Click **Save and Deploy**.

### Option B: Direct Upload (Wrangler CLI)

1. Install Wrangler globally:

   ```bash
   npm install -g wrangler
   ```

2. Build the site:

   ```bash
   npm run build
   ```

3. Deploy:

   ```bash
   npx wrangler pages deploy dist --project-name=pete-mcpherson
   ```

### Before Going Live

1. Update the `site` URL in `astro.config.mjs` to your production domain (e.g. `https://yourdomain.com`). This ensures the sitemap generates correct URLs.

2. Update the `Sitemap:` line in `public/robots.txt` to match your production domain.

3. Replace all `[PLACEHOLDER]` content in `src/pages/` and `src/components/`.

4. Swap placeholder images in `public/images/` with real photos.

5. Connect the newsletter form to your email provider (ConvertKit, Mailchimp, Buttondown, etc.) by updating the `<form>` `action` and `method` in `src/components/NewsletterForm.astro`.

## Customization

| What              | Where                                      |
| ----------------- | ------------------------------------------ |
| Accent color      | `tailwind.config.mjs` → `colors.accent`    |
| Site URL          | `astro.config.mjs` → `site`                |
| Fonts             | Loaded in `src/layouts/BaseLayout.astro`   |
| Max content width | `tailwind.config.mjs` → `maxWidth.content` |

## License

Private — all rights reserved by Pete McPherson.
