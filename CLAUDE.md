# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project state

This is a PHP-based backend for holding library items, in early/skeleton form:

- `public/index.php` — the only PHP file in the project and the current web entry point. It's a stub (echoes `Yep.`, with a `phpinfo()` debug branch behind `$_GET['info']`).
- `src/` — exists but is currently empty; this is where application code is expected to live as the project grows.
- No `composer.json`, dependency manager, test framework, or linter has been set up yet. Do not assume Composer, PHPUnit, or a specific framework are in use — check for their config files before relying on them, since this section will go stale as the project grows.

Given the minimal state, there are no established architectural patterns to follow yet — when adding the first real code, check with the user on structure/framework preferences rather than assuming conventions from a typical PHP project.

## Development environment

The dev stack is Docker Compose-based: a `php` service (FrankenPHP, PHP 8.5, built from `docker/php/Dockerfile`) serving `public/` over HTTPS via Caddy's `tls internal`, and a `postgres` service (Postgres 17). Full setup/teardown steps, including the remote-host-vs-local-machine split for HTTPS trust, are in `readme.md`.

Common commands (run from the repo root, on whichever host runs Docker):
- `docker compose up -d --build` — build and start the stack.
- `docker compose exec php <cmd>` — run a command inside the PHP container (e.g. `sh` for a shell).
- `docker compose exec postgres psql -U library -d library` — open a psql shell.
- `docker compose logs -f php` — tail FrankenPHP/Caddy logs.
- `docker compose down` — stop the stack (`-v` also wipes the Postgres and Caddy CA volumes).

Config lives in `docker-compose.yml`, `docker/php/Dockerfile`, `docker/php/Caddyfile`, and `docker/php/conf.d/dev.ini`; environment values (DB credentials, `SERVER_NAME`) come from `.env` (copy from `.env.example`, gitignored).
