<div align="center">

<img src="docs/assets/logo.svg" width="112" height="112" alt="TeamUp logo">

# TeamUp

**Find balanced project teammates — not just the friends sitting next to you.**

TeamUp ranks potential teammates out of 100 using a transparent, deterministic
scoring engine, so every suggestion comes with a plain-English reason.

[![Flutter](https://img.shields.io/badge/Flutter-3.44-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.10-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![Supabase](https://img.shields.io/badge/Supabase-Postgres%20%2B%20RLS-3FCF8E?logo=supabase&logoColor=white)](https://supabase.com)
[![Material 3](https://img.shields.io/badge/Material%203-757575?logo=materialdesign&logoColor=white)](https://m3.material.io)
[![CI](https://github.com/AreeshaKhan25/skill-connect/actions/workflows/ci.yml/badge.svg)](https://github.com/AreeshaKhan25/skill-connect/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

</div>

---

## Overview

In most university semester projects and Final Year Projects (FYPs), students group
up with whoever they already know — and end up with four backend developers and
nobody who can design a screen, write a test, or produce the report.

**TeamUp** fixes the matching problem. Students publish a skill profile (what they
have, what they need, what they are interested in, when they are free), and a pure
scoring engine ranks every other student from **0 to 100** against them. Each card
explains *why* it scored what it did, and one tap sends a team request.

Built for the **VisioSpark Intra Campus Mobile App Competition 2026**
(COMSATS University Islamabad, Wah Campus) — targeted at students in semesters 4–8.

### Highlights

| | |
| :-- | :-- |
| **Explainable matching** | A deterministic 0–100 score with zero I/O and zero randomness — every point produces a human-readable reason on the card. |
| **Skill-gap awareness** | Shows exactly which needed skills nobody on your team has yet, and updates the moment a member joins. |
| **Offline-first** | Cache-first startup from `shared_preferences`; network failures fall back to cached data behind an offline banner instead of an error screen. |
| **Atomic team operations** | Requests and team changes run as `SECURITY DEFINER` Postgres RPCs, so accepting a request can never half-apply. |
| **Runs with no backend** | A complete in-memory fake repository implements identical business rules — `--dart-define=FAKE_BACKEND=true`. |
| **Tested** | The scoring engine and the full controller/persistence flow are covered by unit and widget tests. |

---

## Tech Stack

- **Flutter** (Material 3) — UI, with a custom "Soft Editorial Pastel & Jet-Black" design system
- **Supabase** — Postgres, Auth, Row-Level Security, `SECURITY DEFINER` RPCs
- **Provider** (`ChangeNotifier`) — state management
- **SharedPreferences** — per-user offline JSON cache

---

## Quick Start

### Prerequisites
- Flutter SDK (stable channel, Dart 3.x)
- A Supabase project — defaults are pre-configured in [`lib/core/env.dart`](lib/core/env.dart)

### 1. Database setup

Run these two files **in order** in the Supabase **SQL Editor**:

1. [`supabase/schema.sql`](supabase/schema.sql) — creates the tables (`profiles`, `requests`, `teams`, `team_members`),
   enables Row-Level Security, creates the atomic `SECURITY DEFINER` RPCs
   (`send_request`, `accept_request`, `reject_request`, `cancel_request`, `create_team`, `leave_team`, `get_my_team`),
   adds the trigger that seeds three received requests for every new student profile, and adds an
   auto-confirm trigger on `auth.users` so sign-ups work immediately during a live demo.
2. [`supabase/seed.sql`](supabase/seed.sql) — inserts **18 realistic student profiles** across CS, SE, AI, DS,
   Cyber Security and EE (semesters 4–8) with diverse skills, interests, availabilities and project types.

### 2. Run

```bash
flutter pub get

# Against the live Supabase backend (default):
flutter run

# Or force the offline in-memory fake backend at any time:
flutter run --dart-define=FAKE_BACKEND=true
```

### 3. Configuration

Backend values can be overridden at build time rather than edited into source:

```bash
flutter run \
  --dart-define=SUPABASE_URL=https://your-project.supabase.co \
  --dart-define=SUPABASE_ANON_KEY=your_publishable_key
```

| Define | Default | Purpose |
| :-- | :-- | :-- |
| `SUPABASE_URL` | pre-configured demo project | Supabase project URL |
| `SUPABASE_ANON_KEY` | pre-configured publishable key | Client-side publishable key — data is protected by RLS |
| `FAKE_BACKEND` | `false` | Force the in-memory repository, ignoring Supabase entirely |

> The checked-in key is a Supabase **publishable** (anon) key. It is designed to ship inside
> client apps and grants no access beyond what Row-Level Security policies allow.

### 4. Build a release APK

```bash
flutter build apk --release
```

Output: `build/app/outputs/flutter-apk/app-release.apk`
(`android.permission.INTERNET` is declared in [`android/app/src/main/AndroidManifest.xml`](android/app/src/main/AndroidManifest.xml)).

### 5. Run the tests

```bash
flutter test
```

---

## How Matching Works

[`MatchEngine`](lib/data/match_engine.dart) is a **pure, deterministic, unit-tested** scoring engine
(`0–100` points). It contains zero I/O and zero randomness, so scores are 100% reproducible and
easy to explain.

### Needed skills

$$\text{NeededSkills} = \text{my } \texttt{skillsNeeded} \;\cup\; \bigcup_{r \,\in\, \text{team.openRoles}} \texttt{kRoleSkills}[r]$$

When you create a team or accept teammates, open roles automatically feed into what skills the
match engine searches for.

### Scoring weights (0–100 points)

| Factor | Max Points | Formula | Example Reason Generated on Card |
| :--- | :---: | :--- | :--- |
| **1. Skill Fit** | **40** | $40 \times \dfrac{\|\text{candidate.skills} \cap \text{NeededSkills}\|}{\|\text{NeededSkills}\|}$<br>*(If $\text{NeededSkills} = \emptyset$: up to **20 pts** complementary bonus, 5 pts per skill the candidate has that I do not, max 4)* | `"Has 2 skills you need: Flutter, Figma"`<br>*(or `"Brings 3 skills you don't have: ..."`)* |
| **2. Shared Interests** | **25** | $25 \times \text{Jaccard}(I_{\text{me}}, I_{\text{cand}}) = 25 \times \dfrac{\|I_{\text{me}} \cap I_{\text{cand}}\|}{\|I_{\text{me}} \cup I_{\text{cand}}\|}$ | `"3 shared interests: AI, Mobile Apps, Health Tech"` |
| **3. Project Type** | **15** | **15** if `me.projectType == candidate.projectType` (`FYP` or `Semester Project`), else **0** | `"Both doing an FYP"` |
| **4. Availability** | **10** | **10** if any availability slot overlaps (`Flexible` overlaps with every schedule), else **0** | `"Both free on Evenings, Weekends"` or `"Flexible schedule fits yours"` |
| **5. Semester Closeness** | **10** | Same semester $\rightarrow$ **10**; $\pm 1$ semester $\rightarrow$ **6**; otherwise $\rightarrow$ **2** | `"Same semester (7)"` or `"One semester apart"` |
| **Total** | **100** | `sum.round().clamp(0, 100)` (sorted descending; ties broken alphabetically) | Only factors that contribute points add a reason |

### Exclusions & skill gap

- **Exclusions:** yourself and anyone already in your team are excluded from `MatchController.matches`.
- **Skill gap (`MatchController.skillGap`):** every skill in $\text{NeededSkills}$ that neither you nor
  any current member of your team possesses. When a new member joins, the skill gap updates automatically.

---

## Architecture

### Data persistence & offline cache

- **Instant startup cache** — [`CacheStore`](lib/data/cache_store.dart) caches `me`, `profiles`, `requests`
  and `team` as JSON in `shared_preferences`, namespaced by the signed-in `userId`.
- **Cache-first + network refresh** — on launch, controllers immediately hydrate from `CacheStore`
  (`LoadState.ready`) and refresh from Supabase in the background.
- **Offline resilience** — if a network call fails and cached data exists, the controller keeps showing
  the cached data and sets `offline = true` so the UI can show an offline banner. `LoadState.error`
  appears only when no cache exists.
- **Sign-out cleanup** — signing out clears that user's cached entries and drops the persisted session.

### Repository pattern

`Repository` is an abstract interface with two interchangeable implementations —
`SupabaseRepository` (real backend) and `FakeRepository` (in-memory, identical business rules).
The entire UI and state layer is written against the interface, which is what makes the
`FAKE_BACKEND` flag a one-line switch.

### Project structure

```text
lib/
├── main.dart                     # Bootstraps Supabase, CacheStore, AppCoordinator & MultiProvider
├── core/
│   ├── constants.dart            # kDepartments, kSemesters, kSkills, kInterests, kProjectTypes, kAvailability, kRoles, kRoleSkills
│   ├── env.dart                  # Supabase URL, publishable key & FAKE_BACKEND flag
│   ├── errors.dart               # AppException & friendlyError() translator for Auth/Postgrest/Socket errors
│   └── validators.dart           # Pure input validators for forms & controllers
├── models/
│   └── models.dart               # LoadState, RequestStatus, AuthStatus, Profile, TeamRequest, TeamMember, Team, MatchResult, DiscoverFilters, SortOption
├── data/
│   ├── match_engine.dart         # Pure 0-100 Smart Match & Skill Gap engine
│   ├── sample_data.dart          # 18 realistic student profiles + seeded request messages
│   ├── cache_store.dart          # Per-user JSON cache on top of shared_preferences
│   ├── repository.dart           # Abstract Repository interface
│   ├── supabase_repository.dart  # Real Supabase implementation (tables + SECURITY DEFINER RPCs)
│   └── fake_repository.dart      # In-memory implementation with identical business rules
├── state/
│   ├── base_controller.dart      # LoadState, offline flag, error message & safe notifyListeners
│   ├── auth_controller.dart      # signUp, signIn, signOut & persistent session listener
│   ├── profile_controller.dart   # My profile CRUD, validation & completeness meter (0..1)
│   ├── discover_controller.dart  # Search (name/skill), 4 filters & 3 sort options
│   ├── match_controller.dart     # Ranked MatchResults, matchFor(id) & team skillGap
│   ├── requests_controller.dart  # Sent/Received requests, pending badge count, send/accept/reject/cancel
│   ├── team_controller.dart      # My team state, create team, leave/disband team
│   ├── app_coordinator.dart      # Wires controllers together across auth/profile changes
│   └── state.dart                # Barrel export for the UI layer
├── theme/
│   └── app_theme.dart            # Design tokens, light/dark themes, constellation logo & wordmark
└── ui/
    └── app_root.dart             # Material 3 screens & widgets

supabase/
├── schema.sql                    # Tables, RLS policies, atomic RPCs & triggers
└── seed.sql                      # 18 sample student profiles (generated by tool/gen_seed.dart)

test/
├── match_engine_test.dart        # Unit tests for scoring weights, reasons, ranking & skill gap
├── controllers_test.dart         # End-to-end controller & persistence QA test
└── responsive_ui_test.dart       # Widget tests across screen sizes
```

---

## Demo

A timed two-minute walkthrough for the competition — covering auth, profile setup, discovery and
filters, smart match, requests and team formation — is in **[`DEMO_SCRIPT.md`](DEMO_SCRIPT.md)**.

---

## Contributing

Contributions are welcome. See **[`CONTRIBUTING.md`](CONTRIBUTING.md)** for the development setup,
coding conventions and pull-request process.

---

## License

Released under the [MIT License](LICENSE).
