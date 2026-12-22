---
bootstrapped_at: 2026-12-22T20:58:07Z
starter_id: 10x-astro-starter
starter_name: "10x Astro Starter (Astro + Supabase + Cloudflare)"
project_name: party-quiz
language_family: js
package_manager: npm
cwd_strategy: git-clone
bootstrapper_confidence: first-class
phase_3_status: ok
audit_command: "npm audit --json"
---

## Hand-off

```yaml
starter_id: 10x-astro-starter
package_manager: npm
project_name: party-quiz
hints:
  language_family: js
  team_size: solo
  deployment_target: cloudflare-pages
  ci_provider: github-actions
  ci_default_flow: auto-deploy-on-merge
  bootstrapper_confidence: first-class
  path_taken: standard
  quality_override: false
  self_check_answers: null
  has_auth: true
  has_payments: false
  has_realtime: true
  has_ai: false
  has_background_jobs: false
```

### Why this stack

Solo autor buduje w ok. 3 tygodnie po godzinach quiz na żywo z logowaniem prowadzącego i jednoczesną rozgrywką graczy, a kod pisze głównie agent AI. 10x Astro Starter (Astro, React, TypeScript, Tailwind, Supabase, Cloudflare) jest stackiem rekomendowanym przez kurs dla aplikacji webowej w JavaScript/TypeScript i spełnia wszystkie cztery kryteria przyjazności dla agentów AI. Daje od razu logowanie autora i bazę danych, a aktualizacje na żywo realizowane przez odpytywanie serwera nie wymagają stale działającego serwera ani gniazd. Stan gry trzeba więc trzymać w bazie, a nie w pamięci serwera. Pewność bootstrappera to first-class, czyli możliwe są pojedyncze ręczne kroki. Wdrożenie na Cloudflare Pages i CI na GitHub Actions z auto-deployem po merge to domyślne ustawienia startera.

## Pre-scaffold verification

| Signal      | Value                                                        | Severity | Notes                                                                                          |
| ----------- | ------------------------------------------------------------ | -------- | ---------------------------------------------------------------------------------------------- |
| npm package | not run                                                      | n/a      | `cmd_template` starts with `git clone`; no npm package name to resolve                         |
| GitHub repo | przeprogramowani/10x-astro-starter last pushed 2026-10-29    | fresh    | from card.docs_url; `gh` CLI not installed, queried `api.github.com` directly via curl instead |

## Scaffold log

**Resolved invocation**: `git clone https://github.com/przeprogramowani/10x-astro-starter .bootstrap-scaffold && cd .bootstrap-scaffold && npm install`
**Strategy**: git-clone
**Exit code**: 0
**Files moved**: 51 files (excluding `node_modules/`) in 22 top-level entries
**Conflicts (.scaffold siblings)**: CLAUDE.md.scaffold
**.gitignore handling**: moved silently (absent in cwd)
**.bootstrap-scaffold cleanup**: deleted (cloned `.git/` removed before move-up; nothing under `context/` in the scaffold)

Notes:

- `npm install`: added 635 packages (636 audited) in ~1m.
- npm warned that 2 packages have install scripts not yet covered by `allowScripts`: `esbuild@0.28.2` and `workerd@1.20261023.1`. Review with `npm install-scripts ls` and approve with `npm install-scripts approve <pkg>` if the local dev server or build fails.
- Toolchain mismatch (informational): the starter's `.nvmrc` pins Node `26.13.0` (registry card says `node 22`); the local Node is `v24.24.0`.
- The starter ships its own `AGENTS.md` (no conflict, moved as-is) and `CLAUDE.md`. The existing project `CLAUDE.md` was preserved; the starter's version is at `CLAUDE.md.scaffold`.

## Post-scaffold audit

**Tool**: `npm audit --json` (exit code 1 — vulnerabilities present; informational only)
**Summary**: 2 CRITICAL, 6 HIGH, 14 MODERATE, 0 LOW (22 total across 780 dependencies: 347 prod, 294 dev, 157 optional)
**Direct vs transitive**: 0/1/3/0 direct of total 2/6/14/0 (CRITICAL/HIGH/MODERATE/LOW). Direct packages affected: `wrangler` (HIGH), `astro`, `eslint`, `typescript-eslint` (MODERATE). All findings report a fix available.

