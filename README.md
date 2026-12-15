# Business Match

## Wymagania

- Node.js
- pnpm (`12.x`)
- Docker + Docker Compose

## Pierwsze uruchomienie

1. Skopiuj plik ze zmiennymi środowiskowymi i w razie potrzeby dostosuj wartości:

```bash
cp .env.example .env
```

2. Zainstaluj zależności:

```bash
pnpm install
```

3. Uruchom infrastrukturę (PostgreSQL + Redis):

```bash
docker compose up -d
```

4. Uruchom aplikacje w trybie deweloperskim:

```bash
pnpm dev
```

## Komendy

### Rozwój (dev)

```bash
# Uruchomienie całego monorepo (API + Web) równolegle
pnpm dev

# Tylko API (NestJS)
pnpm dev:api

# Tylko Web (React + Vite)
pnpm dev:web
```

### Budowanie i sprawdzanie kodu

```bash
# Zbudowanie wszystkich aplikacji
pnpm build

# Linting całego projektu
pnpm lint

# Sprawdzenie typów TypeScript
pnpm typecheck
```

### Baza danych (`@repo/db`)

```bash
# Generowanie migracji Drizzle
pnpm --filter @repo/db db:generate

# Uruchomienie migracji
pnpm --filter @repo/db db:migrate

# Drizzle Studio
pnpm --filter @repo/db db:studio
```

### Docker

```bash
# Start usług w tle
docker compose up -d

# Zatrzymanie usług
docker compose down

# Zatrzymanie usług i usunięcie wolumenów (reset bazy)
docker compose down -v
```

## Spec-Driven Development (Spec Kit + Google Antigravity)

Projekt korzysta z **GitHub Spec Kit** skonfigurowanego pod **Google Antigravity** (`.specify/`, `.agents/skills/`, `AGENTS.md`). Pozostałe osoby w zespole **nie muszą** instalować `specify-cli` lokalnie – wystarczy `git pull`.

### Wymagania dla zespołu (macOS / Windows)
- **Google Antigravity** (IDE v2.0.0+ lub CLI v1.0.0+)
- **Python 3.11+** (używany przez cross-platformowe skrypty pomocnicze w `.specify/scripts/python/`)

### Jak tworzyć nową funkcjonalność
1. Upewnij się, że masz aktualnego `develop` (`git checkout develop && git pull`).
2. Otwórz czat w Google Antigravity i przejdź przez cykl:
   - `/speckit-specify <opis funkcjonalności>` – tworzy branch oraz `specs/<id>-<nazwa>/spec.md` (w 7-osobowym zespole warto podać numer z GitHub Issue, np. `042`, aby uniknąć kolizji numeracji)
   - `/speckit-clarify` – (opcjonalnie) agent dopytuje o niejasności w specyfikacji
   - `/speckit-plan` – tworzy plan techniczny `plan.md`
   - `/speckit-tasks` – generuje listę zadań `tasks.md`
   - `/speckit-implement` – implementuje kod krok po kroku zgodnie z `tasks.md`
   - `/speckit-converge` – (opcjonalnie) weryfikuje kompletność wdrożenia względem specyfikacji
3. Przed otwarciem PR uruchom lokalnie:

```bash
pnpm typecheck && pnpm lint && pnpm test && pnpm build
```
