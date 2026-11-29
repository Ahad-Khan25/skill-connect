# Contributing to TeamUp

Thanks for your interest in improving TeamUp. This guide covers how to get the project
running locally, the conventions the codebase follows, and how to get a change merged.

## Getting set up

```bash
git clone https://github.com/AreeshaKhan25/skill-connect.git
cd skill-connect
flutter pub get
```

You do **not** need a Supabase project to develop against. The in-memory fake backend
implements the same business rules as the real one:

```bash
flutter run --dart-define=FAKE_BACKEND=true
```

If you want to work against a real backend, create a Supabase project, run
`supabase/schema.sql` then `supabase/seed.sql` in its SQL Editor, and pass your own values:

```bash
flutter run \
  --dart-define=SUPABASE_URL=https://your-project.supabase.co \
  --dart-define=SUPABASE_ANON_KEY=your_publishable_key
```

## Before you open a pull request

Run all three. CI runs the same checks and will fail the PR otherwise.

```bash
dart format --set-exit-if-changed .
flutter analyze
flutter test
```

## Architecture conventions

The codebase is layered, and changes should respect the boundaries:

| Layer | Directory | Rule |
| :-- | :-- | :-- |
| Core | `lib/core/` | Pure constants, validators and error translation. No Flutter widgets, no I/O. |
| Models | `lib/models/` | Plain data classes with `toJson`/`fromJson`. No business logic. |
| Data | `lib/data/` | Repositories and the match engine. All I/O lives behind the `Repository` interface. |
| State | `lib/state/` | `ChangeNotifier` controllers. These talk to `Repository`, never to Supabase directly. |
| UI | `lib/ui/`, `lib/theme/` | Widgets read state via `Provider`. No business logic in widgets. |

A few rules worth calling out:

- **`MatchEngine` must stay pure.** No I/O, no randomness, no clock reads. Its determinism is
  what makes scores reproducible and testable — if you change scoring, update
  `test/match_engine_test.dart` in the same PR.
- **Add to both repositories.** Any new method on `Repository` needs an implementation in
  *both* `SupabaseRepository` and `FakeRepository`, with matching behaviour.
- **Keep secrets out of source.** Use `String.fromEnvironment` and `--dart-define`.
  Never commit a Supabase *service role* key — only publishable/anon keys belong in the client.
- **Follow the design tokens.** Use `AppTokens` / `AppPalette.of(context)` rather than
  hardcoding colours, so light and dark mode stay consistent.

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat(match): weight availability overlap by number of shared slots
fix(cache): clear per-user keys on sign-out
docs(readme): document the FAKE_BACKEND define
test(engine): cover the empty-needed-skills branch
```

Common types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`.

## Pull request process

1. Branch off `main` (`feat/your-change`, `fix/the-bug`).
2. Keep the PR focused — one logical change.
3. Make sure format, analyze and test all pass.
4. Fill in the PR template, and include before/after screenshots for any UI change.
5. Link the issue the PR closes, if there is one.

## Reporting bugs

Open an issue using the **Bug report** template. The most useful reports include the
device and OS, whether you were on the real or fake backend, the steps to reproduce,
and the output of `flutter doctor -v`.
