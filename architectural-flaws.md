# Architectural Flaws — Tikki

Analysis of structural and design issues found across the codebase. Ordered roughly by impact.

---

## 1. `supabaseAuth` is a God Service

**File:** `src/app/core/services/supabase/supabaseAuth.ts`

The service conflates three unrelated responsibilities:
- Auth state (`sessionSignal`, `authUser`, `isInitialized`)
- App-user profile (`appUser`)
- Global data cache (`tickets`, `users`)

The tickets and users signals are the worst offenders. They get written to directly by `Kanban`, `Tickets`, `CompanyDashboard`, and `OnBoarding` — any component can overwrite the global cache at any time with `this.supabaseAuth.tickets.set(...)`. This makes data flow untraceable and creates race conditions (e.g., `CompanyDashboard.loadCompanyTickets()` sets `session.tickets`, while `Kanban.handleTicketUpdate()` also sets `supabaseAuth.tickets` from a realtime payload — both can interleave).

**Fix:** Split into `AuthService` (session only), `UserProfileService` (appUser), and a dedicated `TicketStore`/`UserStore`. Services read from the store; components never write to it directly.

---

## 2. Every page re-fetches the same data on init

**Files:** `tickets.ts:68`, `company-dashboard.ts:40`, `kanban.ts:48`

All three feature components call `this.database.getTickets()` in `ngOnInit` and then call `this.supabaseAuth.tickets.set(result)`. This means every navigation to Tickets, Dashboard, or Kanban fires a fresh DB round-trip even though `supabaseAuth.tickets` already holds that data from the previous load.

On top of that, `SupabaseDb.deleteTicket()` and `updateTicket()` internally call `this.getTickets()` after mutating — and then the calling component fetches again anyway (see `tickets.ts:101`), producing two consecutive full-table reads after a single delete.

**Fix:** Centralise the ticket cache in a store. Mutations update the store optimistically (Kanban already does this correctly). Components read from the store signal and never call `getTickets()` themselves.

---

## 3. Child component mutates signals received as `@Input()`

**File:** `src/app/shared/components/ticket-details/ticket-details.ts:48–50, 226–229`

`TicketDetails` receives `mode`, `isVisible`, and `editMode` as plain `@Input()` signals:

```ts
@Input() mode = signal<'create' | 'edit' | 'view'>('view');
@Input() isVisible = signal<boolean>(false);
@Input() editMode = signal<boolean>(false);
```

Then, from inside `reset()`, the component calls `.set()` on all three. The child is mutating state that the parent owns. This is two-way binding disguised as a signal pass-down — it bypasses the parent entirely and makes the component untestable in isolation (you cannot pass a signal and then assert what the child did to it without side-effects leaking back).

**Fix:** Use `@Output() closeRequested = new EventEmitter<void>()` for close/reset. The parent owns the signals and updates them in response to events. Alternatively, use Angular's `model()` input which makes the two-way contract explicit.

---

## 4. Realtime ticket subscription is fragmented and component-scoped

**File:** `src/app/features/kanban/kanban.ts:48–55`

`Kanban` creates a Supabase realtime channel (`tickets-updates`) in `ngOnInit` and destroys it in `ngOnDestroy`. Navigating away from the Kanban page tears down the subscription — live ticket updates stop working across the whole app until the user returns to that page.

The `isLocalUpdate` flag (lines 38, 143, 59) is a symptom of the same problem: because the component both fires updates and listens to realtime echoes, it needs a boolean gate to ignore its own writes. This is fragile and will misfire if two updates happen in quick succession.

**Fix:** Move the tickets realtime subscription into a root-level service (or the future `TicketStore`) that is initialised once after login and lives for the session lifetime. Components react to the store; the store owns the channel.

---

## 5. `async` callbacks inside `effect()`

**File:** `src/app/shared/components/chats-list/chats-list.ts:72–78`

```ts
effect(async () => {
  const currentChats = this.chats();
  if (currentChats.length > 0) {
    await this.loadLastMessages(currentChats);
    await this.loadTicketRefInfo(currentChats);
  }
});
```

Angular's `effect()` does not await the returned Promise. Any error thrown inside an async effect is silently swallowed — it will not reach `GlobalErrorHandler`. The effect also has no cleanup, so if `chats` changes rapidly, multiple async chains can run concurrently and write stale results over each other.

The same pattern appears in the second `effect()` in the same constructor (line 80).

**Fix:** Run async logic in `ngOnChanges` / `ngOnInit`, or convert to an RxJS approach with `toObservable()` + `switchMap()` which handles cancellation automatically.

---

## 6. Serial waterfall fetches in `ChatsList`

