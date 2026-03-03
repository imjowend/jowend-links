# CLAUDE.md

This file provides guidance for AI assistants working in this repository.

## Project Overview

**jowend-links** is a personal links page — a single-page static site that aggregates social media profile links for the user `jowend`. It serves as a professional landing page with a dark theme and Spanish-language content.

- **Site language**: Spanish (`lang="es"`)
- **Tagline**: "Desarrollo & Programación" (Development & Programming)
- **Current links**: GitHub, LinkedIn, Instagram, YouTube

## Tech Stack

| Tool | Version | Purpose |
|------|---------|---------|
| [Astro](https://astro.build) | ^5.18.0 | Static site generator and build tool |
| [Tailwind CSS](https://tailwindcss.com) | ^3.4.19 | Utility-first CSS framework |
| [@astrojs/tailwind](https://docs.astro.build/en/guides/integrations-guide/tailwind/) | ^6.0.2 | Astro integration for Tailwind |
| TypeScript | via Astro | Type checking with strict mode |

## Repository Structure

```
jowend-links/
├── public/
│   └── favicon.svg          # Site favicon (SVG)
├── src/
│   ├── components/
│   │   └── LinkCard.astro   # Reusable card component for each social link
│   ├── layouts/
│   │   └── Layout.astro     # Base HTML layout (head, body wrapper)
│   └── pages/
│       └── index.astro      # Homepage — single page, defines all link data
├── astro.config.mjs         # Astro config (Tailwind integration)
├── tailwind.config.mjs      # Tailwind config (content paths)
├── tsconfig.json            # TypeScript config (extends astro/tsconfigs/strict)
├── package.json             # Dependencies (no scripts defined)
└── package-lock.json        # Locked dependency tree
```

## Development Workflow

### Commands

Astro CLI commands are available without explicit npm scripts in `package.json`:

```bash
npx astro dev       # Start dev server (hot reload, typically http://localhost:4321)
npx astro build     # Build for production → outputs to dist/
npx astro preview   # Preview the production build locally
```

### No Testing or CI/CD

This project has no test framework or CI/CD pipeline. There are no test files, no test runner dependencies, and no GitHub Actions workflows. For a site this simple, manual browser testing is sufficient.

## Architecture and Conventions

### Component Structure

The project follows Astro's file-based routing and component conventions:

- **Pages** live in `src/pages/` — each `.astro` file becomes a route (`index.astro` → `/`)
- **Layouts** live in `src/layouts/` — they wrap pages with shared HTML structure
- **Components** live in `src/components/` — reusable UI pieces

### Astro Component Format

All `.astro` files use the frontmatter/template pattern:

```astro
---
// TypeScript/JavaScript (runs at build time, server-side)
interface Props { ... }
const { prop } = Astro.props;
---

<!-- HTML template (rendered to static HTML) -->
<element class="tailwind-classes">...</element>
```

### Styling Conventions

- **All styling uses Tailwind CSS utility classes** — no separate CSS files exist
- **Color palette**: Dark theme using `neutral-*` shades (`neutral-950`, `neutral-900`, `neutral-800`, `neutral-700`, `neutral-600`, `neutral-400`, `neutral-200`, `white`)
- **Spacing**: Consistent gap/padding values (`gap-3`, `px-6 py-4`, `mb-10`)
- **Transitions**: Smooth hover effects using `transition-all duration-200`
- **Max width**: Content constrained to `max-w-md` (28rem) centered on the page
- **Group hover**: Tailwind `group` class on the `<a>` in `LinkCard.astro` drives child element hover state changes

### TypeScript

- Strict mode enabled via `astro/tsconfigs/strict`
- Component props are typed via `interface Props` in the frontmatter of each `.astro` file
- No separate `.ts` files — all TypeScript lives inside `.astro` frontmatter blocks

### Link Data

Social links are defined as an array of objects in `src/pages/index.astro`:

```typescript
const links = [
  { href: string, label: string, icon: string }
]
```

The `icon` field contains a raw SVG string rendered via `set:html={icon}` in `LinkCard.astro`. Icons are inline SVG with `class="w-5 h-5"` and `fill="currentColor"`.

### Security

`LinkCard.astro` uses `target="_blank"` with `rel="noopener noreferrer"` on all external links — this is the correct pattern and must be preserved on any new links.

## Adding a New Social Link

To add a new link, edit `src/pages/index.astro` and append to the `links` array:

```typescript
{
  href: 'https://example.com/jowend',
  label: 'Platform Name',
  icon: '<svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="..."/></svg>',
},
```

No changes to `LinkCard.astro` or `Layout.astro` are needed — the component handles all rendering.

## Key Files Reference

| File | What it does |
|------|-------------|
| `src/pages/index.astro` | Defines the link data array and composes the page layout |
| `src/components/LinkCard.astro` | Renders a single card with icon, label, and hover arrow |
| `src/layouts/Layout.astro` | Provides `<!doctype html>`, `<head>`, and `<body>` wrapper; accepts `title` prop |
| `astro.config.mjs` | Registers the Tailwind integration with Astro |
| `tailwind.config.mjs` | Tells Tailwind where to scan for class usage |

## Git and Branch Conventions

- Default production branch: `master`
- Feature/AI work branches use the pattern: `claude/<session-id>`
- Commit messages use conventional commits format (e.g., `feat:`, `fix:`, `chore:`)
- No pre-commit hooks are configured

## What to Avoid

- Do not introduce CSS files or `<style>` blocks — use Tailwind classes exclusively
- Do not add JavaScript interactivity — this is a purely static site with no client-side JS
- Do not use `set:html` for anything other than the pre-defined SVG icon strings (avoid XSS risk)
- Do not change `lang="es"` in `Layout.astro` without owner confirmation
- Do not add new dependencies without a clear reason — the current 3-dependency footprint is intentional
