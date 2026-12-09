# Taskify: Progress

## Current status
- **Phase:** 0 (Foundations)
- **Milestone:** M1, Step 1.3 (workspaces)
- **Next task:** create apps/api, apps/web and packages/shared, and link them with pnpm-workspace.yaml.

## Roadmap
**Phase 0: Foundations**
- [ ] M1: Monorepo, tooling and the Docker dev stack
  - [x] 1.1 Tools installed (Node 24.22.1, pnpm 12.28.0 via Corepack, Git, Docker)
  - [x] 1.2 Root package.json
  - [ ] 1.3 Workspaces (apps/api, apps/web, packages/shared)
  - [ ] 1.4 .gitignore and .editorconfig
  - [ ] 1.5 TypeScript base config
  - [ ] 1.6 Prettier and ESLint
  - [ ] 1.7 Husky, lint-staged, commitlint
  - [ ] 1.8 Docker basics; Postgres via compose
  - [ ] 1.9 Redis, RabbitMQ, Mailpit; .env
  - [ ] 1.10 README and M1 review
- [ ] M2: Express skeleton (env config, logger, errors, helmet/CORS, /health, first test)
- [ ] M3: Sequelize, migrations, User model, seeds

**Phase 1: Auth API**
- [ ] M4: Signup and login (argon2, access JWT), GET /me
- [ ] M5: Refresh-token rotation, logout
- [ ] M6: RabbitMQ worker and Mailpit: verify email, forgot and reset password
- [ ] M7: Redis rate limiting on auth routes

**Phase 2: Frontend foundation**
- [ ] M8: Next.js, design tokens in Tailwind, shadcn base components
- [ ] M9: Auth pages, axios and RTK Query, refresh interceptor, route protection

**Phase 3: Workspaces**
- [ ] M10: Workspace create and onboarding
- [ ] M11: Permissions middleware, shared permission map, tests
- [ ] M12: Invites (send, accept, expire, revoke)
- [ ] M13: App shell (sidebar, switcher, account menu)

**Phase 4: Projects**
- [ ] M14: Projects CRUD, default states seeded
- [ ] M15: Project settings: members, states, labels

**Phase 5: Work items**
- [ ] M16: Items API (sequence IDs, activity log)
- [ ] M17: List view, grouped, inline editing
- [ ] M18: Create modal and detail side panel
- [ ] M19: Board with drag and drop (fractional sortOrder)
- [ ] M20: Filters and display options
- [ ] M21: Sub-items, archive, soft delete with Undo
- [ ] M22: Comments, rich text, @mentions

**Phase 6: Collaboration**
- [ ] M23: Notifications via the queue
- [ ] M24: Real-time (Socket.IO with Redis adapter)
- [ ] M25: Home / My work
- [ ] M26: Command palette, shortcuts, search

**Phase 7: Polish**
- [ ] M27: File uploads (MinIO / S3)
- [ ] M28: Profile, security, preferences, dark mode
- [ ] M29: Google OAuth
- [ ] M30: Performance (indexes, caching, virtualisation)

**Phase 8: Production**
- [ ] M31: OpenAPI docs
- [ ] M32: CI and e2e tests
- [ ] M33: Dockerfiles, deployment, Sentry, backups

## Architecture decisions
| Date | Decision | Reason |
|---|---|---|
| 2026-12-09 | Monorepo with pnpm workspaces (apps/web, apps/api, packages/shared) | Shared enums, constants and permissions; one CI; pnpm's strict dependencies |
| 2026-12-09 | TypeScript on both sides | Catches bugs early, safe refactors, typed shared package |
| 2026-12-09 | Joi validation on the API, Yup on the web; rule values (lengths, regexes, enums) live in packages/shared | Developer's preference; shared constants keep the two from drifting |
| 2026-12-09 | Sequelize with versioned migrations (never `sync()` in prod) | Required stack; reproducible schema changes |
| 2026-12-09 | Access JWT (15 min, in memory) plus opaque refresh token (30 days, httpOnly cookie, hashed in DB, rotation with reuse detection) | XSS-safe storage; stolen tokens can be revoked |
| 2026-12-09 | RTK Query, with an axios base query, for server state | Caching, refetching, optimistic drag-and-drop updates |
| 2026-12-09 | Project roles ADMIN, MEMBER, GUEST (guest can view and comment) | Matches the design, which says Guest where the reference has VIEWER |
| 2026-12-09 | Feature-based API folders: route → validate → controller → service → model | Keeps HTTP separate from business rules; testable |
| 2026-12-09 | Add infrastructure only when a feature needs it | Avoids premature complexity |
| 2026-12-09 | Node 24 LTS; pnpm 12.28.0 installed via Corepack | Current LTS with long support; Corepack keeps one pinned pnpm version for everyone |

## Code map
_(Filled in as files are created.)_
- `CLAUDE.md`: mentor rules and session rules for Claude. Loaded automatically every session.
- `package.json`: root coordinator (pnpm pinned, Node >=24, ESM, private).
- `backend/` and `frontend/`: empty placeholders, to be restructured into `apps/api` and `apps/web` in M1.
- `../db-schema/schema.prisma`, `../sample-implementation-user-roles-and-permissions/`: reference only.

## Review notes
_(Recurring mistakes and lessons go here.)_
- Commit messages: use "<type>: <imperative verb> <what>"; one change per commit (git add <file>, not "git add ."). Repeated twice.
- Re-read commands/messages before Enter (typos: "hello-worlf", "mart").
- When copying an example, replace its values with ours (copied engines ">=20").

## Open questions
- Private project you can't see: return 404 (hides that it exists) or show the design's "No access" screen?
- Storage provider for production uploads: AWS S3 or Cloudflare R2?
- Deployment target (Render, Railway, Fly.io, or a VPS with Docker)?
- Real-time scope: board and list only, or comments and notifications too?
- Design gaps to settle later: subscribers rules, notification email preferences, Google OAuth account linking.
