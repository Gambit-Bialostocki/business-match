# Business Match – Agent Instructions

## Przegląd projektu
Monorepo `pnpm` (`apps/api`, `apps/web`, `packages/db`, `packages/shared`) w TypeScript (ESM).
Pełne zasady architektoniczne i jakościowe znajdują się w `.specify/memory/constitution.md` – zawsze respektuj ten plik.

## Zasady ogólne pisania kodu
- Stosuj **dobre praktyki programistyczne** (SOLID, KISS, DRY bez przedwczesnej abstrakcji, czytelne nazewnictwo, jawna obsługa błędów).
- Pisz kod zgodnie z zasadą **Single Responsibility Principle (SRP)**: każdy moduł, klasa, serwis, komponent React, hook i funkcja powinny mieć jedną jasno określoną odpowiedzialność.
- Trzymaj kontrolery NestJS i gatewaye Socket.IO cienkie – logika biznesowa należy do serwisów.
- Kontrakty współdzielone między API a Webem umieszczaj wyłącznie w `@repo/shared` (zakaz duplikowania typów).
- Zakaz używania `any` w TypeScript oraz hardcodowania sekretów (nowe zmienne dodawaj do `.env.example`).

## Podstawowe komendy
- Instalacja zależności: `pnpm install`
- Start infrastruktury (Postgres + Redis): `docker compose up -d`
- Dev (wszystko): `pnpm dev` | API: `pnpm dev:api` | Web: `pnpm dev:web`
- Weryfikacja przed zakończeniem zadania:
  - `pnpm typecheck`
  - `pnpm lint`
  - `pnpm test`
  - `pnpm build`
- Migracje bazy (`@repo/db`):
  - `pnpm --filter @repo/db db:generate`
  - `pnpm --filter @repo/db db:migrate`

## Workflow Spec-Driven Development (Spec Kit)
Projekt używa GitHub Spec Kit (`--integration agy`, `--script py`). Dla nowych funkcjonalności używaj skilli `/speckit-*`:
1. `/speckit-specify` – tworzenie `spec.md`
2. `/speckit-clarify` – doprecyzowanie niejasności przed planowaniem
3. `/speckit-plan` – tworzenie `plan.md`
4. `/speckit-tasks` – rozbicie na `tasks.md`
5. `/speckit-implement` – implementacja krok po kroku
6. `/speckit-converge` – weryfikacja zgodności kodu ze specyfikacją

## Cross-platform (macOS + Windows)
Zespół liczy 7 osób na różnych systemach operacyjnych (macOS, Windows). Używaj wyłącznie komend niezależnych od OS (`pnpm`, Node.js, Python 3.11+, Docker) i pilnuj końców linii `LF`.
