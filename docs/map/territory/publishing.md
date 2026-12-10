# publishing

## What it is
How the package reaches pub.dev: the version and constraints in `pubspec.yaml`, what `.pubignore` leaves out of the archive, and the CHANGELOG and README sections a release carries.

## Governing decisions
**None.**

## Design model
- No runtime dependency beyond the Flutter SDK; `sdk: ">=3.0.0 <4.0.0"`, `flutter: ">=3.0.0"` (`pubspec.yaml`).
- A `.pubignore` replaces `.gitignore` for publishing, so the usual build exclusions are repeated in it. Without them the archive was 13 MB, and `docs/` raised a layout warning (commit `103fa55`, 2026-07-02). `docs/` is excluded, so this map never ships. `.github/` is not listed and still does not ship: the dry-run's file list (Flutter 3.41.9, 2026-10-24) has no `.github/`.
- A breaking release gets a *BREAKING CHANGES* and a *Migration* section in the CHANGELOG and a migration section in the README (CHANGELOG 3.0.0; commit `103fa55`).
- CI's `flutter pub publish --dry-run` guards every push to `main`.
- **A tag push publishes.** `.github/workflows/publish.yml` calls `dart-lang/setup-dart`'s reusable `publish.yml@v1` on a `v<major>.<minor>.<patch>` tag: a dry-run, the archive, then the publish in the `pub.dev` GitHub environment, which waits for the maintainer's approval. pub.dev accepts it only because its admin page names this repository, the tag pattern `v{{version}}` and that environment, so the tag must equal `pubspec.yaml`'s `version` (dart.dev *Automated publishing*, 2026-11-18). It installs the latest stable Flutter, not CI's pinned `FLUTTER_VERSION`. A manual run (`workflow_dispatch`) builds and checks the archive without publishing (`test-run`).

## Code
- `pubspec.yaml`, `.pubignore`, `CHANGELOG.md`, `README.md`, `LICENSE`
- `.github/workflows/publish.yml`

## Reference behaviour
**None.**

## Cross-cutting invariants
**None.**

## Blast radius
- [ci](ci.md) — its dry-run is the only check that the archive is still valid and small; a new top-level folder lands in the archive unless `.pubignore` lists it.

## Known holes / open
- The `sdk >=3.0.0` / `flutter >=3.0.0` floor is never tested: CI runs only on the pinned 3.41.9 (`.github/workflows/ci.yml`).
- `.codeignore` belongs to dead codebase-dump tooling (comment in `.pubignore`) and is still tracked.
