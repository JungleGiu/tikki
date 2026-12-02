# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Install dependencies
pnpm install

# Start dev server (reads src/.env → generates environment.development.ts, then serves)
pnpm start

# Build for production
pnpm build

# Run all tests
pnpm test

# Run only kanban + ticket-details specs
pnpm test:happy-ticket
```

## Environment Setup

Supabase credentials are **not committed**. Before running `pnpm start`:

1. Create `src/.env` with:

   ```
   SUPABASE_URL=your_supabase_project_url
   SUPABASE_KEY=your_supabase_anon_key
   ```

2. `pnpm start` triggers `mynode.js`, which reads `src/.env` and writes the values into `src/environments/environment.development.ts`. The Angular app imports from that generated file — never edit `environment.development.ts` by hand.

## Architecture

### Key Decisions

- **Standalone components only** — no NgModules anywhere.
- **Zoneless change detection** (`provideZonelessChangeDetection()` in `app.config.ts`). All reactivity must go through Angular signals or async pipes; `ChangeDetectorRef.markForCheck()` and zone-based patterns won't work.
- **Angular Signals** are the state primitive (no NgRx, no BehaviorSubjects for shared state).

### Routing & Layouts

Two root layouts, chosen in `app.routes.ts`:

- `PublicLayout` — unauthenticated pages: landing, login, register.
- `AuthLayout` — all authenticated pages, wrapped by `authGuard`. The layout itself computes which nav links to show based on `role_id`.

All dashboard child routes are lazy-loaded per role:

| Route                | Guard `role` | Role               |
| -------------------- | ------------ | ------------------ |
| `/dashboard-admin`   | `0`          | Company (owner)    |
| `/dashboard-manager` | `1`          | Head of Department |
| `/dashboard-user`    | `2`          | Team Member        |

Each dashboard's `.routes.ts` composes its own set of feature pages (tickets, teams, kanban, chat).

### Auth & State (`supabaseAuth` service)

`supabaseAuth` (`core/services/supabase/supabaseAuth.ts`) is the central auth + session state holder:

- `sessionSignal` — raw Supabase session
- `appUser` — the `User` row from the `users` table (includes `role_id`, `department_id`, etc.)
- `tickets` / `users` — globally cached arrays loaded on login

`authGuard` busy-waits on `isInitialized()` (50 ms polling) before checking the session, so async Supabase init never causes a false redirect.

`roleGuard` reads `route.data['role']` and compares against `appUser().role_id`. Helper `getDashboardPathForRole(roleId)` maps role numbers to paths — use it anywhere you need to redirect after login.

### Data Layer (`SupabaseDb` service)

`SupabaseDb` (`core/services/supabase/supabase-db.ts`) owns all DB reads/writes against the `ticket` and `users` tables. It also manages the `tickets-updates` Supabase Realtime channel for live ticket sync.

All errors are thrown as `AppError(code)` using Supabase/custom error codes and caught by `GlobalErrorHandler`.

### Chat Realtime (`ChatSubscription` singleton)

Multiple components previously created duplicate Supabase realtime channels. `ChatSubscription` (`core/services/supabase/chat-subscription.ts`) is a singleton that holds **one** channel and fans out to registered callbacks. Always use `ChatSubscription.subscribe/unsubscribe` — never create a new channel directly from a component.

### Models

- `User` extends `Company` (both in `core/models/user.ts`). `role_id` and `department_id` are numeric — see role mapping in `role-guard.ts`.
- `Ticket`, `createTicketDTO`, `updateTicketDTO` are in `core/models/ticket.ts`.
- `Location` (`{ name, lat, lon }`) is embedded in both `User` and `Ticket`.

### Shared Pipes

Display-layer transforms live in `src/app/shared/pipes/`. They convert numeric role/status/priority/department IDs to human-readable strings. Use them in templates rather than mapping in component code.

### Error Handling

Throw `new AppError(supabaseErrorCode)` from services. `GlobalErrorHandler` and `error-mapping.ts` translate codes to user-facing messages. Do not use raw `Error` or `console.error` for expected failures.

### Testing

The dashboards components for user, company and head are baing tested for initialization of the correct data and rendering of the correct elements. The kanban feature is being tested by running the command `pnpm test:happy-ticket` to verify that the interactions with the kanban board produce the expected modifications to the tickets entities in the database, testing their happy path.