**File:** `src/app/shared/components/chats-list/chats-list.ts:131–151`

`loadLastMessages` and `loadTicketRefInfo` both use `for...await` loops that execute one DB request per chat, sequentially:

```ts
for (const chat of chats) {
  const lastMessage = await this.chatService.getLastMessagePreview(chat);
  ...
}
```

With 10 chats this is 20 sequential round-trips. Each one waits for the previous before starting.

**Fix:** `Promise.all(chats.map(...))` runs all fetches in parallel. Long-term, fetch previews and ticket refs in a single joined query on the backend.

---

## 7. `supabase-client.ts` hardcodes the development environment

**File:** `src/app/core/services/supabase/supabase-client.ts:3`

```ts
import { environment } from '../../../../environments/environment.development';
```

Angular's environment swapping (configured via `fileReplacements` in `angular.json`) works by importing `environment.ts` and replacing that file at build time. Importing `.development` directly bypasses the mechanism entirely — production builds use development credentials.

**Fix:** Import from `environment.ts` (not `.development.ts`). Angular replaces the file on `ng build --configuration production`.

---

## 8. `authGuard` busy-polls with `setTimeout`

**File:** `src/app/core/guards/auth-guard.ts:7–10`

```ts
while (!supabase.isInitialized()) {
  await new Promise((resolve) => setTimeout(resolve, 50));
}
```

This works, but it blocks the guard in a tight polling loop and makes the timing of route resolution non-deterministic (dependent on 50 ms tick alignment). If `isInitialized` never flips to true (e.g., Supabase network error), the guard spins forever.

**Fix:** Expose a `Promise<void>` or `Observable<boolean>` from `supabaseAuth` that resolves/emits once when initialised. The guard awaits it once with a timeout.

---

## 9. `window.history.state` used directly in `ChatPage`

**File:** `src/app/features/chat/chat.ts:27`

```ts
const navigationState = window.history.state;
if (navigationState?.chatId) { ... }
```

Accessing `window.history.state` directly couples the component to the browser DOM, making SSR and unit testing harder. Angular provides `Router.getCurrentNavigation()?.extras.state` for reading navigation state safely during the navigation event, and the `NavigationExtras` pattern for passing it.

**Fix:** Read state in `ngOnInit` via `inject(Router).getCurrentNavigation()?.extras.state` or cache it at navigation time via a service.

---

## 10. Magic numbers for roles and statuses throughout

**Files:** `role-guard.ts`, `auth-layout.ts`, `ticket-details.ts`, `kanban.ts`, `tickets.ts`, and pipes

Role IDs (`0`, `1`, `2`) and ticket status codes (`0`, `1`, `2`, `3`) appear as raw literals across guards, components, and templates with no shared constants:

```ts
if (user.role_id === 0) { ... }   // What is 0?
const states = [0, 1, 2, 3];     // What are these states?
```

When a status value changes meaning or a new role is added, every file must be hunted down manually.

**Fix:**
```ts
export const Role = { Company: 0, HeadOfDepartment: 1, TeamMember: 2 } as const;
export const TicketStatus = { Queued: 0, Assigned: 1, InProgress: 2, Completed: 3 } as const;
```

Use these constants everywhere instead of literals.

---

## 11. `OnBoarding` uses boolean instance flags to guard `effect()`

**File:** `src/app/features/auth/on-boarding/on-boarding.ts:27–28, 31–44`

`hasLoadedUser` and `hasSaved` are plain booleans used to prevent the effect from re-running:

```ts
private hasLoadedUser = false;
private hasSaved = false;

effect(() => {
  if (u && p && l && !this.hasSaved) {
    this.hasSaved = true;
    this.saveAll(finalUser, p);
  }
});
```

Effects are designed to be reactive and idempotent — using boolean guards to make them one-shot is a sign the logic belongs elsewhere (e.g., in a button click handler or in `ngOnInit`). It also makes the component untestable: the flag state is invisible from tests.

**Fix:** Move the `saveAll` call to a direct user action handler (form submit). Remove the effect entirely.

---

## 12. `TicketDetails` has two forms with duplicated status/assignment validation logic

**File:** `src/app/shared/components/ticket-details/ticket-details.ts:129–211`

The business rule "a ticket cannot move to Assigned/InProgress/Completed without an assignee" is implemented in `onEditSubmit` (lines 140–148) and needs to exist again for `onCreateSubmit`. This logic also lives partially in `Kanban.drop()` (lines 121–126). The same invariant is enforced in three places.

**Fix:** Extract a `validateTicketAssignment(status, assignedTo)` utility or put the rule in `SupabaseDb` / a future ticket service so all mutation paths go through one validation point.
