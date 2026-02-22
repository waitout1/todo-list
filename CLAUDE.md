# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **Next.js 16 with React 19** web application using the App Router pattern. It's a TypeScript project configured with ESLint and standard Next.js conventions. The app structure follows Next.js 13+ app directory conventions.

## Quick Start Commands

### Development
```bash
npm run dev          # Start dev server at http://localhost:3000
```

### Building & Deployment
```bash
npm run build        # Create production build
npm run start        # Run production server (requires build first)
```

### Linting & Code Quality
```bash
npm run lint         # Run ESLint on the codebase
npm run lint -- --fix # Fix linting issues automatically
```

## Architecture

### Directory Structure
- **`src/app/`** - Next.js App Router pages and layouts
  - `page.tsx` - Home page (main entry point)
  - `layout.tsx` - Root layout wrapper with fonts and metadata
  - `globals.css` - Global styles
  - `page.module.css` - CSS modules for page styling
- **`public/`** - Static assets (images, SVGs)
- **`next.config.ts`** - Next.js configuration
- **`tsconfig.json`** - TypeScript configuration
- **`eslint.config.mjs`** - ESLint configuration

### Tech Stack
- **Framework**: Next.js 16.1.6
- **Runtime**: React 19.2.3
- **Language**: TypeScript 5 (strict mode enabled)
- **Styling**: CSS Modules
- **Linting**: ESLint 9 with Next.js defaults
- **Fonts**: Geist (via Google Fonts)

### Path Aliases
The project uses TypeScript path aliases:
- `@/*` → `./src/*`

Use these when importing from the src directory for cleaner imports.

### Layout & Component Pattern
- Root layout (`src/app/layout.tsx`) provides the HTML structure, metadata, and font variables
- All pages render as children of this layout
- CSS modules are colocated with components (e.g., `page.module.css` with `page.tsx`)

## Development Notes

### TypeScript Configuration
- Target: ES2017
- Strict mode: Enabled
- JSX: react-jsx
- Module resolution: bundler

### ESLint Configuration
Uses Next.js recommended configs:
- **nextVitals**: Core Web Vitals best practices
- **nextTs**: TypeScript support
- Ignores: `.next/`, `out/`, `build/`, `next-env.d.ts`

### Next.js Features
- App Router (no Pages Router)
- Server Components by default (use `'use client'` for client-side code)
- Next Image component for optimized image loading
- Built-in ESLint and TypeScript support

## Common Tasks

### Adding a New Page
1. Create a new directory under `src/app/` (e.g., `src/app/about/`)
2. Add a `page.tsx` file with a default export component
3. Optionally add a `page.module.css` for styling
4. Optionally create a `layout.tsx` for page-specific layout

### Adding Client-Side Interactivity
Use `'use client'` directive at the top of the file:
```tsx
'use client';

export default function Component() {
  // This component and its imports run in the browser
}
```

### Styling Components
- Use CSS Modules by default (import `.module.css` files)
- Global styles in `src/app/globals.css` (imported in root layout)
- Avoid inline styles; use CSS classes

### Running a Single File Check with ESLint
```bash
npm run lint -- src/app/page.tsx
```

## Skills

커스텀 검증 및 유지보수 스킬은 `.claude/skills/`에 정의되어 있습니다.

| Skill | Purpose |
|-------|---------|
| `verify-implementation` | 프로젝트의 모든 verify 스킬을 순차 실행하여 통합 검증 보고서를 생성합니다 |
| `manage-skills` | 세션 변경사항을 분석하고, 검증 스킬을 생성/업데이트하며, CLAUDE.md를 관리합니다 |

## Design
Use the monet MCP to improve my page design. Fetch the component code directly and create it, then customize the colors and copy to match this project.