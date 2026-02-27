# Project Overview

Greenfield client application built by the agency using Builder.io Fusion.
Figma is the single source of truth for all UI and layout.

Do not invent UI, add decorative elements, or make layout decisions
that are not grounded in the Figma export.

## Stack
- **Frontend**: React 18 + React Router 6 (SPA) + TypeScript + Vite
- **Backend**: Express server integrated with Vite dev server
- **Styling**: TailwindCSS 3 + CSS custom properties for design tokens
- **UI Library**: Radix UI primitives + Lucide React icons
- **Testing**: Vitest
- **Validation**: Zod

## Project Structure

```
client/                   # React SPA frontend
├── pages/                # Route components (Index.tsx = home)
├── components/ui/        # Pre-built UI component library (Radix-based)
├── App.tsx               # App entry point with SPA routing setup
└── global.css            # TailwindCSS 3 theming and global styles

server/                   # Express API backend
├── index.ts              # Main server setup
└── routes/               # API handlers

shared/                   # Types shared by client and server
└── api.ts                # Shared API interfaces

components/base/          # Custom primitive components from Figma
styles/tokens.css         # Design tokens (CSS custom properties)
```

## Commands

### File-scoped (prefer these for faster feedback loops)
- `pnpm tsc --noEmit` — type-check without building
- `pnpm vitest --run path/to/file.test.tsx` — run a single test file
- `pnpm prettier --write path/to/file.tsx` — format a single file

### Project-wide
- `pnpm dev` — start dev server (always use this; never run `pnpm build` in agent sessions)
- `pnpm test` — run all Vitest tests
- `pnpm typecheck` — full TypeScript validation

## File Conventions
- Components: PascalCase filenames — `Button.tsx`, `HeroSection.tsx`
- Pages: PascalCase in `/client/pages/` — `Index.tsx`, `AboutUs.tsx`
- Tokens: CSS custom properties in `/styles/tokens.css` — always use tokens, never raw hex
- Exports: named exports from `index.ts` barrel files, no default exports
- Tests: co-located with components — `Button.test.tsx` alongside `Button.tsx`

## Path Aliases
- `@/*` — client folder
- `@shared/*` — shared folder

## Do
- Use `cn()` utility (clsx + tailwind-merge) for conditional class names
- Reference design tokens from `/styles/tokens.css` instead of hardcoding values
- Use Radix UI components from `/client/components/ui/` before creating new ones
- Keep components small — break complex UI into multiple files
- Use `import { X } from 'library'` — never import entire libraries

## Don't
- Hardcode colors, spacing, or font values — use tokens or Tailwind classes
- Recreate components that already exist in `/client/components/ui/`
- Add heavy dependencies without approval
- Use `any` type in TypeScript
- Use absolute positioning for page layout (only for overlays explicitly in Figma)

## PR Checklist
- `pnpm typecheck` passes with no errors
- No hardcoded hex colors — all colors reference tokens
- No horizontal overflow at any viewport width
- All images have explicit width, height, and alt attributes
