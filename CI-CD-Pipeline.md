  ### Overview

  We have four GitHub Actions workflows plus a Vercel integration that run automatically on pull  requests and pushes to `main`.

  ---

  ### Checks on every PR

  | Check | Source | What it does |
  |-------|--------|-------------|
  | `lint` | `ci.yml` | ESLint on client + server, validates server env vars |
  | `test` | `ci.yml` | Server tests against a real Postgres DB |
  | `test-client` | `ci.yml` | Client-side tests |
  | `build-server` | `ci.yml` | TypeScript compile check for the server |
  | `prisma` | `ci.yml` | Schema validation + migration drift check |
  | `build` | `preview.yml` | Expo export for all platforms — only runs when `client/` files change |  | `pr-title` | `pr-title.yml` | Enforces Conventional Commits format on the PR title |
  | `Vercel` | Vercel integration | Deploys a preview build and confirms it succeeded |
  | `Vercel Preview Comments` | Vercel integration | Posts the preview URL as a comment on the PR |

  ---

  ### Workflows

  #### 1. CI (`ci.yml`)
  **Triggers:** Push to `main`, PRs targeting `main`

  | Job | What it does |
  |-----|-------------|
  | **Lint** | Installs deps, runs `npm run lint` for client and server, then `check-env` to validate   server env vars |
  | **Test** | Spins up a Postgres container, generates the Prisma client, runs the full server test suite (`npm test` from root) |
  | **Test Client** | Runs the client-side test suite (`npm test` from root) |
  | **Build Server** | Generates the Prisma client and compiles the server TypeScript (`npm run build`) |
  | **Prisma** | Validates the schema with `prisma validate` and checks migrations are in sync using `prisma migrate diff` — fails if there's drift |

  ---

  #### 2. Build Check (`preview.yml`)
  **Triggers:** PRs targeting `main` — only when files under `client/` change

  Runs `npx expo export --platform all` to confirm the Expo client builds for iOS, Android, and web.
  Skipped on server-only PRs.

  ---

  #### 3. PR Title Check (`pr-title.yml`)
  **Triggers:** PR opened, edited, synchronized, or reopened

  Enforces **Conventional Commits** formatting using `amannn/action-semantic-pull-request`.

  Valid prefixes: `feat`, `fix`, `chore`, `docs`, `style`, `refactor`, `perf`, `test`

  **Example:** `feat: add collage view to collection card` ✅

  ---

  #### 4. Vercel Integration
  **Triggers:** Every PR

  Automatically deploys a preview build and posts the URL as a PR comment. Useful for reviewing
  server-rendered or web output before merge.

  ---

  #### 5. Anniversary Notifications (`anniversary-notifications.yml`)
  **Triggers:** Scheduled every hour, also manually dispatchable

  Not a PR gate. Runs `anniversaryNotifications.ts` against the production database to send push
  notifications for memory anniversaries. The notification hour is configurable via the
  `ANNIVERSARY_NOTIFICATION_HOUR` repo variable (default: `9`).

  ---

  ### What blocks a merge?

  A PR targeting `main` is blocked if any of the following fail:

  - Lint (client or server)
  - Server env check
  - Server tests
  - Client tests
  - Server build
  - Prisma schema/migration validation
  - PR title not following Conventional Commits format
  - Expo client build *(only when client files change)*

  Vercel checks are informational and do not block merging.
