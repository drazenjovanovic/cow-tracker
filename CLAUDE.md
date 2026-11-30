# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Local dev
cp .env.example .env
php bin/setup.php                            # idempotent: creates storage dirs, runs migrations, creates first admin
composer serve                               # php -S localhost:8000 -t public public/index.php

# Tests
composer install                             # first time only (dev deps)
composer test                                # all suites
vendor/bin/phpunit --testsuite Unit          # no DB needed
vendor/bin/phpunit --testsuite Integration   # requires MySQL (auto-creates cow_tracker_test)
vendor/bin/phpunit tests/Unit/Core/ValidatorTest.php   # single file

# Docker
docker compose up -d
docker compose exec app php bin/setup.php
docker compose exec app php bin/migrate.php             # pending migrations
docker compose exec app php bin/migrate.php --status
docker compose exec app php bin/migrate.php --rollback
docker compose logs -f app

# Mail worker (only needed with MAIL_ASYNC=true)
docker compose exec app php bin/mail-worker.php --loop
```

## Architecture

No framework. All wiring is explicit in `AppFactory::create()` — it is the composition root; there is no IoC container. `Application::run()` owns the request lifecycle: session start → router dispatch → error handling → security headers.

**Request path:** `public/index.php` → `AppFactory::create()` → `Application::run()` → `Router::dispatch()` → global middleware stack → route-specific middleware stack → controller.

**Middleware stacks** are plain arrays assembled in `AppFactory` and passed per-route in `config/routes.php`:
- Global (all routes): `LoggingMiddleware`, `CsrfMiddleware`
- `$guest` / `$member` / `$verified` / `$adminOnly` — route-level, applied in order

**Config** — `Config::load()` reads `.env` and merges `config/config.php`. All env-var reading and type-casting is centralised in typed config objects under `src/Core/Config/` (`AppConfig`, `DatabaseConfig`, `LogConfig`, `MailConfig`, `RateLimitConfig`). Services receive a single typed config object, not raw strings.

**Database** — `Database::execute()` auto-detects PHP types: `int` → `PARAM_INT`, `null` → `PARAM_NULL`, else `PARAM_STR`. Use it for all queries; never manual `bindValue`. Queries over 100ms are auto-logged as `WARNING`.

**Validation** — use `Validator::make($request->post, [...rules...])` directly in controllers. Returns `field => first error` or empty array. No form-request objects.

**Event tracking** — all writes go through `ActivityLogger`. It swallows write failures (logs them, never throws). Only Pages A and B produce `view-page` events.

**Mail** — `Mailer` sends synchronously; `QueueMailer` inserts into `mail_queue`. `AppFactory` selects which one based on `MAIL_ASYNC`. The `worker` service in `docker-compose.yml` runs `bin/mail-worker.php --loop`.

**Migrations** — numbered files in `database/migrations/` returning `['up' => [...sql], 'down' => [...sql]]`. Never edit a migration that has run; add a new one instead.

## Testing approach

Unit tests use `ArraySession`, a hand-rolled `UserRepositoryInterface` fake, and `NullLogger` — no real DB, no HTTP. Integration tests auto-create `cow_tracker_test`, run all migrations once, and wrap each test in a rolled-back transaction. Tests skip automatically if MySQL is unreachable. Set `TEST_DB_NAME` env var to override the test database name.
