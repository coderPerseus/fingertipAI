# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Turborepo monorepo using pnpm for package management. The project appears to be in transition - the git status shows deleted Next.js apps (`docs` and `web`) that are mentioned in the README but no longer exist in the filesystem.

## Project Structure

- **Root**: Turborepo configuration with pnpm workspace
- **apps/extension/**: Empty directory (possibly for future browser extension)
- **packages/ui/**: React component library with shared UI components
- **packages/typescript-config/**: Shared TypeScript configurations

## Development Commands

All commands should be run from the repository root using pnpm:

### Core Commands
- `pnpm dev` - Start development servers for all packages
- `pnpm build` - Build all packages and apps
- `pnpm lint` - Run linting across all packages
- `pnpm check-types` - Run TypeScript type checking
- `pnpm format` - Format code using Prettier

### Package-Specific Commands
Use Turborepo filters to target specific packages:
- `pnpm build --filter=@repo/ui` - Build only the UI package
- `pnpm dev --filter=@repo/ui` - Develop only the UI package

### UI Package Specific
- `pnpm --filter=@repo/ui generate:component` - Generate new React component using Turbo generator

## Architecture Notes

### Monorepo Setup
- Uses Turborepo for build orchestration and caching
- PNPM workspaces for dependency management
- Tasks defined in `turbo.json` with dependency graphs

### Shared Packages
- **@repo/ui**: React component library using TypeScript
  - Components export from `src/*.tsx` files
  - Uses "use client" directive for Next.js compatibility
  - TypeScript config extends `@repo/typescript-config/react-library.json`
- **@repo/typescript-config**: Centralized TypeScript configurations
  - Base config with strict settings and ES2022 target
  - React library specific config for UI components

### Development Environment
- Node.js >= 18 required
- Uses pnpm 9.0.0 as package manager
- TypeScript 5.9.2 with strict mode enabled
- Prettier for code formatting

## Important Notes

- The project structure indicates recent cleanup - many app directories were deleted
- The `apps/extension` directory exists but is empty
- Always use pnpm (not npm or yarn) for package management
- When adding new components to @repo/ui, follow existing patterns in `src/` directory