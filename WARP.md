# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is an Astro-based landing page project using pnpm as the package manager. Astro is a modern static site generator that supports component-based development with `.astro` files combining HTML-like templates with scoped styles.

## Commands

### Development
- `pnpm dev` - Start the development server at `localhost:4321`
- `pnpm build` - Build the production site to `./dist/`
- `pnpm preview` - Preview the production build locally before deploying

### Package Management
- `pnpm install` - Install dependencies (use pnpm, not npm or yarn)

### Astro CLI
- `pnpm astro add` - Add integrations (e.g., `pnpm astro add tailwind`)
- `pnpm astro check` - Run TypeScript type checking across the project

## Architecture

### Directory Structure
- `src/pages/` - File-based routing; each `.astro` file becomes a route
- `src/layouts/` - Reusable page layouts with `<slot />` for content injection
- `src/components/` - Reusable Astro components
- `src/assets/` - Optimized image assets imported directly in components
- `public/` - Static assets served as-is (e.g., `favicon.svg`)

### Astro Component Structure
Astro components (`.astro` files) have three parts:
1. **Frontmatter** (between `---` fences) - TypeScript/JavaScript that runs at build time
2. **Template** - HTML-like markup with component imports
3. **Styles** - Scoped `<style>` blocks that only apply to the component

Example pattern:
```astro
---
import Component from '../components/Component.astro';
// Build-time logic here
---

<div>
  <Component />
</div>

<style>
  /* Scoped styles */
</style>
```

### Key Patterns
- **Layouts use slots**: The `Layout.astro` component uses `<slot />` to inject page content
- **Asset imports**: Images from `src/assets/` are imported as objects with a `.src` property
- **Type safety**: Project extends `astro/tsconfigs/strict` for enhanced TypeScript checking

## Development Notes

- This project uses **pnpm** exclusively; avoid using npm or yarn commands
- Astro builds at compile time, so frontmatter code runs during build, not in the browser
- Static assets in `public/` are served from the root path (e.g., `/favicon.svg`)
- TypeScript is configured with strict mode via Astro's recommended config
