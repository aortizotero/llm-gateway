# CLAUDE.md — LLM Gateway

## Goal

A self-hosted HTTP gateway between applications and LLM providers: one OpenAI-compatible endpoint, per-tenant keys, per-tenant monthly budgets and rate limits, provider fallback chains with circuit breakers, and a usage/cost ledger.

## Source documents (read before coding)

- `docs/PRD.md`: problem, requirements (F1–F14), metrics, milestones M1–M5.
- `docs/ARCHITECTURE.md`: stack, request lifecycle, components, data model, decisions.
- `docs/RULES.md`: engineering rules. Mandatory.
- `docs/USE_CASES.md`: B2B scenarios. Primary demo scenario: **A — a B2B company operating a fleet of AI bots for its business customers**.

## Stack (summary)

Node ≥ 24 + TypeScript with no build step (native type stripping), `hono`, `node:sqlite`, `node:test`, `fetch` without provider SDKs. Providers: Anthropic (native adapter) and Google Gemini (OpenAI-compatible endpoint). Deployed as a Docker container, not serverless (needs a long-running process).

## Conventions

- Everything in the repo is in English: docs, README, code, comments, commits.
- Secrets live in `.env` (gitignored), loaded with `node --env-file=.env`. Variables: `ANTHROPIC_API_KEY`, `GEMINI_API_KEY`, `GATEWAY_ADMIN_KEY`.
- Model prices (`config/pricing.json`) are filled from each provider's pricing page, never from memory.
- README numbers come only from `bench/chaos.ts` output.
- Personal/local notes go in `CLAUDE.local.md` (gitignored), never here.

## Status

- Docs done (PRD, ARCHITECTURE, RULES, USE_CASES).
- **M1 done**: non-streaming proxy, Anthropic + Gemini adapters, hashed tenant keys (`npm run create-key`), ledger (cost = 0 until M3 pricing). 15 tests pass; smoke-tested against both real providers.
- Known: Gemini Pro needs a paid tier (smart backup uses `gemini-3.5-flash` meanwhile). `gemini-3.8-flash` was overloaded (503) during M1.
- **M2 done**: fallback across the alias chain, circuit breaker per `provider:model` (`src/breaker.ts`), `x-gateway-provider` / `x-gateway-attempts` headers, 503 with attempt trail when every hop fails, chaos bench (`bench/chaos.ts`, results in README). 25 tests pass.
- Decision: the breaker can trip on a provider with ~30% errors. Kept as is and documented as a trade-off in the README (rejected: larger sample size = slower detection; last-resort retry of open circuits = a hung provider costs the full timeout).
- **M3 done**: pricing (`config/pricing.json` + `src/pricing.ts`, dated periods and long-context tiers), rate limits (`src/ratelimit.ts`), strict budgets via reserve → settle (`db.reserve` / `db.settle`), per-provider `maxTokensOverrun` (google = 2), admin API (`src/admin.ts`), `x-gateway-cost-usd`. 49 tests pass; smoke-tested against real providers.
- Prices last checked 2026-10-10. Gemini 3.6 Flash doubles on 2027-01-01 (already encoded). `gemini-3.5-flash` disappeared from Google's pricing page → smart backup is `gemini-3.6-flash`.
- **M4 done**: streaming (`routeStream` in `src/router.ts`, `providers/sse.ts`, `stream()` on every adapter), fallback before the first real output, `firstTokenMs` + idle timeouts, cut streams charged the full reservation (ledger 502 / 499). 62 tests pass; smoke-tested against both providers incl. client disconnect.
- Gotcha: when smoke-testing streams by hand, parse SSE with `src/providers/sse.ts`. A naive split-by-line client drops lines cut across network chunks (caused a false "gateway drops chunks" alarm in M4).
- **M5 done**: `/healthz` + `/readyz`, Dockerfile + `.dockerignore` + `.gitattributes`, README rewritten for a senior AI manager audience (problem → results → decisions → lessons from real providers → build vs. buy → scale roadmap; technical detail below). No hosted demo, by decision. Image verified: builds (338 MB), runs as `node`, HEALTHCHECK healthy, 8 security headers, real request served, keys + ledger survive a container restart via the `/data` volume. 63 tests pass.
- 2026-10-28: `timeouts` raised to `perHopMs` 120000 / `firstTokenMs` 60000 (were 30000 / 15000) for batch work from `ecom-growth-agents` (E4 analysts read ~15k tokens and take 20–40 s; at 30 s, timeouts tripped every breaker and took down whole runs). The old values suit chat bots; per-alias timeouts would let both coexist.
- Audience: the repo exists to show reasoning to hiring managers for senior AI roles. Keep the README's top half decision-oriented; technical detail goes below or in `docs/`.

## Capas de arquitectura

Revisión 2026-10-10 contra el checklist de 13 capas de `~/CLAUDE.md`. ✅ cubierta · ⚠️ parcial · ❌ falta · N/A no aplica. Actualizar al cerrar cada cambio de arquitectura.

| Capa | Estado | Nota |
|---|---|---|
| 1 Front end | N/A | gateway HTTP sin UI |
| 2 APIs/backend | ✅ | OpenAI-compatible, streaming, admin, fallback de proveedores |
| 3 DB/storage | ⚠️ | SQLite WAL en volumen `/data`, sin backup |
| 4 Auth/permisos | ✅ | keys por tenant con hash, admin con `timingSafeEqual` |
| 5 Hosting/deploy | ⚠️ | Dockerfile listo; sin deploy público por decisión |
| 6 Cloud/compute | ✅ | `node:24-slim` como usuario `node` |
| 7 CI/CD + git | ⚠️ | git con remoto, 63 tests sin CI que los corra |
| 8 Seguridad/RLS | ✅ | security headers, `bodyLimit` 1 MB, budgets reserve→settle |
| 9 Rate limiting | ✅ | RPM/TPM por tenant + presupuesto mensual |
| 10 Caching/CDN | N/A | proxy de respuestas no cacheables |
| 11 Load balancing/scaling | ⚠️ | circuit breakers, pero una instancia y estado en memoria |
| 12 Errores/logs | ⚠️ | log JSON por request, sin agregador ni alertas |
| 13 Availability/recovery | ✅ | `/healthz`, `/readyz`, `HEALTHCHECK`, fallback; falta backup del SQLite |

**Siguiente: GitHub Actions con `npm test` (el repo es portafolio, CI verde suma).**
