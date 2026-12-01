# Feature: Repository Tooling & CI

## 1. Overview

- **Purpose:** One repository containing the backend and frontend, with shared formatting, linting, commit rules, Git hooks and a GitHub Actions pipeline that checks both applications and runs full-stack e2e tests on every pull request.
- **Scope:** Root of the monorepo, `backend/`, `frontend/`. Applies to both applications.
- **Backend dependencies:** [specs/18-api-contract-fixes](../../specs/18-api-contract-fixes/spec.md) (CORS from env), [specs/19-test-infrastructure](../../specs/19-test-infrastructure/spec.md) (Mailpit, e2e profile, seeding).

## 2. Repository Layout

```
<root>/
├─ package.json            # private; npm workspaces ["backend", "frontend"]; root dev tools only
├─ package-lock.json       # single lockfile
├─ .nvmrc                  # 24 (Node 24 LTS)
├─ .editorconfig
├─ .prettierrc  .prettierignore
├─ commitlint.config.mjs
├─ .lintstagedrc.mjs
├─ .husky/  pre-commit  commit-msg  pre-push
├─ .github/
│  ├─ workflows/ci.yml
│  └─ pull_request_template.md
├─ docs/branch-protection.md
├─ backend/                # current repository contents
├─ frontend/
├─ specs/                  # backend specs (moved with the backend or kept at root)
└─ specs-frontend/
```

### 2.1 Migration From the Current Repository

- Move the current repository contents into `backend/` with `git mv` in one commit, so history is preserved (`git log --follow` works per file).
- Move `backend/package-lock.json` into the root workspace lockfile (`npm install` at the root regenerates it).
- Update paths in `CLAUDE.md`, `.claude/skills/*`, `README.md` and `docker-compose.yml` references.
- Merge commits are kept (no squash merging), so each commit in a PR must follow the commit convention.

## 3. Node & Package Manager

- Node 24 LTS (`.nvmrc`, `"engines": { "node": ">=24 <25" }`, `engine-strict=true` in `.npmrc`).
- npm workspaces. Run app scripts with `npm run <script> -w backend` / `-w frontend`.
- Root scripts: `lint`, `lint:check`, `format`, `format:check`, `typecheck`, `test`, `build` (each runs in both workspaces with `--workspaces --if-present`), `prepare` (`husky`).

## 4. Formatting (Prettier)

- One root `.prettierrc`: `{ "singleQuote": true, "trailingComma": "all" }` (matches the current backend).
- `frontend/` adds `prettier-plugin-tailwindcss` through an override for `frontend/**`.
- `.prettierignore`: build output, coverage, `frontend/src/shared/api/generated`, `playwright-report`, lockfiles.

## 5. Linting (ESLint, flat config)

- Each workspace keeps its own `eslint.config.mjs`.
- **Backend:** the existing config. Add `lint:check` (`eslint .` without `--fix`) and `typecheck` (`tsc --noEmit`). Keep `lint` (with `--fix`) for local use.
- **Frontend:**
  - `typescript-eslint` `strictTypeChecked` + `stylisticTypeChecked`
  - `eslint-plugin-react-hooks`, `eslint-plugin-react-refresh`
  - `eslint-plugin-jsx-a11y` (`recommended`)
  - `@tanstack/eslint-plugin-query`, `@tanstack/eslint-plugin-router`
  - `eslint-plugin-boundaries` with the import rules from [00-foundation](../00-foundation/spec.md), section 3
  - `eslint-plugin-testing-library` and `eslint-plugin-vitest` for `*.test.tsx`
  - `eslint-plugin-playwright` for `e2e/**`
  - `eslint-config-prettier` last
  - Ignored: `src/shared/api/generated/**`, `dist`, `coverage`. `src/shared/ui/**` (shadcn) is linted with `react-refresh/only-export-components` turned off.
- Lint warnings fail CI (`--max-warnings=0`).

## 6. Commit Convention (commitlint)

- `@commitlint/config-conventional`.
- Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.
- Scopes (optional, but must be from the list when used): `backend`, `frontend`, `specs`, `ci`, `deps`, `repo`.
- Header max 100 characters. Example: `feat(frontend): add conversion history filters`.
- Merge commits created by GitHub are ignored by commitlint (default `ignores`).

## 7. Git Hooks (Husky + lint-staged)

| Hook | Runs |
|---|---|
| `pre-commit` | `lint-staged` |
| `commit-msg` | `commitlint --edit $1` |
| `pre-push` | `npm run typecheck` and unit tests of the workspaces changed compared with `origin/main` |

