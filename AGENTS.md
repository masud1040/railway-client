# AGENTS.md

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

## State
- Single Next.js 16.4 / React 19 app at the repo root (`src/app`). No `/frontend`, `/backend`, API routes, DB, or auth exist yet.
- `@/*` → `src/*`. Turbopack and React Compiler are enabled in `next.config.ts`.

## Commands
- `npm run dev` (Turbopack, :3000) · `npm run build` · `npm run lint`
- No test runner, formatter, or typecheck script — use `npx tsc --noEmit`.
- Lint baseline is already red: 2 errors in generated `src/components/ui/carousel.tsx` and `src/hooks/use-mobile.ts` (`react-hooks/set-state-in-effect`), plus unused `Image` in `src/app/page.tsx`. Don't rewrite generated primitives to silence it; keep your own files clean.

## UI is shadcn "base-nova" on Base UI — not Radix
- `src/components/ui/*` wraps `@base-ui/react/*`. There is no `asChild`; compose with `render` (`<Button render={<Link href="/x" />}>`).
- Primitives import `cn` from the `"cn"` npm package; `src/lib/utils.ts` only re-exports it.
- ~60 primitives already exist — compose them. `npx shadcn add …` would inject a different registry/style.
- Tailwind v4, no `tailwind.config.*`: tokens live in `src/app/globals.css` (`@theme inline` + oklch `:root`/`.dark`). Add design tokens there.
- `--font-sans: var(--font-sans)` is a self-reference; the root layout exposes `--font-geist-sans` / `--font-geist-mono`. Point `--font-sans` at the Geist variable when touching fonts, or `font-sans` silently falls back.
- `react-hot-toast` is not installed; the repo ships a Base UI toast (`src/components/ui/toast.tsx`). Pick one, don't mix.
- Icons: `lucide-react` v1.

## Env
- `.env` exists but is empty; `.gitignore` ignores `.env*`, so add `!.env.example` before committing a template.
