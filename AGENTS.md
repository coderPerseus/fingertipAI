# Repository Guidelines

## Project Structure & Modules
- Root: pnpm + Turborepo workspace (`apps/*`, `packages/*`).
- Apps: `apps/docs` (Next.js placeholder), `apps/extension` (extension placeholder).
- Packages: `packages/ui` (React components), `packages/typescript-config` (shared tsconfig).
- Config: `turbo.json`, `pnpm-workspace.yaml`, root `package.json`, `.gitignore`.

## Build, Test, and Dev Commands
- `pnpm dev`: Runs `turbo run dev` across the workspace. Use filters, e.g. `pnpm dev --filter=@repo/ui`.
- `pnpm build`: Runs `turbo run build` (respects task deps and cache).
- `pnpm check-types`: Type-checks via `tsc` in each package.
- `pnpm lint`: Delegates to package-level lint tasks when present.
- `pnpm format`: Prettier write for `*.ts,*.tsx,*.md`.

## Coding Style & Naming
- Language: TypeScript (ES2022 target, strict mode, NodeNext modules).
- Formatting: Prettier 3. Run `pnpm format` before commits.
- React: Use `.tsx`; components in `packages/ui/src` should be PascalCase and default-exported when singular.
- Files: kebab-case for filenames (e.g., `card.tsx`), camelCase for variables, PascalCase for types/components.
- Indentation: 2 spaces; no semicolon preference enforced by Prettier defaults.

## Testing Guidelines
- Framework: Not set up yet. Recommended: Vitest + React Testing Library.
- Location: `packages/<name>/tests` or `src/__tests__`.
- Names: `*.test.ts` / `*.test.tsx`.
- Run: add `"test"` scripts per package; CI can later wire `turbo run test`.

## Commit & Pull Request Guidelines
- Convention: Conventional Commits observed in history (e.g., `feat(create-turbo): ...`). Use `feat|fix|chore|docs|refactor|test|build` scopes.
- Messages: Short imperative subject; body explains why, not what.
- PRs: Include summary, linked issues (`Closes #123`), screenshots for UI, and scope filters used (`--filter`) if relevant.
- Checks: Ensure `pnpm build`, `pnpm check-types`, and `pnpm format` pass.

## Security & Configuration
- Node: `>=18`. Use `.env*` files per app; `turbo.json` tracks them as inputs.
- Dependencies: Prefer workspace protocol (`workspace:*`) for internal packages.
- Caching: Local by default; enable Vercel Remote Cache if collaborating.

## Quick Start
- Install: `pnpm i`
- Develop UI only: `pnpm dev --filter=@repo/ui`
- Build all: `pnpm build`