- `.lintstagedrc.mjs`:
  - `backend/**/*.ts` → `eslint --fix` (backend config) + `prettier --write`
  - `frontend/**/*.{ts,tsx}` → `eslint --fix` (frontend config) + `prettier --write`
  - `*.{json,md,yml,yaml,css}` → `prettier --write`
- Hooks are installed by `npm install` at the root (`prepare` script). `HUSKY=0` is set in CI.
- Hooks are a convenience; CI re-runs the same checks, so commits made with `--no-verify` are still caught.

## 8. Frontend Scripts

| Script | Purpose |
|---|---|
| `dev` | Vite dev server (port 5173, proxy to backend) |
| `build` | `tsc -b && vite build` |
| `preview` | Serve the production build (port 4173) |
| `typecheck` | `tsc -b --noEmit` |
| `lint`, `lint:check` | ESLint with / without `--fix` |
| `test`, `test:watch`, `test:cov` | Vitest |
| `test:e2e` | Playwright |
| `api:generate` | Orval |
| `api:check` | Regenerate into a temp folder and fail if it differs from the committed client |

## 9. GitHub Actions (`.github/workflows/ci.yml`)

- **Triggers:** `pull_request` to `main`, `push` to `main`, `workflow_dispatch`.
- **Concurrency:** one run per ref; new pushes cancel the previous run on PRs.
- **Setup in every job:** `actions/checkout`, `actions/setup-node` with `node-version-file: .nvmrc` and npm cache, `npm ci` at the root, `HUSKY=0`.

| Job | Runs when | Steps |
|---|---|---|
| `changes` | always | `dorny/paths-filter` → outputs `backend`, `frontend`, `shared` (root config files) |
| `commitlint` | PRs | `commitlint --from ${{ base.sha }} --to ${{ head.sha }}` |
| `format` | always | `npm run format:check` |
| `backend` | `backend` or `shared` changed | `lint:check`, `typecheck`, `build`, unit tests with coverage, Jest e2e tests with a `postgres:18-alpine` service container |
| `frontend` | `frontend` or `shared` changed | `lint:check`, `typecheck`, `test:cov`, `build`, upload `dist` artifact |
| `api-contract` | `backend` or `frontend` changed | Start backend, run `api:check` so the committed client matches `/docs-json` |
| `e2e` | every PR and push to `main` | Services: Postgres, Mailpit. Build and start the backend with the e2e profile (`start:e2e`), run migrations and `e2e:seed`, serve the frontend build with `vite preview`, run Playwright (Chromium on PRs; Chromium, Firefox and WebKit on `main`). Upload the Playwright HTML report and traces on failure. |
| `ci-ok` | always (`if: always()`) | Fails if any needed job failed or was cancelled; skipped jobs count as passed. The only required status check. |

- Coverage reports are uploaded as artifacts and summarised in the job summary; coverage does not fail the build yet.
- Secrets: none needed for the pipeline (test-only values come from `.env.e2e.example` and workflow `env`).
- Jobs use pinned major versions of actions (`@v4`), and `permissions: contents: read` at workflow level.

## 10. Branch Protection (`docs/branch-protection.md`)

Document the settings to apply to `main` in the GitHub repository settings (they can't be set from the workflow):

- Require a pull request before merging; at least 1 approval when there is more than one contributor.
- Require status check `ci-ok` to pass; require branches to be up to date before merging.
- Block force pushes and deletion of `main`.
- Allowed merge method: merge commits (squash and rebase off).

## 11. Pull Request Template

- Sections: Summary, Related spec(s), Changes, How to test, Checklist (tests added, Swagger updated for API changes, `api:generate` run for contract changes, migrations added for schema changes).

## 12. Out of Scope (for now)

- Deployment / CD and hosting.
- Automatic dependency updates (Dependabot / Renovate).
- Coverage thresholds.

## 13. Acceptance Criteria

1. A fresh clone runs `npm ci` at the root and gets working hooks for both applications.
2. A commit with a non-conventional message is rejected locally and in CI.
3. Staged files are formatted and linted on commit; only staged files are processed.
4. A PR touching only `frontend/` runs `frontend`, `format`, `commitlint`, `api-contract` and `e2e`, but not `backend`; `ci-ok` still reports a result.
5. The `e2e` job runs the full stack with Postgres and Mailpit and publishes the Playwright report on failure.
6. Lint warnings, type errors, failing tests, an outdated generated API client or a failing build fail `ci-ok`.
7. Git history of backend files is preserved after the move into `backend/`.
