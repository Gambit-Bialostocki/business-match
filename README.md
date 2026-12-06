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
