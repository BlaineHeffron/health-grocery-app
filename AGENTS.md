# AGENTS.md: rules for every room working in this repo

This repo is **public**. README.md holds the binding privacy rules (summarized below); PLAN.md
has the architecture and phases.

## Setup and gates
- Node 22 (>= 22.13; `node:sqlite` is built in). `npm ci` installs everything.
- `npm run check`: `tsc` typecheck plus `biome check` (`npx biome check --write .` fixes formatting).
- `npm test`: builds to `dist/` and runs `node --test` over `dist/test/`.
- CLI: `npm run build && npm run hga -- --help`, or `docker compose run --rm hga --help`.
  Remove containers and volumes you create for testing (`docker compose -p <name> down -v`).
- `npm run it:kitchenowl` runs the integration test against a disposable KitchenOwl container.

## Adding code (parallel rooms)
- Subcommand: new `src/commands/<name>.ts` plus one line in the table in `src/commands/index.ts`.
- Schema: new `migrations/NNNN_<feature>_<what>.sql`; see `migrations/README.md`. Never edit an
  applied migration.
- Config: add the variable to `CONFIG_KEYS` in `src/config.ts` and, with an empty value, to
  `.env.example`; read it via `config.require(...)` / `config.optional(...)`.

## Privacy (binding)
- Nothing from the private health folder, no personal or health data, no secrets.
- Secrets live only in the untracked `.env`. Never commit, print or log them or any config value.
- Tracked files use `KITCHENOWL_URL`, "the private health folder" and synthetic test data, never
  real hostnames, tailnet addresses or absolute local paths.
- Never write to or restart the real KitchenOwl or touch its volume unless your task says so.
- Published ports bind to `127.0.0.1` only (no `0.0.0.0`, no host networking).

## Before every push
Run `scripts/prepush-check.sh` (base `origin/main`, override with `PREPUSH_BASE`) and push only
when it prints OK. It is deliberately not a git hook. It fails closed: on a false positive (e.g.
"Bearer" followed by a long word, or a literal assigned to a token variable), rephrase the code
or text. Never weaken the script.

## Git and PRs
- Branch from `origin/main`; open PRs to `main`.
- The reviewer merges with a merge commit, only after posting APPROVED for the exact head SHA.
- No force-push, no squash, no history rewrites of pushed branches.
- GitHub Actions failures are expected (no billing) and are not a blocker. Do not add or fix CI.
- No sudo, no global installs, no system changes (systemd units, host config), no deploys.
