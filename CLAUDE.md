# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `npm run dev` — Start dev server on localhost:4321
- `npm run build` — Static build to `dist/`
- `npm run preview` — Preview the built site locally

There are no test or lint commands configured.

## Architecture

This is a personal portfolio and blog built with **Astro 5** as a fully static site. No JavaScript is shipped to the browser. There are no JS framework integrations (React, Vue, etc.) — only `.astro` components.

### Routing

File-based routing via `src/pages/`:
- `index.astro` — Single-page home with anchor-based section navigation (#about, #projects, #writing)
- `writing/[...slug].astro` — Dynamic blog post pages generated from content collections via `getStaticPaths`

### Content

Blog posts use Astro Content Collections v5 with the `glob` loader (configured in `src/content.config.ts`). Posts are Markdown files in `src/content/writing/` with required frontmatter: `title`, `date`, `description`. The slug is derived from the filename.

Projects are hardcoded as an inline array in `src/components/Projects.astro` (not a content collection).

### Styling

Vanilla CSS only — no Tailwind, no preprocessors. The design is intentionally brutalist: black background, white text, red (`#ff3333`) accents, monospace headings.

- Design tokens (CSS custom properties) are defined in `src/styles/global.css` under `:root`
- Components use scoped `<style>` blocks with BEM-style naming (`.card__title`, `.header__nav`)
- Global utility classes (`.container`, `.section`, `.tag`, `.prose`) are in `global.css`
- Fluid typography via `clamp()`

### Layout

Single layout: `src/layouts/BaseLayout.astro` accepts `title` and optional `description` props, injects global CSS, and renders content via `<slot />`.

## Deployment

GitHub Pages via `.github/workflows/deploy.yml`. Pushes to `main` trigger build and deploy to `https://alexayl.github.io`.
