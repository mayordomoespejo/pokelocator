# PokéLocator

A Pokémon search and explorer app — browse, filter, compare, and save your favorites.

---

## Stack

| Layer         | Technology                                |
| ------------- | ----------------------------------------- |
| Framework     | Next.js 16 (App Router) + TypeScript 5    |
| UI            | React 19                                  |
| Styles        | Tailwind CSS v4                           |
| Data fetching | TanStack Query v5                         |
| Animations    | Framer Motion v12                         |
| State         | Zustand v5                                |
| i18n          | next-intl                                 |
| Theme         | next-themes                               |
| Icons         | Lucide React                              |
| Testing       | Vitest + Testing Library + Playwright     |
| Quality       | ESLint 9 + Prettier + Husky + lint-staged |
| Deploy        | Vercel                                    |

---

## Demo

https://pokelocator.vercel.app

---

## Features

- Browse all 1,300+ Pokemon with infinite scroll
- Debounced search with keyboard-accessible suggestions dropdown
- Filter by Pokemon type with animated chips
- Detail page with sprite, types, stats, moves, evolution chain, and species info
- Side-by-side stat comparison for any two Pokemon
- Save favorites persisted in localStorage
- Dark mode with system-preference detection and no flash on load
- Skeleton loaders for all loading states
- Error boundaries with retry UI
- PWA web manifest for installability
- Per-page metadata with OpenGraph tags
- Fully keyboard-navigable with ARIA labels and focus-visible rings
- Responsive grid from 2 columns on mobile to 6 on desktop

---

## Getting started

```bash
npm install
npm run dev
```

Open http://localhost:3000.

---

## Scripts

| Command                 | Description                 |
| ----------------------- | --------------------------- |
| `npm run dev`           | Start dev server            |
| `npm run build`         | Production build            |
| `npm run start`         | Start production server     |
| `npm run lint`          | ESLint check                |
| `npm run lint:fix`      | ESLint auto-fix             |
| `npm run format`        | Prettier format all files   |
| `npm run format:check`  | Prettier check (CI)         |
| `npm run test`          | Vitest watch mode           |
| `npm run test:run`      | Vitest single run           |
| `npm run test:coverage` | Vitest with coverage report |
| `npm run test:e2e`      | Playwright end-to-end tests |
| `npm run test:e2e:ui`   | Playwright interactive UI   |

---

## License

MIT
