# Credit Card Perks

An app for tracking how much of my credit cards' perks/credits I've used. Both the available perks and their usage are entered manually for now; don't add card issuer integrations or automatic imports unless asked.

## Architecture

pnpm workspace, TypeScript and ESM throughout:

- `apps/ui` (`ui`): React 19 + Vite frontend, styled with Tailwind CSS v4
- `apps/api` (`api`): Fastify REST API
- `apps/db` (`db`): Drizzle ORM schema and access for Postgres

Data flows `ui` → oRPC → `api` → Drizzle → Postgres. The UI talks to the backend only through the oRPC client, and never touches the database directly. Zod is available at the root for validation.

**Current state:** early scaffolding. `ui` is a hello-world page; `api` and `db` contain only a `package.json`. Update this section as they get built.

## Commands

Run from the repo root:

```bash
pnpm install
pnpm --filter ui dev      # Vite dev server
pnpm --filter ui build    # type-check + production build
pnpm lint                 # oxlint (lint:fix to autofix)
pnpm fmt                  # oxfmt (fmt:check to only check)
```

The `build` scripts in `api` and `db` don't work yet: neither package has `typescript` installed or a `tsconfig.json`. No test runner is set up.

Before finishing a change, run `pnpm lint`, `pnpm fmt:check`, and the build of any package you touched that has a working one.

## Things to know

- **Prerelease libraries:** oRPC is pinned to a 2.0 beta and Drizzle (ORM and Kit) to a 1.0 release candidate. Much of the documentation and examples online covers oRPC v1 and Drizzle 0.x, so check the installed types in `node_modules` before relying on an API. Keep `@orpc/*` packages on the same version as each other, and likewise `drizzle-orm` and `drizzle-kit`.
- **React Compiler is enabled:** don't add `useMemo`, `useCallback`, or `memo` by default.
- **Tailwind v4 is configured in CSS:** there is no `tailwind.config.js`; theme customization goes in `apps/ui/src/index.css`.
- **`erasableSyntaxOnly` and `verbatimModuleSyntax` are on in `ui`:** no enums, namespaces, or constructor parameter properties, and use `import type` for types.
- **Linting and formatting use oxlint and oxfmt**, not ESLint or Prettier.
