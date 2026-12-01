# Boulder Bay — v1 Sprints and Task Dependencies

This breaks `boulder_bay_v1_design.md` into small sprints and numbered tasks. The design says
*what* to build and why; this file says *in what order*. Section references (§) point to the
design doc.

- **Task IDs:** `B` is a backend task, `A` an app task. Each task is roughly one self-contained
change that passes CI on its own.
- **Dependencies are hard dependencies.** The task needs the other one's code or API contract
to be merged first. Anything not linked can run in parallel.
- **A sprint is done** when every task in it has merged and its "done when" check passes against
the hosted database.

### When a sprint is done

Closing a sprint is part of the sprint, not a follow-up. In the same change that finishes it:

1. **Check it off.** Tick each of its tasks and the sprint itself in the [checklist](#checklist).
   - **Tasks:** tick a task as soon as it is done, meaning its code is merged into the working
    branch and CI's checks pass. No PR is needed.
   - **Sprints:** tick a sprint only once its "done when" check passes. If every task is done
   but the check hasn't been run yet (it needs the hosted database, a real scheduler run, a
   device), leave the sprint unticked. Write in its notes what the check still needs, and
   tell the user which sprints are waiting on testing.
2. **Write its entry in the [sprint log](#sprint-log)**, with two parts:
   - **What was done:** the parts that matter later, not a changelog. Name the branches or
    commits, any migration revision it applied, and anywhere the work differs from the design doc or this
    plan (a renamed route, a dropped field, a task split or merged).
   - **Findings for later sprints:** anything a future sprint needs to know before it starts:
   gotchas, contract details the next task depends on, assumptions that turned out wrong,
   work that was deferred and where it went. Name the sprint or task it affects (e.g. "affects
   B14"). Write "None" when there are none, so an empty section reads as checked, not
   forgotten.
3. **Read the log before starting a sprint.** Earlier findings override the plan below where

   they conflict; update the affected task row when they do. Copy each finding that a task
    still open depends on into the **Notes for open tasks** list under that task's sprint
    table, so it is in front of whoever picks the task up. Drop a note once its task merges.

---

## Checklist

- [x] **Sprint 1 — Automatic polling**
  - [x] B1 Shared poll helper
  - [x] B2 Scheduler
- [x] **Sprint 2 — Profile, memberships and places API**
  - [x] B3 `saved_locations.kind` migration
  - [x] B4 `GET /api/me`
  - [x] B5 Memberships
  - [x] B6 Saved locations CRUD
- [x] **Sprint 3 — App foundation**
  - [x] A1 `APIClient`
  - [x] A2 `AppModel`
  - [x] A3 `AppShell` + drawer
- [x] **Sprint 4 — Places in the app**
  - [x] A4 Address search + place form
  - [x] A5 First-place gate
  - [x] A6 Places sheet
  - [x] A7 Location switcher
- [x] **Sprint 5 — Memberships**
  - [x] B7 `Gym.is_member`
  - [x] A8 Gyms screen
  - [x] A9 Member pin markers
- [x] **Sprint 6 — Logos**
  - [x] B8 Logo endpoint
  - [x] A10 `LogoStore` + `LogoImage`
- [x] **Sprint 7 — Gym detail, backend**
  - [x] B9 Shared busyness helper
  - [x] B10 `best_time()` + `ForecastPoint.source`
  - [x] B11 `GET /api/gyms/{slug}`
- [x] **Sprint 8 — Gym detail, app**
  - [x] A11 Detail screen
  - [x] A12 Forecast chart + best-time card
- [x] **Sprint 9 — Rankings, backend**
  - [x] B12 Mapbox client + travel-time cache
  - [x] B13 `score()` + ranking prefs
  - [x] B14 `GET /api/rankings`
- [x] **Sprint 10 — Rankings, app**
  - [x] A13 Rankings screen
  - [x] A14 Best-right-now button
- [x] **Sprint 11 — v1 wrap-up**
  - [x] X1 On-device walkthrough
  - [x] X2 Docs marked as built
  - [x] X3 *(optional)* `last_successful_poll_at` on `/health`

---

## Sprints

### Sprint 1 — Automatic polling

**Goal:** snapshots start accumulating on their own. **Done when:** a FastAPI run with
`SCHEDULER_ENABLED=true` writes snapshots at :00 and :30 for open gyms only.

| ID | Task | Depends on | Design |
|---|---|---|---|
| B1 | Move `load_gyms` into `scrape/poll.py`; extract a shared "load → filter open → poll" helper; CLI uses it and gains `--open-only` | — | §8 |
| B2 | `scrape/scheduler.py`: tick truncation, open-gym filter, `poll_tick` that never raises; `lifespan` wiring; `SCHEDULER_ENABLED` setting; README run notes (one worker, no `--reload`) | B1 | §8 |

### Sprint 2 — Profile, memberships and places API

**Goal:** the three `/api/me` areas stop returning 501. **Done when:** every `/api/me` route
works against the hosted database, and the `kind` migration is applied and recorded in the docs.

| ID | Task | Depends on | Design |
|---|---|---|---|
| B3 | Migration: `saved_locations.kind` + one-home / one-work partial indexes; models, `test_models.py`, `backend/CLAUDE.md`, schema §2.7 / §8, root revision pointer | — | §3 |
| B4 | `GET /api/me` (`services/me.py`) | — | §4 |
| B5 | Memberships: `GET`, idempotent `POST` / `DELETE /{slug}`, 404 on unknown slug | — | §4 |
| B6 | Saved locations CRUD with `kind`: first place becomes default, promote order, last-place 409, delete-default promotion, lat/lng change clears `travel_times`, constraint-name → 409 messages | B3 | §4 |

### Sprint 3 — App foundation

**Goal:** the app has a real shell to put screens in. **Done when:** after signing in, the
hamburger menu switches between Map and two placeholder screens, and Sign out works from the
drawer.

| ID | Task | Depends on | Design |
|---|---|---|---|
| A1 | `APIClient`: `post` / `patch` / `delete`, 204 handling, `APIError.conflict`; typed calls for `/api/me`, memberships, locations; decoding tests | B4, B5, B6 | §9 Networking |
| A2 | `AppModel`: profile, locations, selected location, memberships, `selectedHour` (moved out of `MapViewModel`); `bootstrap()`; optimistic membership toggle | A1 | §9 Shared state |
| A3 | `AppShell`: `NavigationStack` + `AppRoute`, hamburger button, drawer (avatar, Sign out, Map / Rankings / Gyms rows), placeholder Rankings and Gyms screens; remove the temporary sign-out overlay; drawer snapshot test | A2 | §9 Root and shell |

### Sprint 4 — Places in the app

**Goal:** users can manage places, and a new user can't get past onboarding without adding one.
**Done when:** a fresh account adds a first place, then adds, edits, deletes and switches places
from both the drawer and the switcher.

| ID | Task | Depends on | Design |
|---|---|---|---|
| A4 | Address search (`MKLocalSearchCompleter` → `MKLocalSearch`) and the shared place form with the kind-availability rules | A1 | §9 Places |
| A5 | `FirstPlaceView` + the fourth `RootView` gate | A2, A4 | §9 Root and shell |
| A6 | `PlacesView` sheet: list, kind icons, default tag, swipe to delete (not on the last place), "Make default"; opened from the drawer's "Your places" row | A3, A4 | §9 Places |
| A7 | `LocationSwitcher` chip on the map, with "Edit places…" opening A6; the map flies to the chosen place | A6 | §9 Places |

### Sprint 5 — Memberships

**Goal:** the Gyms screen works, and member gyms stand out on the map. **Done when:** adding a
gym on the Gyms screen puts an "M" in its pin's dot.

| ID | Task | Depends on | Design |
|---|---|---|---|
| B7 | `Gym.is_member` on `/api/gyms` (contract change on both sides) | B5 | §10 |
| A8 | Gyms screen: "Your gyms" list, search over all 16, Add / Added toggles | A3, B7 | §9 Gyms screen |
| A9 | Member pin markers, with member pins drawn on top; update pin snapshots | A2, B7 | §9 Map additions |

### Sprint 6 — Logos

**Goal:** real logos everywhere a gym chip appears. **Done when:** logos load once per launch
and a repeat request returns 304.

| ID | Task | Depends on | Design |
|---|---|---|---|
| B8 | `GET /api/gyms/{slug}/logo` with ETag, 304, `Cache-Control`; fill in `logo_url` | — | §5 |
| A10 | `LogoStore` actor (in memory, no disk cache, deduplicated requests) and `LogoImage` with the initials placeholder and a tint option | A1, B8 | §9 Logos |

### Sprint 7 — Gym detail, backend

**Goal:** the detail endpoint stops returning 501. **Done when:**
`GET /api/gyms/{slug}?at=` returns hours, rates, links, a forecast and a best time that agree
with the map for the same `at`.

| ID | Task | Depends on | Design |
|---|---|---|---|
| B9 | Refactor: pull busyness loading and resolving out of `list_gyms` into a shared helper, keeping the query bound | — | §6 Refactor |
| B10 | `ForecastPoint.source`; `best_time()` as a pure function with table tests | — | §6 |
| B11 | `GET /api/gyms/{slug}`: the local day's forecast points and best time; 404 / 422 cases | B9, B10 | §6 |

### Sprint 8 — Gym detail, app

**Goal:** tapping a gym anywhere opens its detail screen. **Done when:** detail opens from the
map card and from the Gyms screen, and every section in design §9 renders.

| ID | Task | Depends on | Design |
|---|---|---|---|
| A11 | `GymDetailView` + view model; `GymRoute` destination on the shell; header, address → Apple Maps, hours, busyness, rates, waiver and website links; opened from the map card and Gyms rows | A3, A10, B11 | §9 Gym detail |
| A12 | Forecast chart (Swift Charts) and best-time card; detail snapshot tests | A11 | §9 Gym detail |

### Sprint 9 — Rankings, backend

**Goal:** rankings stop returning 501. **Done when:** rankings for a place return correct
scores, and still work with `MAPBOX_TOKEN` unset (fallback travel times).

| ID | Task | Depends on | Design |
|---|---|---|---|
| B12 | `services/travel.py`: Mapbox Matrix client, `travel_times` cache freshness, haversine fallback; `RANKING_RADIUS_METERS` setting | B6 | §7 Stage 2 |
| B13 | `services/ranking.py`: `score()` with mockup-number tests; lazy `ranking_prefs` row | — | §7 Scoring |
| B14 | `GET /api/rankings?location_id=`: `ST_DWithin` prefilter, the new one-location `Rankings` contract, `RankedGym.is_member` removed; 404 / 409 / default-location cases | B7, B9, B12, B13 | §7, §10 |

### Sprint 10 — Rankings, app

**Goal:** the core v1 feature. **Done when:** the Rankings screen and the map's best-pick
button agree for the same place and hour.

| ID | Task | Depends on | Design |
|---|---|---|---|
| A13 | Rankings screen: switcher + time header, best-pick card (tinted logo, "why" line), ranked rows that push detail, pull to refresh; snapshot tests | A7, A10, A11, B14 | §9 Rankings screen |
| A14 | Map "Best right now / Best at 7 PM" button: fetch rankings, select and fly to rank 1 | A7, B14 | §9 Map additions |

### Sprint 11 — v1 wrap-up

**Goal:** v1 is complete and the docs say so. **Done when:** a full walkthrough on a device
works, and nothing in the docs describes a 501.

| ID | Task | Depends on | Design |
|---|---|---|---|
| X1 | On-device walkthrough of every flow (sign up → first place → map → detail → gyms → rankings → sign out); fix what it finds | all above | — |
| X2 | Docs: README, both `CLAUDE.md` files, mark the plan and design as built | X1 | — |
| X3 | *(optional)* `last_successful_poll_at` on `/health` | B2 | §11 |

---

## Dependency tree

GitHub renders this diagram. Arrows point from a prerequisite to the task that needs it.

```mermaid
graph LR
  subgraph S1[Sprint 1 · Polling]
    B1[B1 shared poll helper] --> B2[B2 scheduler]
  end

  subgraph S2[Sprint 2 · Me API]
    B3[B3 kind migration] --> B6[B6 locations CRUD]
    B4[B4 GET /me]
    B5[B5 memberships]
  end

  subgraph S3[Sprint 3 · App foundation]
    A1[A1 APIClient] --> A2[A2 AppModel] --> A3[A3 AppShell + drawer]
  end

  subgraph S4[Sprint 4 · Places UI]
    A4[A4 address search + form]
    A5[A5 first-place gate]
    A6[A6 places sheet]
    A7[A7 location switcher]
  end

  subgraph S5[Sprint 5 · Memberships]
    B7[B7 Gym.is_member]
    A8[A8 Gyms screen]
    A9[A9 member markers]
  end

  subgraph S6[Sprint 6 · Logos]
    B8[B8 logo endpoint] --> A10[A10 LogoStore]
  end

  subgraph S7[Sprint 7 · Detail API]
    B9[B9 busyness helper]
    B10[B10 best_time + source]
    B11[B11 GET /gyms/slug]
  end

  subgraph S8[Sprint 8 · Detail UI]
    A11[A11 detail screen] --> A12[A12 chart + best time]
  end

  subgraph S9[Sprint 9 · Rankings API]
    B12[B12 Mapbox + cache]
    B13[B13 score + prefs]
    B14[B14 GET /rankings]
  end

  subgraph S10[Sprint 10 · Rankings UI]
    A13[A13 Rankings screen]
    A14[A14 best-right-now button]
  end

  B4 --> A1
  B5 --> A1
  B6 --> A1
  A1 --> A4
  A2 --> A5
  A4 --> A5
  A3 --> A6
  A4 --> A6
  A6 --> A7
  B5 --> B7
  A3 --> A8
  B7 --> A8
  A2 --> A9
  B7 --> A9
  A1 --> A10
  B9 --> B11
  B10 --> B11
  A3 --> A11
  A10 --> A11
  B11 --> A11
  B6 --> B12
  B7 --> B14
  B9 --> B14
  B12 --> B14
  B13 --> B14
  A7 --> A13
  A10 --> A13
  A11 --> A13
  B14 --> A13
  A7 --> A14
  B14 --> A14
```

The same graph as a list. **Start here** marks tasks with no prerequisites; each arrow lists
what a task unblocks.

```text
Start here: B1, B3, B4, B5, B8, B9, B10, B13

B1  → B2
B3  → B6
B4  → A1
B5  → A1, B7
B6  → A1, B12
B7  → A8, A9, B14
B8  → A10
B9  → B11, B14
B10 → B11
B11 → A11
B12 → B14
B13 → B14
B14 → A13, A14
A1  → A2, A4, A10
A2  → A3, A5, A9
A3  → A6, A8, A11
A4  → A5, A6
A6  → A7
A7  → A13, A14
A10 → A11, A13
A11 → A12, A13
A13, A14, A12, A8, A9, A5, B2 → X1 → X2
B2  → X3 (optional)
```

### Where things stand (2026-12-01)

- **v1 is complete.** Every task (B1–B14, A1–A14, X1–X3) is done and all eleven sprints are
closed, on `claude/great-hamilton-jbc84m`. Not on `main` yet.
- **Left over, none of it v1 work:** the follow-ups in the Sprint 11 log's findings.

## Critical path

The longest chain, and the sequence that sets the schedule:

```text
B3 → B6 → A1 → A2 → A3 → A6 → A7 → A13 → X1 → X2
```

Everything else can be done alongside it:

- **Backend, while the app track runs (sprints 3–4):** B1–B2, B7, B8, B9–B11, B12–B14. None of
them waits on the app, so the backend for sprints 5–9 can be finished by the end of sprint 4.
- **App, off the critical path:** A4 can start as soon as A1 lands, alongside A2–A3. A8, A9, A10
and A11 slot in once their backend task is merged.
- **Sprint 1 blocks nothing.** It goes first only so that data starts accumulating; it can move
later without delaying anything.

---

## Sprint log

One entry per finished sprint, in the order they finished, following
[When a sprint is done](#when-a-sprint-is-done). A sprint with merged tasks but still open
work gets an *in progress* entry, which becomes its normal entry when the sprint closes. Use
this shape:

```markdown
### Sprint N — <name> (done YYYY-MM-DD)
**What was done:** …
**Findings for later sprints:** … (or "None")
```

All eleven sprints are done; 4, 6 and 8 closed with the X1 walkthrough and 11 with X2, both on
2026-12-01. The entries below cover the tasks merged into
`claude/great-hamilton-jbc84m`: on 2026-10-22, B1, B3, B4, B5, B8, B9, B10 and B13 first,
then B2, B6, B7 and B11; on 2026-10-23, A1, B12 and X3, then A2, A4, A10 and B14. Two
follow-ups to finished sprints are logged in place: `1f648fd` (2026-10-28, Sprint 5 and
Sprint 9) and `eabf1c8` with its docs `9defcfa` (2026-10-31, Sprint 9). None of them is on
`main` yet, and there are no PRs.

### Sprint 1 — Automatic polling (done 2026-10-22)

**What was done:** B1. `load_gyms` moved into `app/scrape/poll.py`, and the new
`load_and_poll(session, open_provider, *, now, slugs=(), open_only=False, dry_run=False)`
does load → filter open → poll. The CLI calls it and gained `--open-only`. Not in the plan:
`PollSummary.no_data` is now false for an empty result list (`all([])` used to make it true,
a false DOM-change alarm whenever every gym was closed).

B2. `app/scrape/scheduler.py` is built on APScheduler, which was already a dependency.

- `create_scheduler()` returns an `AsyncIOScheduler` with one `CronTrigger(minute="0,30")` job
in UTC, using `max_instances=1`, `coalesce=True` and `misfire_grace_time=300`.
- `poll_tick(session_factory, settings, *, now=None)` truncates to the tick and calls
`load_and_poll(..., open_only=True)`. It never raises: errors are logged at ERROR, and a
tick with no open gym logs at DEBUG.
- `lifespan` starts the scheduler only when `SCHEDULER_ENABLED=true`, which defaults to false,
and shuts it down before disposing the engine.
- The README has the run notes: one worker, no `--reload`, Chromium plus the signed-in
profile.

**Done check:** two evening runs (PDT) of FastAPI with `SCHEDULER_ENABLED=true`, read back
read-only from `busyness_snapshots` (all times UTC, 2026-10-23):

- 02:00, 02:30, 04:00 and 04:30 each wrote 16 rows, one per gym, all live.
- After closing time, 05:00 and 05:30 each wrote 7 rows, exactly the 7 gyms still open. No
closed gym was polled at any tick.
- 06:00 has no rows, and no gym was open then. The database can't tell that skip from the
server having already stopped, because an all-closed tick logs only at DEBUG.
- Every scheduler row is stamped exactly on :00 or :30, with no duplicates. The one off-tick
row (01:09:29) came from a manual `python -m app.scrape` run, which stamps the real time.
- 03:00 and 03:30 are missing because the laptop slept during the first run. APScheduler
dropped them past the 5-minute misfire grace and resumed at 04:00, as designed.

**Findings for later sprints:**

- Run the scheduler under `caffeinate -i` (or on a host that doesn't sleep). A sleeping host
silently drops ticks; nothing backfills them. X3's `last_successful_poll_at` on `/health`
now makes such gaps visible.
- `load_and_poll` commits after loading, so the read transaction doesn't idle through the
scrape. Its `open_provider` factory is called only when some gym is open, so an all-closed
tick never launches Chromium.
- `open_during` now lives in `app/services/busyness.py` (moved by B10); `poll.py` imports it.

Follow-up on 2026-10-23, not in the design doc: a Realtime ping after each tick, so open apps
refetch without waiting.

- `app/scrape/notify.py`, `broadcast_poll_finished(settings, *, tick, updated, failed)`, uses
supabase-py (new dependency) with the anon key. It sends `poll_finished` on the public
channel `polls` with `{tick_at, updated, failed}`. `poll_tick` calls it only when at least
one gym returned bars (`PollSummary.updated`). The manual `python -m app.scrape` sends it
too, stamped with the run's real time, but never on `--dry-run`.
- It never raises: a missing key skips it, and a refused join, an error or the 10 s timeout
logs a WARNING.
- Chosen over gym data in the payload: busyness depends on `at` and rankings on each user's
place, so the app refetches from FastAPI. Chosen over Postgres `realtime.send()` at the
user's call.
- Checked live: a listener on the hosted project received the ping, and the send took 0.33 s.

Findings: affects A2 (subscribe and refetch, see Sprint 3's notes) and A13 (refetch rankings on
the ping). `websockets` is now 15.0.1, because `realtime` caps it below 16.

### Sprint 2 — Profile, memberships and places API (done 2026-10-22)

**What was done:**

- B3: revision `75ffc45ed87e` (down: `b91e4d2c7a60`), hand-written. It adds
`saved_locations.kind text not null default 'other'`, the check `saved_locations_kind_valid`,
and the partial unique indexes `saved_locations_one_home_idx` / `saved_locations_one_work_idx`
on `(user_id)`. Existing rows backfill as `other` through the default. Applied to the hosted
database on 2026-10-22; `alembic current` reports `75ffc45ed87e`.
- B4: `GET /api/me` via `app/services/me.py` (`get_profile`). It returns
`{"data": {id, display_name}}`, or 404 `"Profile not found"` when the profile row is missing.
- B5: memberships. The service is in `app/services/memberships.py`, not `services/me.py` as
§4 suggests. `GET /api/me/memberships` returns `{"data": [slug, ...]}` ordered by gym name,
active gyms only. `POST` / `DELETE /api/me/memberships/{gym_slug}` return 204 with no body,
are idempotent (`ON CONFLICT DO NOTHING`, and deleting a missing row is fine), and return
404 `"Gym not found"` for an unknown or inactive slug. The service commits after each
write, because `get_session` never commits.
- B6: saved locations in `app/services/locations.py`, with `LocationKind` in the API models.
  - **Create:** the first place becomes the default; `make_default` on a later one moves the
  default in the same transaction.
  - **Update:** reads the row `FOR UPDATE`, scoped to the user. A latitude or longitude
  change deletes that location's `travel_times`.
  - **Delete:** locks all of the user's rows, oldest first. Deleting your only place is a 409;
  deleting the default promotes the oldest remaining place.
  - **Constraint names:** read from `IntegrityError.orig` or `orig.__cause__`, because
  SQLAlchemy's asyncpg adapter wraps the error. Any constraint not in the map is re-raised
  as a 500.
  - The `me` router's router-wide 501 is gone.

**Done check:** passed on 2026-10-22 against the hosted database, after applying
`75ffc45ed87e`. A script drove the real routes as a real profile inside one rolled-back
transaction, so nothing was kept. It confirmed:

- **Schema:** the `kind` column, both partial unique indexes and the check constraint exist.
- `**/api/me`:** returns the profile.
- **Memberships:** `POST` and `DELETE` are both idempotent (204 twice), `is_member` shows up on
`/api/gyms`, and an unknown slug returns 404.
- **Saved locations:**
  - The first place becomes the default, and `make_default` moves it.
  - The second home, the second work place and a duplicate label each return 409 with the
  right message.
  - The list comes back in creation order.
  - A label-only `PATCH` keeps `travel_times`, and a latitude change clears it.
  - Deleting the default promotes the oldest place, and deleting the last place returns 409.

**Findings for later sprints:**

- Affects A1: the full saved-location contract is in Sprint 3's notes. The Swift
`SavedLocation` has no `kind` yet.
- Fixed on 2026-10-23: `saved_locations_one_default_idx` was missing from the 409 map, so
concurrent first creates (or two concurrent promotions) returned a 500. It is now in
`CONFLICT_MESSAGES` as "Your default place changed at the same time. Try again".
- Testing gotcha: `created_at` defaults to `now()`, which is the transaction's start time.
Places created inside one transaction all tie on `created_at`, so their order (and which
one a deleted default promotes) falls to the random `id`. Real requests are separate
transactions, so the API is fine, but a test that runs several creates in one transaction
must stagger `created_at` itself.
- Affects A1: the membership contract is in Sprint 3's notes too.
- Tests check the SQL the code builds, not a real Postgres. Idempotency and the partial
indexes were proven by the done check above.

### Sprint 3 — App foundation

**Done check:** passed on 2026-11-03. The user signed in on their device: the hamburger menu
switches between Map and the two placeholder screens, the drawer opens and closes, and Sign out
works from it.

**What was done:** A1, branch `worktree-a1-api-client` (`a18669d`, `98f4d3e`).

- `APIClient` gained `post` (decoding, and a `Void` form that accepts an empty 204),
`patch`, `delete` and a shared `jsonEncoder` (snake_case keys, ISO 8601 dates). Every
method, `get` included, goes through one private `send(method:path:body:)` that sets the
bearer token and `Content-Type`, with one error mapping.
- `APIError.conflict(String)` carries a 409's `detail`.
- Typed calls for `/api/me`, memberships and saved locations; the list is in Sprint 3's
notes.
- Models: `LocationKind` (`home` / `work` / `other`) and `SavedLocation.kind`, the request
bodies `CreateSavedLocation` / `UpdateSavedLocation`, and `ForecastPoint.source`.
- 15 new tests (67 in all), using the existing `StubURLProtocol`, which gained a
`URLRequest.bodyData` helper because `URLSession` moves the body into a stream.

Differences from design §9: it adds typed calls only for the routes A1 names. There is no
`gymDetail(slug:)`, rankings call or `logo(slug:)` yet; A11, A13 and A10 add them.

A2, branch `worktree-agent-a9d78446b83ffaeee` (`c4d3c9b`, `697b1ec`, `1255255`), merged
2026-10-23. 88 app tests passed on the branch.

- `AppModel` (`@MainActor @Observable`) in `App/AppModel.swift`, built once as
`container.appModel`. It holds `state` (idle / loading / loaded / failed), `profile`,
`locations`, `selectedLocationID` / `selectedLocation`, `memberships` (a set of slugs),
`pendingMemberships`, `membershipError`, `selectedHour`, `isSelectedHourNow`,
`date(forHour:)` and `liveRefreshCount`.
- `bootstrap()` loads `me()`, `locations()` and `memberships()` at once. It is all or
nothing: it clears old data first and keeps none on failure, so a previous account's profile
never shows. It won't run twice at once.
- `selectLocation(id:)` ignores unknown ids. When the list changes, the selection stays if
the place still exists, otherwise it falls to the default, then the first place.
`reloadLocations()` refetches, keeping the old list and rethrowing on failure.
- `toggleMembership(gymSlug:)` is optimistic and rolls back on failure. A second toggle of
a slug in flight is ignored, so a POST and a DELETE never race.
- `selectedHour` and `date(forHour:)` moved from `MapViewModel`, which now takes
`appModel`.
- Error text moved from `MapViewModel.message(for:)` to `APIError.message(for:)` in
`APIError.swift`, with a `.conflict` case that shows the backend message.
- Live refresh: `PollListener(client:).pings()` (`Core/Realtime/`) joins the public channel
`polls` and yields on `poll_finished`, ignoring the payload. A failed join ends the stream
quietly, unlogged, since the app has no logger. `AppModel.listenForPolls()` waits a random
0–20 s after a ping, then bumps `liveRefreshCount`, which `MapView` watches to reload. It
skips when the selected hour isn't the current one, checked before and after the wait, so a
past hour skips too.
- `RootView`'s signed-in branch runs `bootstrap()` and `listenForPolls()` as `.task`s.
- Test seams on `AppModel.init`: `calendar`, `now`, `pollPings`, `refreshDelay`, `sleep`.
The defaults never open a socket in previews or tests.

**Findings for later sprints:**

- Affects A3, A5–A9, A11, A13: see the notes under sprints 3, 4, 5, 8 and 10.
- Location ids go into paths lowercased.
- Not checked live: `PollListener` has only run with fake pings. The first device run should
confirm the map refetches within about 20 s of a scheduler tick.
- `PlaceFormModel` (A4) has a private copy of the error-text mapping, written before A2's
`APIError.message(for:)` existed. The two agree; folding A4's into the shared one is a small
cleanup.

A3, built 2026-10-31 in a worktree and committed after the user's review and on-device test.

- `App/AppShell.swift`: `enum AppRoute { map, rankings, gyms }` with `title` and
`symbolName`. `AppShell(apiClient:appModel:authService:)` is a `NavigationStack` over a
`NavigationPath`, whose root switches on the route; root screens hide the nav bar.
- The drawer is an overlay: a dimmed backdrop that closes it on tap, and a panel 75% of the
width that slides in from the leading edge with the mockup's
`timingCurve(0.2, 0.8, 0.2, 1, duration: 0.3)`. Dragging it back more than 80pt, or a fast
flick, closes it. Choosing a row sets the route, clears the path and closes the drawer. It is
modal for VoiceOver, with an escape action.
- `Features/AppShell/DrawerView.swift`: `DrawerAccount(profile:state:email:)` and
`DrawerView(activeRoute:account:isAccountExpanded:onSelect:onShowPlaces:onSignOut:)`, the panel
only. The avatar reuses `LogoImage.initials(for:)`.
- `DesignSystem/Components/MenuButton.swift`: the mockup's 44pt white circle, and an
`openDrawer` environment value that `AppShell` sets.
- Placeholder `RankingsView` and `GymsView` with the mockup's header (menu button and a 30pt
bold title). `MapView`'s top overlay gained the menu button.
- `RootView`: the temporary sign-out overlay is gone. The signed-in branch is a `ZStack`
around `AppShell` carrying the `bootstrap()` and `listenForPolls()` tasks.
- 9 new tests: 5 for `DrawerAccount`, and 4 drawer snapshots.

Choices the design left open:

- The drawer follows the mockup, not §9's order: the account card (avatar, name, email,
chevron) is at the bottom, and Sign out pops up above it.
- The drawer heading says "Boulder Bay", not the mockup's old name "Crowd Watcher".
- The card shows the session's email (`authService.session?.user.email`), since `/api/me`
has none.
- The menu button is a custom circle in each screen's header, not a navigation-bar item as
§9 says. Pushed screens (A11) get the normal bar.
- Row icons are SF Symbols close to the mockup's: `map`, `text.alignleft`, `record.circle`,
and `mappin.and.ellipse` for "Your places", which shows only when `onShowPlaces` is passed.
`AppShell` passes nil until A6.
- Switching routes rebuilds the screen, so returning to Map reloads the gyms and re-fits the
camera (§9's "root switches on AppRoute").
- The drawer opens only from the button; there is no edge swipe. A failed sign-out is ignored
(`try?`), as before.

**Findings for later sprints (A3):**

- Affects A6, A7, A8, A11, A13: see the notes under sprints 4, 5, 8 and 10.
- `DrawerAccount`'s `.failed` line can no longer show, because A5's gate replaces the shell
with a failure screen. X2 can drop it or keep it as a safety net.
- `RootView.signOut()` (A5) and `AppShell`'s sign-out are the same one line; X2 could share
it.

### Sprint 4 — Places in the app (done 2026-12-01)

**Done check:** passed on 2026-12-01 on an iPhone, in the X1 walkthrough, against the local
backend and hosted data. A fresh account added its first place from a suggestion and landed on the
map with it selected and default; places were then added, edited, made default, switched and
deleted (not the last one) from both the drawer and the switcher.

**What was done:** A4, branch `worktree-agent-a13349fdc9a9e610e` (`435b6b7`, `1ee5dea`,
`9da8e05`), merged 2026-10-23. 100 app tests passed on the branch. All files are new, under
`Features/Places/` (design §9), not `Features/Locations/` from `FOLDER_STRUCTURE.md`.

- `AddressSearch.swift`: `@MainActor protocol AddressSearching` with
`suggestions(for:)` and `resolve(_:) -> PlaceAddress`, plus the value types
`AddressSuggestion(title, subtitle)`, `PlaceAddress(address, latitude, longitude)` and
`AddressSearchError.notFound`. `MapKitAddressSearch` goes `MKLocalSearchCompleter` →
`MKLocalSearch`, biased to the Bay Area (centre 37.6, −122.2, span 1.2°), with addresses and
points of interest. Tests use `FakeAddressSearch`.
- `PlaceFormModel`: the create and edit initialisers are in Sprint 4's notes.
`availableKinds(existing:editing:)` hides home or work once one exists, except on the place
being edited. An edit sends only changed fields, and a new address sends `address`,
`latitude` and `longitude` together. `save()` returns nil on failure with `errorMessage` set.
- `PlaceFormView`: kind pills, label field, address search with suggestions, error line and
the save button with its spinner. It has no header, so A5 and A6 each wrap it.
- `LocationKind+Display.swift`: `.title`, `.symbolName`, `.defaultLabel`.
- 33 tests: 26 for the model, 4 for search, and 3 form snapshots.

Choices the design left open:

- Switching kind replaces the label only while it still equals the previous kind's prefill.
Labels are trimmed before sending.
- Typing over a chosen address drops it, so Save waits for a new pick. An edited place
starts with its address already chosen, even a NULL one, so it can be renamed without a new
search. An edit with no changes can't be saved.
- The saved address is "number street, city, state", with no country, built from the
placemark. It falls back to the suggestion's text.
- A failed suggestion search shows an empty list. An address that can't be resolved shows
"Couldn't find that address. Try another one."
- No client-side duplicate-label check: the backend's 409 message shows instead.
- Unselected kind pills use a soft shadow; a capsule border drew stray lines in snapshots.

**Findings for later sprints:**

- Affects A5, A6, A7: see Sprint 4's notes.
- `MapKitAddressSearch` hasn't run against MapKit yet; check it on a simulator with A5 or A6.
(Done with A6: real suggestions resolved to a saved address.)
- `FOLDER_STRUCTURE.md` still lists `Features/Locations/` (with its `.gitkeep`); X2 can fix
that.

A5, built 2026-10-31 in a worktree on top of A3 and A9, and committed after the user's review
and on-device test on 2026-11-03: first place, the saved row in `saved_locations`, and the
failure screen with the backend stopped all worked.

- `RootView`: `enum SignedInScreen { loading, failed(String), firstPlace, shell }`, built by
`init(state:hasLocations:)`. The gate switches on it inside A3's `ZStack`, so the `bootstrap()`
and `listenForPolls()` tasks don't restart when it flips.
- `Features/Places/FirstPlaceView.swift` hosts A4's form with
`PlaceFormModel(existing: appModel.locations, preferredKind: .home, search: MapKitAddressSearch(), create:)`.
`static createFirstPlace(_:apiClient:appModel:)` creates the place, then calls
`reloadLocations()`, which flips the gate to the shell.
- `App/AccountLoadFailedView.swift`: "Couldn't load your account", the
`APIError.message(for:)` text, "Try again" (calls `bootstrap()`) and a "Sign out" link.
- Tests: 5 for every gate state; 3 for `createFirstPlace` (create then reload reaches the
shell; a 409 reaches the form and nothing reloads; a failed reload falls back to `bootstrap()`
and still reaches the shell); 3 snapshots.

Choices the design left open:

- The mockup has no first-place screen, so `FirstPlaceView` copies the sign-in screen's
layout: a clay 56pt square with a `mappin`, "Add a place", "Gyms are ranked by their distance
from this place. You can add more places later.", and an "Add place" button.
- While `.idle` or `.loading`, the gate shows the session-restore spinner, so a new account
never flashes the shell before `FirstPlaceView`.
- `.failed` takes the whole screen. Its "Sign out" link replaces the drawer's, which the gate
hides, so the user is never stuck.
- `FirstPlaceView` has a "Sign out" link too, to leave the wrong account. It doesn't skip the
step, so §9's "can't be dismissed" still holds; drop it if unwanted.
- A failed reload after a successful create isn't shown in the form, where a retry could only
409. It falls back to `bootstrap()` instead.

**Findings for later sprints (A5):**

- Affects A6, A7: see Sprint 4's notes.
- `FirstPlaceView`'s `init(apiClient:appModel:onSignOut:)` builds a new form model and search
each time `RootView`'s body runs; `@State` keeps only the first. Harmless now; hoist the model
if it ever matters.
- On a device only the top of the first address result showed above the keyboard, so
`FirstPlaceView` now scrolls to `PlaceFormView.addressSectionID` when results first appear,
once per search. A6's places sheet should do the same if its form sits behind the keyboard.
- Returning to the map from another screen rebuilt it, so it reloaded and lost zoom and
selection. Deferred at first on 2026-11-03, then fixed the same day; see the follow-ups below.
- X1 should run sign up → first place (type, pick a suggestion, Add place) → shell, check the
new place is the default and selected, and run the failure screen with the backend stopped.

A6, branch `worktree-agent-a4869082c2f158f8d` (`6d5adf5`), merged 2026-11-03 with A8 and A11, and
checked by the user on a device.

- `Features/Places/PlacesView.swift` and `PlacesViewModel.swift`. `AppShell` presents the sheet
from the drawer's "Your places" row and sets `\.showPlaces` for A7.
- `MapKitAddressSearch` has now run against real MapKit on a simulator.

Choices the design left open:

- The mockup has no places sheet, so the layout is new: a header with a close button, inset
white rows, and a pinned "Add a place" button.
- Tapping a row edits it, in a nested sheet. "Make default" is a button in the row.
- Delete needs a swipe and a tap, with no full swipe or confirmation. The button has no
`.destructive` role, since that animates the row away before the request can fail.
- A failed reload after a write shows in the sheet with "Try again", not in the form.
- Addresses wrap to 2 lines, since "Make default" narrows the row.
- The sheet lists home, then work, then other, each in the order added (the user's call). The
shared `appModel.locations` stays in creation order.

Follow-ups on 2026-11-03, from a review of the merge and the user's testing:

- **Place reloads:** `reloadLocations()` keeps only the newest request. An older answer, success
or failure, is dropped and returns false, so it can't undo a newer one.
- **Sign-out:** `AppModel.reset()` runs whenever the session ends, from `RootView`. It clears the
account, returns to `.idle` and the current hour, so the next account starts at the spinner. A
`bootstrap()` or reload in flight can no longer publish into the next account.
- **Keeping the map:** `AppShell` owns `MapViewModel`, so its selection and camera survive a route
change. `MapView(model:onOpenGym:)` fits the camera the first time gyms arrive, including after
a failed first load or a load the slider replaced, and never again.
- **Keeping the gyms:** the list stays in memory until a poll ping, a return after 5+ minutes in
the background (`AppModel.backgroundRefreshInterval`), a slider move or a restart. `AppModel`
refreshes it itself, so a ping isn't missed while another screen shows. A return after 5+ minutes
also goes back to the current hour (the user's call), and the slider follows.

**Findings for later sprints (A6):**

- Affects A7, A13: see Sprint 4's and Sprint 10's notes.
- `PlacesTestServer` stays registered for its host until the next test's server replaces it, so
each suite needs its own host and `.serialized`. A13 could reuse it.
- A ping missed during a short background stay isn't caught up, so the list can be up to 5
minutes behind until the next ping.

A7, branch `worktree-a7-location-switcher` (`abc77ca`), merged 2026-11-03 with A12. On a simulator
against the hosted data, the menu listed the places, picking one flew the map there, and "Edit
places…" opened the sheet.

- `Features/Places/LocationSwitcher.swift`: `LocationSwitcher` (the `Menu`) and `LocationChip` (what
it draws when closed, which is what the snapshots cover).
- The home, work, other order moved to `AppModel.locationsInDisplayOrder`, shared with
`PlacesViewModel.locations`.
- `MapViewModel.flyTo(_:)` returns the region and records it as `cameraRegion`.

Choices the design left open:

- The chip sits right after the menu button, with the `Spacer` after it, not in place of it.
- A place's region is a fixed 0.12° span, close enough for pin labels. The mockup sets a zoom per
place, which `SavedLocation` doesn't have.
- As in the mockup, picking a place also clears the selected gym.
- A change of selected place from anywhere flies the map while it's on screen, including deleting
the selected place in the sheet.

**Findings for later sprints (A7):**

- Affects A13, A14: see Sprint 10's notes.
- A chip snapshot needs a real width. With a bare `.sizeThatFits`, its one-line label collapses.

### Sprint 5 — Memberships (done 2026-11-03)

**Done check:** passed on 2026-11-03. The user ran the Gyms screen on their device, and adding a
gym put an "M" in its pin's dot.

**What was done:** B7. `Gym.is_member: bool` is required on the API model, and `list_gyms`
takes `user_id`. It adds one query for the caller's membership `gym_id`s, so the list is now
five queries. The Swift `Gym` decodes `isMember`, and its fixtures, previews and snapshot
inputs pass it. When B7 merged with B11, gym detail gained `user_id` and its own membership
query (seven queries in all), so `gym.is_member` is set on the detail too.

Follow-up on 2026-10-28 (`1f648fd`): that query is now
`member_gym_ids(session, *, user_id) -> set[int]` in `app/services/memberships.py`, shared by
`list_gyms` and `rank_gyms`. It returns every gym the user belongs to, active or not; callers
only look up the gyms they loaded. Gym detail keeps its own single-gym check.

**Findings for later sprints:**

- Affects B14: `to_api_gym` requires `is_member`, and the rankings payload's `gym` already
carries it. `RankedGym.is_member` is still there for B14 to remove.
- Affects A8 / A9: see Sprint 5's notes.

A9, built 2026-10-31 in a worktree and committed after the user's review and on-device test.

- `GymPinView` takes `isMember: Bool`. `MapViewModel.isMember(_:)` reads
`appModel.memberships`, not `Gym.isMember`.
- 4 member pin snapshots, and a test that the marker follows `appModel.memberships`.

Reworked 2026-11-02 and 2026-11-03 after the user ran it on a device:

- **Marker.** The clay ring read as a busyness color (Packed red), so it is gone. A member
gets a white 8pt bold "M" in the unchanged 14pt dot. The user kept the dot at 14pt, and tried
a forest-green card outline on a device but dropped it because the "M" is clear enough, so
member cards look like any other. Non-member pins and their five snapshots are unchanged; the
four member snapshots were re-recorded.
- **Layering.** Drawing members last in the `ForEach` didn't work on the device: SwiftUI's
`Map` has no z-order and put pins lower on the screen in front (Mosaic Boulders covered a
selected member Benchmark Berkeley). The map is now `Features/Map/GymMapView.swift`, a
`UIViewRepresentable` `MKMapView` that hosts `GymPinView` in each `GymAnnotationView` and sets
`zPriority` from the pure `MapViewModel.zPriority(isSelected:isMember:)`: selected `.max`,
member 750, others `.defaultUnselected`. `drawOrder` / `gymsInDrawOrder` and their three tests
are gone, replaced by two z-priority tests (163 app tests).
- **Labels.** Adding and removing the label changed the pin's height, so on a device the dots
teleported and slid back whenever labels toggled with the zoom. The label is now always laid
out and only faded, so the pin keeps its size. MapKit picks the tapped pin from the annotation
view's frame and ignored a narrowed `point(inside:with:)`, so with labels off the frame shrinks
to a 28pt square on the dot, with the hidden label hanging outside it, and the dot is held on
the same screen spot through the switch. The two dot-only snapshots were re-recorded and now
include the hidden label's blank space.
- `GymMapView` keeps annotations across loads, keyed by slug, and restyles their views in
place. MapKit's selection drives `select` / `clearSelection` (a tap on the bare map clears
it), and the map moves only when `MapView` bumps `regionChange`.

Choices the design left open:

- The selected pin draws above members, following the mockup's `zIndexOffset` (selected 1000,
member 500); the design only says members draw above others.
- No marker until `bootstrap()` loads memberships; there is no `Gym.isMember` fallback.
- Closed member gyms get the marker too.

**Findings for later sprints (A9):**

- The user checked the `MKMapView` switch on a device on 2026-11-03: pin layering, labels from
zoom, tapping pins and the bare map, the card's close button, and poll ticks without flicker.

A8, branch `worktree-agent-a039a9a35d8fb30d0` (`e01c559`, `7185944`), merged 2026-11-03 with A6 and
A11.

- **Gym list:** moved to `AppModel` (the user's call, settling §9's contradiction): `gyms`,
`gymsState`, `loadGyms()`, `loadGymsIfNeeded()`, `isMember(_:)`. `loadGyms()` runs in a task
`AppModel` owns: a repeat for the same hour joins the running load, another hour cancels it, and
leaving a screen doesn't fail it for the next one. `bootstrap()` clears it, since it carries a
per-user `isMember`.
- **Screen:** `GymsView(appModel:onOpenGym:)`, with `GymsContent`, `GymRow` and the pure `GymList`.
Search matches name, city and brand.

Differences from design §9, and choices it left open:

- "Your gyms" rows show a red **Remove**, not Added, following the mockup. Add / Added are for
search results.
- Tapping the empty search field lists every gym not joined under "Gyms to add" (the user's call).
That stays open when scrolling dismisses the keyboard; the field's × exits search in one tap, and
clears any text.
- If a reload fails but a list remains, the screen keeps it and shows no error, since it shows
nothing hour-specific.
- A membership error is a banner under the search field, with OK.

**Findings for later sprints (A8):**

- Affects A13, A14: see Sprint 10's notes.
- `Capsule()` (continuous) at 32pt draws small nubs in snapshots, so use
`Capsule(style: .circular)`. A `.shadow` on a whole container falls on its children too, so put it
on the background shape.
- Two `AuthServiceTests` (`restoresAnExpiredSession…`) failed once under heavy machine load, as
`waitForRestoration` only waits about a second. They passed on every other run.

### Sprint 6 — Logos (done 2026-12-01)

**Done check:** passed on 2026-12-01 on an iPhone, in the X1 walkthrough. The backend log showed
each launch fetching all 16 `/api/gyms/{slug}/logo` URLs once (200) and never again in that
launch; a Retry after a backend restart, with the app still open, fetched none. The 304 was
checked at the API level when B8 merged, since `LogoStore` never sends `If-None-Match` (see A10).

**What was done:** B8. `GET /api/gyms/{slug}/logo` serves `gym_logos` bytes with
`ETag: "<sha256>"`, `Cache-Control: private, max-age=86400` and `Content-Type` from the row.
`Gym.logo_url` is now an absolute URL to that route, or null for a gym without a logo.
Differences from §5: the route also 404s for an inactive gym, and the service takes a
`logo_url_for` callback instead of the `Request`.

**Findings for later sprints:**

- Affects A10: `If-None-Match` is compared weakly and accepts a list or `*`. A 304 has an empty
body and repeats `ETag` and `Cache-Control`. The 404 (`"Gym logo not found"`) is checked
before `If-None-Match`. The route needs the bearer token like every other route, so
`LogoStore` must send it.

A10, branch `worktree-agent-a8178b965abf1c74e` (`a75d298`, `750b86a`, `70efcda`, `015016b`,
`6dacfc3`), merged 2026-10-23. 84 app tests passed on the branch. At merge,
`AppContainer` conflicted with A2 (both added a property); both were kept.

- `APIClient.logo(slug:ifNoneMatch:) -> LogoResponse` (`.image(Data, etag:)` or
`.notModified`) sends the bearer token and accepts a 304; a 404 throws `.badStatus(404)`.
The shared transport is now a private `exchange(...)`, which `send` wraps, and JSON calls
still treat a 304 as `.badStatus(304)`.
- `actor LogoStore` (`Core/State/`): `logo(for slug:) async -> UIImage?` fetches each logo at
most once per launch and shares one request between concurrent callers. A 404 or bytes that
won't decode are remembered as "no logo"; other failures (offline, 5xx, 401) are not, so
the next ask retries. It has its own `APIClient` on `LogoStore.makeSession()` (ephemeral, no
URL cache), built as `AppContainer.logoStore` and injected as `.environment(\.logoStore, …)`
in `BoulderBayApp`.
- `LogoImage(gym:size: 48, tint: nil)` (`DesignSystem/Components/`) shows the logo, or
initials while loading, when `logoUrl` is null, on a 404, or with no store (previews,
snapshots). `LogoChip(name:image:size:tint:)` is the pure drawing view, and
`LogoImage.initials(for:)` is the mockup's rule. The chip is hidden from accessibility, since
the name sits beside it.
- `SelectedGymCard` now uses `LogoImage` in place of its one-letter monogram; its three
snapshots were re-recorded. `GymPinView` is unchanged, since the mockup's pins have no logo.
- 17 new tests, including 5 `LogoChip` snapshots.

Choices the design left open:

- The store fetches by slug against the app's own `baseURL`. `logoUrl` is used only as "this
gym has a logo", so the app doesn't trust the host the server built into it.
- The store never sends `If-None-Match`: its cache lasts the launch, so it never holds an ETag
to revalidate. The conditional request is supported and tested in `APIClient` only.
- The placeholder follows the mockup (a `Theme.surface` chip with `Theme.textSecondary`
initials), not design §9's "clay chip". Radius is `round(size × 0.3)`, font
`max(12, round(size × 0.31))`, and a logo is inset `size × 0.12`.
- `tint` washes the chip with `tint.opacity(0.12)` and draws initials and logo in `tint`, so
brand colours are lost when tinted.
- A cached logo shows the placeholder for one frame on first draw, since reading the actor is
async.

**Findings for later sprints:**

- Affects A11, A13: the sizes to use are in sprints 8 and 10's notes.
- Sprint 6's done check ("a repeat request returns 304") holds at the API level. Through the
app, logos load once per launch and are never re-requested, so no 304 happens on device. A
`refresh` that revalidates would be a small follow-up if wanted.

### Sprint 7 — Gym detail, backend (done 2026-10-22)

**What was done:**

- B9: `load_busyness_inputs(session, gyms, *, at, now) -> BusynessInputs` in
`app/services/gyms.py`. It takes three queries for any number of gyms (none for an empty
list), and `BusynessInputs.resolve_for(gym)` resolves one gym. `list_gyms` uses it; it was
four queries after B9 and is five since B7 added the membership query. Differences from §6: it lives in `services/gyms.py` rather than
`services/busyness.py`, and `resolve_for` is a method.
- B10: `best_time(at, *, timezone, hours, curve) -> ForecastPoint | None` in
`app/services/busyness.py`. It picks the lowest-`busy_pct` hour after `at`'s local hour,
within the same local day, that is at least partly open and has a curve row. Ties go to the
earliest hour, and 0% counts as data. `ForecastPoint.source` was added
(`live` / `observed` / `forecast`, or null for a gap). `open_during` moved here from
`scrape/poll.py`.
- B11: `get_gym_detail(session, slug, *, user_id, at, now, logo_url_for)` in
`services/gyms.py` takes seven queries:
  - 1: the gym.
  - 2–4: `load_busyness_inputs` for the current busyness, so it matches the list exactly.
  - 5: that local weekday's curve.
  - 6: the day's snapshots plus the live window.
  - 7: the caller's membership (added when B7 and B11 merged).

  Other changes:
  - New `local_day()` and `forecast_points()` in `services/busyness.py`.
  - `resolve_open_busyness()` was split out of `resolve_busyness()` so an hour where the gym
  opens partway through isn't blanked. This differs from §6, which says to call
  `resolve_busyness` per point.
  - `requested_instants()` handles the default `at` and the naive-`at` 422. `list_gyms` still
  has its own copy of that check.

**Done check:** passed on 2026-10-22 against the hosted database. At one shared `at`, every
gym's `GET /api/gyms/{slug}` `gym` equalled its `GET /api/gyms` entry. Every open gym had
forecast points, and every `best_time` was a later `forecast` hour or null. The unknown-slug
404 and the naive-`at` 422 also held. In a sample (`bm-berkeley`) there were 15 points with
`forecast` and `live` sources, and 7 hours rows. In the same run, the logo route returned a
PNG with an ETag and then a 304, and all 16 gyms have a `logo_url`.

**Findings for later sprints:**

- Affects A11 / A12: response shape and point rules are in Sprint 8's notes.
- No `observed` points showed up yet, because snapshots have only just started
accumulating. Expect them once the scheduler has been running.
- Pre-existing, low risk: `best_time` builds its hour with `local.replace(hour=...)`, which
could be off by an hour on a DST-transition hour. Gyms open at 6 am or later, so it can't
happen today.
- Affects A1 / A11 / A12: the Swift `ForecastPoint` has no `source` yet (see the A1 note).
- Affects B14: reuse `requested_instants()` rather than adding a third naive-`at` check.

### Sprint 8 — Gym detail, app (done 2026-12-01)

**Done check:** passed on 2026-12-01 on an iPhone, in the X1 walkthrough. Detail opened from the
map card and from Gyms rows, and every section showed, including the forecast chart, the best-time
card and the address, waiver and website links.

**What was done:** A11, branch `worktree-agent-a4bda0a58251dadd6` (`8f68da2`, `d0b250a`, `5862900`),
merged 2026-11-03 with A6 and A8, and checked by the user on a device from both the map card and
Gyms rows. `AppShell` wires `GymsView`'s `onOpenGym` at the merge.

- `APIClient.gymDetail(slug:at:)`; `GymRoute(slug:)` and `.navigationDestination` on the shell;
`AppShell.openGym`; `SelectedGymCard` gained `onOpen`.
- `Features/GymDetail/`: `GymDetailView`, `GymDetailViewModel`, `GymDetailContent` and the pure
`GymDetailFormat`. `at` is `appModel.date(forHour: selectedHour)`, the same as the map.

Differences from design §9, and choices it left open:

- Added from the mockup: a "Member" badge, an "Open in Maps" pill, "42% of capacity" with a
progress bar, and "Website" / "Sign waiver" buttons.
- Left out from the mockup: "Open until X", which repeats hours and busyness; travel time and
distance, which this API doesn't return; the rate note, which has no field.
- Section order follows design §9. The mockup puts busyness right after the header.
- A null address keeps the row and shows the city, since the coordinates still work for Maps.
Empty `hours` hides the section; a missing day in a non-empty list shows "Closed".
- A failed refresh keeps the last good detail and tries again on the next tick; only a first load
shows the failure with Retry. A 404 reads "This gym is no longer available."
- "At 7 PM" uses the gym's timezone, and the map slider the device's. They differ only outside
Pacific time.

**Findings for later sprints:**

- Affects A12, A13: see Sprint 8's and Sprint 10's notes.
- `timezone` on the detail is non-null; an earlier note here said it could be null.
- `gym_hours` has at most one row per day, and a closed day has no row.
- `isSelectedHourNow` isn't time-reactive, so a screen left open past the hour keeps its "Right
now" until it next redraws.

A12, branch `worktree-a12-forecast-chart` (`93ea915`), merged 2026-11-03 with A7, and seen on a
simulator against the hosted data from the map card.

- `Features/GymDetail/Components/ForecastChart.swift` draws the bars and legend.
`GymDetailFormat.forecastBars`, `forecastTicks` and `bestTime` hold the rules, with tests in
`GymDetailForecastFormatTests`.

Differences from design §9, and choices it left open:

- Following the mockup, the chart and best time are inside the busyness card, not separate
sections, and best time is a "Best time to go" column of two lines, not one.
- `source` can't mark past hours, since a finished hour with no readings falls back to the curve
and says `forecast`, so bars compare times. Hours that have ended by the current time dim to 0.3,
wherever the selected hour is (the user's call; the mockup dims from the selected hour). The
selected hour is full strength and the rest 0.8.
- A null `best_time` reads "Closes soon" only when the gym is open with no later hour that day.
Otherwise it reads "No forecast left / today". A day with no points shows no chart or best time.
- Bars use `RectangleMark`: `BarMark` can't set both an x and a y range, and with a y value alone
it draws a thin slab, not a bar.

**Findings for later sprints:**

- None.

### Sprint 9 — Rankings, backend (done 2026-10-23)

**What was done:** B13. `app/services/ranking.py` with the pure
`score(*, busy_pct, is_open, travel_minutes, is_member, weights=DEFAULT_WEIGHTS)`, which is
100 − w_crowd·crowd − w_travel·min(travel, cap) + member_boost − closed_penalty. A closed gym
has crowd 0, an open gym with unknown busyness counts as 50, and a closed member keeps the
boost. `RankingWeights.from_prefs(row)` converts the Decimal columns.
`get_or_create_ranking_prefs(session, user_id)` inserts with `ON CONFLICT DO NOTHING`, then
selects; it does not commit.

*Changed 2026-10-31* (`eabf1c8`, docs `9defcfa`): closed gyms are no longer ranked. With the
defaults, being closed cost exactly as much as being 100% packed (crowd 0, penalty 60), so a
closed gym nearby could outrank an open one. Now:

- `score(*, busy_pct, travel_minutes, is_member, weights=DEFAULT_WEIGHTS)` scores open gyms
only; it lost `is_open`.
- `RankingWeights` is `(w_crowd, w_travel, member_boost, travel_cap_minutes)`.
`from_prefs` ignores `ranking_prefs.closed_penalty`, which stays in the database unused, so
no migration ran. It stays on the model too, or autogenerate would propose dropping it.
- "Open" is `resolve_is_open` at the instant `at`, the map pins' rule. A gym opening at 7:30
is not in the 7 PM ranking.
- 428 backend tests: the two closed-scoring tests were replaced by "a closed gym gets no
travel time" and "every gym closed is an empty list".

B12, branch `worktree-b12-travel` (`7ebdc45`, `ba0d453`), plus `745e3a0` at merge time.

- `app/services/travel.py`: `travel_minutes(...)` reads the cached `travel_times` rows for the
location and gyms in one query. A row is fresh under 30 days for `mapbox`, under 1 hour for
`haversine_fallback`; the cut-off is strict.
- Missing or stale pairs go to the Mapbox Matrix API (`driving`, 5 s timeout, at most 24
destinations per request) when `MAPBOX_TOKEN` is set. Otherwise, or when Mapbox errors,
they get `6 + miles × 2.3` from the haversine distance. All computed pairs are written in
one `INSERT ... ON CONFLICT DO UPDATE`.
- Minutes are rounded half-up to 2 decimals and capped at 9999.99, to fit `numeric(6,2)`.
- `RANKING_RADIUS_METERS` (default 80,467) added to `Settings` and `.env.example`.
- 30 new tests, using a fake session and `httpx.MockTransport`; 100% coverage of
`travel.py`.
- At merge, `app/main.py` sets the `httpx` logger to WARNING: httpx logs request URLs at
INFO, and Mapbox URLs carry `access_token`.

Choices the design left open:

- When Mapbox fails, a stale Mapbox row is overwritten with a fallback row, so an outage
doesn't retry the 5 s call on every request.
- A gym Mapbox can't route to (a `null` in the matrix) gets the fallback on its own.
- Fallback rows store `meters = NULL`, so that column only holds route distances.
- `computed_at` uses the app clock, not Postgres `now()`, so reads and writes agree.
- The service takes the client as an argument; an empty token means fallback only.

**Findings for later sprints:**

- Affects B14: how to put the prefilter, busyness loader, travel times, weights and prefs
row together is in Sprint 9's notes.
- Live Mapbox was checked on 2026-10-23 after the merge; see the B14 done-check note.

B14, branch `worktree-agent-a88b2de0adf9cc3fa` (`19e3cff`, `46db285`, `fc15514`), merged
2026-10-23. Backend checks pass after merging all four branches: 427 tests, 94% coverage, and
100% of the rankings router, model and service.

- `services/locations.py`: `get_default_location(session, *, user_id)` orders by
`is_default DESC, created_at, id` and takes the first, so a user somehow without a default
gets the oldest place. It raises the new `NoLocationsError` when there is none.
- `services/ranking.py`: `within_radius(location, radius_meters)` builds the `ST_DWithin`
prefilter. Its point comes from the location's loaded coordinates, built like the generated
`geog` columns, so the prefilter and the travel times use the same point.
`rank_gyms(...)`, in order:
  1. `requested_instants(at, now)`.
  2. The location: `get_location` with an id, `get_default_location` without one.
  3. Weights via `get_or_create_ranking_prefs`.
  4. Active gyms in the radius.
  5. `load_busyness_inputs`, then (since `eabf1c8`) resolve each gym and keep the open ones.
  6. The caller's membership ids (`member_gym_ids` since `1f648fd`).
  7. `travel_minutes`, for the open gyms only (since `eabf1c8`).
  8. One commit, then score, sort and cut to `limit`.

  The commit runs whenever the location is found, even with no gyms in range or none open,
  since the prefs row may be new. A 404, 409 or 422 never commits.
- Order: score high to low, then name A to Z, then slug, so the order is always stable. This
replaces design §7's "then travel minutes" (the user's call). `limit` applies after the sort.
- Router: `GET /api/rankings?location_id=&at=&limit=`. Settings and the Mapbox client come
through `Depends(get_settings)` and `Depends(get_mapbox_client)`, so tests override both.
It's the first route to take settings that way. The 501 is gone. Errors: 404
`"Location not found"` (an unknown id or another user's, even for a user with no places), 409
`"A saved location is required"` (no id and no places), 422 for a naive `at`.
- Models: `Rankings` is `{at, location, ranked_gyms}`; `LocationRankings` and
`RankedGym.is_member` are gone. There is no `provider` field.
- `backend/CLAUDE.md` lists the tables the route reads and writes.
- 22 new tests, covering the no-token fallback and an `httpx.MockTransport` Mapbox client.

**Done check:** passed on 2026-10-23 against the hosted database. A script drove the real
route through ASGI as a real profile, inside one outer transaction that was rolled back, so
nothing was kept (a follow-up query found none of its places). Mission point
(37.7599, −122.4148), each mode on its own new place so neither read the other's cache:

This check ran before `eabf1c8`, when closed gyms were still ranked; run at an hour when some
gym is closed, those gyms would now be left out.

- **Token unset:** 200, all 16 active gyms ranked, 16 `haversine_fallback` rows with no
meters.
- **Token set:** 200, the same 16 gyms, 16 `mapbox` rows with route meters, about 1.1 s. A
repeat call gave the same minutes and left every row's `computed_at` untouched (cache
hit). It took 0.8 s, so the database round trips, not Mapbox, dominate.
- Both orders were score high to low, then name, with ranks 1..n. `is_member` is on `gym`
only.
- Real driving times moved 7 of 16 gyms. `mv-sf` fell from 4th to 8th (15.9 → 30.6 min) and
`hyperion` rose from 13th to 9th (56.4 → 35.9 min). `mission` (0.7 min away) still ranked
2nd behind `bm-sf` on crowd.
- No `location_id` gave the default place; an unknown id gave 404 `"Location not found"`; a
Sacramento place (outside 50 mi) gave 200 with `[]`; `at` with an offset came back as sent
and `limit=3` held; a naive `at` gave 422; a user with no places gave 409 `"A saved location
is required"`.

**Findings for later sprints:**

- Affects A13, A14: the contract and the Swift reshape are in Sprint 10's notes. Expect
rankings to move noticeably once the server has `MAPBOX_TOKEN` set.
- Pre-existing pattern, now in three routes (`/api/gyms`, `/api/gyms/{slug}`,
`/api/rankings`): the router turns any `ValueError` from the service into a 422, which is
meant for the naive-`at` check. Pydantic's `ValidationError` is a `ValueError`, so a real
model bug in the service would come back as a 422, not a 500. A dedicated exception from
`requested_instants` would fix all three.

### Sprint 10 — Rankings, app (done 2026-11-03)

**Done check:** passed on 2026-11-03 on a simulator, signed in, against the local backend and hosted
data, for Home. At the current hour (9 PM) both showed Mosaic Boulders, Quiet, 29%. At 6 PM both
showed Benchmark San Francisco, Packed, 73%, with the map's slider following the hour set on
Rankings. The best-pick card opened detail at that hour. Not run live: another place, pull to
refresh, a poll ping, the empty list and a stale place, which have unit tests only.

**What was done:** branches `worktree-a13-rankings` (`02be75c`, `1a1a957`) and
`worktree-a14-best-button` (`25a3a25`, built on `02be75c`), merged 2026-11-03. 345 app tests pass on
the merge.

- Shared (`02be75c`): `Rankings` is `{at, location, rankedGyms}`, `LocationRankings` and
`RankedGym.isMember` are gone, and `APIClient.rankings(locationID:at:limit:)` exists.
`AppModel.rankingsForSelection(limit:)` is the one way to ask: it leaves `at` out for the current
hour and, on a 404, reloads the places and ranks the fallback place. `RankingsFormat` holds the
wording.
- A13: `RankingsView`, `RankingsHeader`, `RankingsContent` (`BestPickCard`, `RankedGymRow`) and
`RankingsViewModel`, which owns its load so a cancelled pull to refresh can't fail it.
- A14: `BestPickButton`, `MapViewModel.findBestPick()`, and a banner for "Nothing open near Home at
11 PM" or a failed request. `MapViewModel` lost its unused `apiClient`.

Choices the design left open:

- The header has the mockup's time chip, which opens an hour slider (0–23, like the map's), as well
as the `LocationSwitcher` chip in place of the mockup's segmented places. Moving it sets
`selectedHour`, so the map follows on return.
- A failed refresh keeps the list with a Retry banner; only a first load shows a full failure. A
list for another place or hour is never shown under the new header.
- An open gym with no reading says "Open", with no percentage, in the card, the rows and the "why"
line.
- Travel is rounded and never reads "0 min".
- The check's real data showed two problems, fixed before merging (design §9). The "why" line called
Mosaic "close to Home" at 54 min and a member gym a reason to go while packed, so "close" now needs
20 min or less (the user's call on the rule, my pick of 20) and a packed crowd is never a reason. The
card's tint turned Mosaic's logo into a blob, so `UIImage.hasOwnColors` keeps colored logos (Mosaic,
Movement) untinted on the light chip.
- The map's button sits under the hour slider, right-aligned. It uses `limit=1`, so it agrees with
rank 1 on the screen, and its label follows the hour once a drag ends.
- A 409 shows its message rather than sending the user to onboarding (design §9). The app always
sends `location_id` past the gate, so it can't happen.

**Findings for later sprints:**

- Affects X1: check `PollListener` refetches Rankings within about 20 s of a tick.
- A simulator build made with `CODE_SIGNING_ALLOWED=NO`, as CI does, has no Keychain access. Sign-in
appears to work, then every request fails before it is sent. Build without that flag to run the app.
- `APIError.message(for:)` reports any non-API error as "Couldn't reach the server", including a
missing access token, so that message doesn't prove a network problem.
- Affects X1: a place picked on Rankings doesn't move the map, which isn't mounted then, though its
chip shows the new place on return. Design §9 says the map flies to it; decide whether it should
catch up.
- Snapshot PNG names must be unique across the whole test target: Xcode copies them flat into the
bundle, so two `loading.1.png` in different suites merge cleanly in git and then fail the build
("Multiple commands produce"). A14's is `whileLoading` for this reason.
- `RankingsHeader`'s slider has its own copy of the map's slider logic. Folding them is a small
cleanup.

### Sprint 11 — v1 wrap-up (done 2026-12-01)

**Done check:** passed on 2026-12-01. The X1 walkthrough worked end to end on an iPhone, and
no doc mentions a 501 any more (checked with a search across the README, the three `CLAUDE.md`
files and the plan, design and schema docs).

**What was done:** X3, branch `worktree-x3-health-poll` (`46e39ca`, `4adaf72`), plus
`c51efe9` at merge time. `/health` returns
`{"status": "ok", "last_successful_poll_at": <datetime|null>, "poll_state": "known"|"unknown"}`,
not wrapped in `data` and unauthenticated. The time is `max(busyness_snapshots.observed_at)`
read from the database (design §11), so it counts CLI polls and survives restarts.

- With `poll_state: "known"`, a null time means no snapshot exists yet.
- If the query fails (a `SQLAlchemyError` or an `OSError` such as a refused connection),
`/health` still answers 200, with `poll_state: "unknown"` and a null time, and logs a
warning. That keeps it usable as a liveness check while the database is down. The agent's
version returned 500 here; the user chose 200 at merge.
- The Swift app doesn't call `/health`.

Follow-up on 2026-10-23: `/health` gained a `database` field naming why the read failed, and
timeouts so it never hangs. Four settings, in `Settings` and `.env.example`:
`HEALTH_CONNECT_TIMEOUT_SECONDS` (5), `HEALTH_LOCK_TIMEOUT_MS` (1000),
`HEALTH_STATEMENT_TIMEOUT_MS` (2000) and `HEALTH_TOTAL_TIMEOUT_SECONDS` (8). The connect and
total defaults started at 2 and 3 and were raised the same day, after the live check below.

- The lock and statement timeouts are set with `set_config(..., true)`, so they last only
for the request's transaction.
- `classify_database_error` in `app/main.py`: SQLSTATE `55P03` (lock_timeout) is `locked`;
`57014` (statement_timeout) and `53300` (too many connections) are `overloaded`; class `08`,
any `OSError` (refused, DNS, TLS, and both asyncio timeouts) and a connection SQLAlchemy
invalidated are `unreachable`; anything else is `error`. An `unreachable` connection is
invalidated so the pool doesn't reuse it.
- Checked live against the hosted database: `ok`, `overloaded` (a 1 ms statement timeout
produced a real `57014`) and `unreachable` (a refused port, 0.01 s). `locked` was tested
with fakes only; the live script can hold an `ACCESS EXCLUSIVE` lock on
`busyness_snapshots` for a second, but that wasn't run.

**Findings for later sprints:**

- A cold connection to Supabase took about 1.6–1.8 s in the live check. With the first 2 s
connect timeout, a slightly slower network could make the first `/health` after startup
read `unreachable` while the database was fine, so the default is now 5 s (8 s total). A
real outage now takes up to 5 s to report.
- Waiting for our own connection pool (all connections checked out) looks the same as a slow
connect, so it reads as `unreachable`, not `overloaded`.

**What was done (X1):** the on-device walkthrough, on 2026-12-01, on an iPhone against the local
backend (`--host 0.0.0.0`, the Mac's LAN IP in `Supabase.xcconfig`) and hosted data, scheduler
off. Every flow passed: sign up → first place → map → detail → Gyms → places → Rankings →
the account-load failure screen with the backend stopped, then Try again once it was back →
sign out and in. It closed the done checks of Sprints 4, 6 and 8 (see their entries).

- One fix: the map's hour slider used `.dateTime.hour()`, which follows the phone's 24-hour
setting, while Rankings, the best-pick button and detail always say "7 PM". The slider label and
its VoiceOver value now use `GymDetailFormat.clock`, so the app is 12-hour everywhere (the user's
call). `MapView` has no snapshots, so none changed.

**Findings for later sprints:**

- Affects X2: the hosted project is on the free tier and **pauses after about a week idle**. A
paused project's host stops resolving, and the backend's database calls fail with "tenant/user
… not found". Restore it from the dashboard; the data survives. Worth a line in the README.
- Affects X2: the first request after the database came back returned a 500 (`asyncpg`
"connection is closed") from a pooled connection that died with it. The engine has no
`pool_pre_ping`; adding it would retry that case. Not changed here.
- Affects X2: Supabase's built-in email sender allows about 2 auth emails an hour per project, so
repeated sign-ups hit "email rate limit exceeded". The dashboard's Add user and Invite can't
work around it: they send no `display_name`, so `handle_new_user` rejects the insert. Turning
off "Confirm email" lets the app's sign-up create the session directly, and the app handles
that.
- Not checked live: `PollListener` refetching Rankings within about 20 s of a tick (the scheduler
was off), and pull to refresh's failure banner.
- Decided 2026-12-01 (the user's call): a place picked on Rankings does **not** move the map
(Sprint 10's finding). The map's chip shows the new place on return, and the map stays where it
was. Design §9 still says the map flies to it; X2 updates it.
- Logos are fetched per gym slug, so the four Movement gyms download one mark four times and the
two Benchmark gyms one mark twice: 16 requests for 12 marks per launch. Harmless at this size.
- `GymDetailViewModelTests.theViewRefetchesWhenAPollBumpsLiveRefreshCount` timed out at its 10 s
wait once in a full run and passed alone three times: a flaky timing test.

**What was done (X2):** the docs now say v1 is built.

- `boulder_bay_plan.md`: a status line; "API contract skeleton" (which said routes return 501)
is now "API contract"; the schema section counts ten tables with `gym_logos` and points at
`backend/CLAUDE.md` for the eight revisions; the travel-time cache is per saved place, not "3 ×
16". The "not yet re-run across all 16 gyms" scraper note stays, since nothing records that run.
- `boulder_bay_v1_design.md`: the status is "built", "Still to build" is "What this design
added", the 501 wording is gone, and §9 Places records that a place picked on Rankings doesn't
move the map.
- `README.md`: a "When the hosted project misbehaves" section on the idle pause, the sign-up
email limit and why the dashboard can't create app users. Its `/health` description already
matched the code.
- Root `CLAUDE.md` says v1 is built (`AGENTS.md` is a symlink to it). `backend/CLAUDE.md` and
`app/CLAUDE.md` were already accurate and are unchanged.

**Findings (X2):** None beyond the X1 list above, which holds the leftover follow-ups.