#### CRITICAL findings

- `cross-spawn` (transitive, range 7.0.0 – 7.1.0) — GHSA advisories 1250823, 1251546, 1251581: command injection / argument injection on Windows when spawning batch files or non-plain command names. Fix available.
- `vite` (transitive, range 8.3.0 – 8.3.6) — advisory 1253290: network-exposed development server permits remote code execution. Fix available.

#### HIGH findings

- `wrangler` (direct, 3.108.0 – 4.170.0) — via `miniflare`. Fix available.
- `miniflare` (transitive, 3.20250204.0 – 5.20261129.0-beta) — via `ws`. Fix available.
- `@cloudflare/vite-plugin` (transitive, 0.0.7 – 1.72.0 and 2.0.0 betas/rc) — via `miniflare`, `wrangler`, `ws`. Fix available.
- `ws` (transitive, 8.0.0 – 8.22.2) — advisory 1251030: memory exhaustion DoS via unbounded automatic pong responses. Fix available.
- `domutils` (transitive, <=4.0.2) — advisories 1254456–1254460: CPU exhaustion / quadratic time / call-stack overflow on deeply nested documents. Fix available.
- `css-select` (transitive, <=6.0.0) — via `css-what`, `domutils`. Fix available.

#### MODERATE findings

- `astro` (direct, range `*`) — advisories 1246685 (XSS via attribute injection in dynamic tag names), 1246686 (`@astrojs/node` image endpoint can read files from a case-variant sibling of the output directory on case-sensitive filesystems), and via `svgo`. Fix available.
- `eslint` (direct, 10.0.0-alpha.0 – 10.14.0) — via `minimatch`. Fix available.
- `typescript-eslint` (direct, <=8.72.2) — via `@typescript-eslint/*`. Fix available.
- `@typescript-eslint/eslint-plugin`, `@typescript-eslint/parser`, `@typescript-eslint/type-utils`, `@typescript-eslint/typescript-estree`, `@typescript-eslint/utils` (transitive, 6.16.0 – 8.72.2) — via `minimatch`. Fix available.
- `@eslint/config-array` (transitive, 0.23.0 – 0.23.5) — via `minimatch`. Fix available.
- `minimatch` (transitive, 7.0.0 – 11.0.7) — advisories 1244623 (DoS via globparts amplification), 1251034 (`minimatch.escape()` output mismatch). Fix available.
- `semver` (transitive, 6.0.0 – 6.3.1 and 7.0.0 – 7.8.5) — advisories 1253088, 1253089: ReDoS in range parsing. Fix available.
- `css-what` (transitive, 2.0.0 – 8.0.0) — advisories 1252497–1252499: CSS structural-delimiter injection, call-stack overflow on deeply nested selectors / ASTs. Fix available.
- `postcss-selector-parser` (transitive, 7.0.0 – 7.1.7) — advisory 1254466: quadratic complexity in selector parsing. Fix available.
- `svgo` (transitive, >=2.0.0) — via `css-select`, `css-what`. Fix available.

#### LOW / INFO findings

None.

## Hints recorded but not acted on

| Hint                    | Value                |
| ----------------------- | -------------------- |
| bootstrapper_confidence | first-class          |
| quality_override        | false                |
| path_taken              | standard             |
| self_check_answers      | null                 |
| team_size               | solo                 |
| deployment_target       | cloudflare-pages     |
| ci_provider             | github-actions       |
| ci_default_flow         | auto-deploy-on-merge |
| has_auth                | true                 |
| has_payments            | false                |
| has_realtime            | true                 |
| has_ai                  | false                |
| has_background_jobs     | false                |

## Next steps

Next: a future skill will set up agent context (CLAUDE.md, AGENTS.md). For now, your project is scaffolded and verified — happy hacking.

Useful manual steps in the meantime:
- `git init` (if you have not already) to start your own repo history.
- Review any `.scaffold` siblings the conflict policy created and decide which version of each file to keep (`CLAUDE.md` vs `CLAUDE.md.scaffold`).
- Address audit findings per your project's risk tolerance — the full breakdown is in this log.
