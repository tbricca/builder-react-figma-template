# Base Components

This directory contains primitive, reusable UI components.

## Rules for This Directory
- One component per file, PascalCase filename: `Button.tsx`
- All visual variants implemented as typed props
- No hardcoded content strings — everything accepted as props
- Export from `index.ts` barrel file in each subdirectory
- Co-locate tests: `Button.test.tsx` alongside `Button.tsx`

## Components to Add as Figma Degns Are Implemented
- Button (variants: primary, secondary, ghost, destructive; sizes: sm, md, lg)
- Input (variants: default, error, disabled)
- Label
- Badge (variants: default, success, warning, error)
- Card
- Avatar (sizes: sm, md, lg)
- Divider
- Spinner / Loading indicator

Add new components here as they emerge from client Figma files.
