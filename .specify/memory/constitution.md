# Business Match Constitution

## Core Principles

### I. Clean Code & Single Responsibility Principle (NON-NEGOTIABLE)
Every module, class, React component, hook, and function MUST follow the Single Responsibility Principle (SRP): it has one clearly defined reason to change and does one job well.
- Apply solid software engineering practices across the codebase: SOLID, KISS, DRY (without premature abstraction), explicit error handling, clear naming, and small cohesive units.
- Keep NestJS controllers and Socket.IO gateways thin (routing, validation, auth, response mapping only); delegate business logic to dedicated services and data access to clear persistence layers.
- Keep React components focused on presentation or a single interaction; extract non-trivial state, data fetching, and side effects into dedicated hooks or helper modules.
- Avoid "god files", giant utility bags, and side-effect-heavy functions; refactor when a unit takes on a second responsibility.

### II. Shared Contracts & Strict Type Safety
All types, DTOs, validation schemas, enums, and Socket.IO event payloads shared between backend and frontend MUST live in `packages/shared` (`@repo/shared`).
- Duplicating API or event contracts between `apps/api` and `apps/web` is prohibited.
- TypeScript MUST remain strict: `any` is prohibited (use `unknown` with proper narrowing or explicit types).
- Every change MUST pass `pnpm typecheck` across the entire monorepo.

### III. Schema-First Database Discipline
All PostgreSQL table definitions, relations, and migrations MUST live exclusively in `packages/db` (`@repo/db`) using Drizzle ORM.
- Every schema modification MUST include a generated migration (`pnpm --filter @repo/db db:generate`); manual ad-hoc schema edits outside migrations are prohibited.
- Application code in `apps/api` accesses the database only through `@repo/db` exports.

### IV. Verification & Test Discipline
Code is not done until automated checks pass locally and in CI.
- Before completing any task or opening a PR, the following checks MUST pass:
  - `pnpm typecheck`
  - `pnpm lint`
  - `pnpm test`
  - `pnpm build`
- New business logic in `apps/api` MUST include unit tests (Vitest); new HTTP endpoints or critical flows MUST include end-to-end tests (Vitest + Supertest).
- UI changes in `apps/web` MUST handle loading, empty, and error states gracefully and remain responsive.

### V. Spec-Driven Delivery & Scope Control
Every new feature, API/schema change, or significant refactor MUST start from a versioned specification in `specs/<id>-<name>/` (`spec.md` → `plan.md` → `tasks.md`).
- When implementation reveals a gap or change in requirements, update the specification/plan first, then update code.
- Keep changes scoped to the active `tasks.md`; avoid unrelated drive-by refactors in feature PRs.

### VI. Cross-Platform & Team Consistency
The project is developed by a 7-person team working across macOS and Windows.
- All scripts, tooling, and commands MUST be OS-agnostic (`pnpm`, Node.js, Python 3.11+, Docker Compose). OS-specific shell tricks in `package.json` scripts are prohibited.
- Repository line endings MUST remain `LF` (enforced via `.gitattributes`).
- Secrets and credentials MUST NEVER be committed; every new environment variable MUST be documented in `.env.example`.
- Code, identifiers, endpoints, schema names, and commit messages MUST be written in English.

## Technology Stack & Architecture Constraints

Monorepo managed with `pnpm` (`12.x`, ESM `"type": "module"`) and TypeScript:
- `apps/api` (`@repo/api`): NestJS 12 (Express), Socket.IO (real-time), BullMQ + `ioredis` (queues), Vitest + Supertest, Oxlint + Prettier.
- `apps/web` (`@repo/web`): React 19, Vite 8, Tailwind CSS 4, `socket.io-client`, ESLint.
- `packages/db` (`@repo/db`): Drizzle ORM, PostgreSQL (`pg`), `drizzle-kit`.
- `packages/shared` (`@repo/shared`): Shared domain types, DTOs, and contracts.
- Local infrastructure: Docker Compose (`PostgreSQL` + `Redis`).

## Development Workflow & Quality Gates

- One feature = one branch = one Pull Request.
- To avoid numbering collisions across 7 parallel developers, coordinate feature numbers via issue tracker IDs (e.g., `042-company-profile` for Issue `#42`).
- For medium and large features, review `spec.md` and `plan.md` before starting full implementation.
- Small bugfixes and trivial UI tweaks do not require the full SDD ceremony, but still MUST obey all Core Principles and pass all quality gates.

## Governance

This Constitution supersedes ad-hoc conventions and serves as the authoritative baseline for all human and AI-assisted contributions.
- All Pull Requests and code reviews MUST verify compliance with Core Principles (including SRP, shared contracts, migrations, and passing quality gates).
- Any deliberate exception or added complexity MUST be explicitly justified in `plan.md` or the PR description.
- Amendments to this Constitution require a PR reviewed by the team, a semantic version bump (`MAJOR` for breaking principle changes, `MINOR` for new/expanded principles, `PATCH` for clarifications), and an updated `Last Amended` date.
- Use `AGENTS.md` for runtime commands and day-to-day agent workflow guidance.

**Version**: 1.0.0 | **Ratified**: 2026-12-15 | **Last Amended**: 2026-12-15
