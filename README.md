# Svelte Dashboard

A minimal dashboard foundation built with SvelteKit, Svelte 5, TypeScript and Tailwind CSS.

## Getting started

```sh
npm ci
npm run dev
```

## Project structure

```text
src/
  lib/          # Shared application code and assets
  routes/       # Pages, layouts and global styles
  app.html      # Application shell
  app.d.ts      # Application type declarations
static/         # Public static files
```

## Development conventions

- Use `#lib/*` for shared library imports.
- Keep route-specific code in `src/routes`.
- Add reusable components under `src/lib/components` when needed.
- Introduce feature modules and state management as requirements emerge.
- Keep generated files, dependencies and secrets out of version control.

## Quality checks

```sh
npm run check
npm run lint
npm run build
```

Use `npm run format` to format the source and `npm run preview` to preview a production build.
