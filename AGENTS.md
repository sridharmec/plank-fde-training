# WorkBot

WorkBot is a Next.js application built during the Plank AI FDE course.

## Commands

- `nvm use`: select the project's Node.js version.
- `pnpm install`: install dependencies.
- `pnpm dev`: run the development server.
- `pnpm check`: run lint, formatting, type checking, and the production build.

## Conventions

- Use the App Router under `src/app` and shared code under `src`.
- Prefer Server Components; add client components only when needed.
- Centralize environment-variable access in `src/lib/config.ts`.
- Keep changes focused and run `pnpm check` before opening a pull request.
