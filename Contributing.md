# Contributing

Issues and pull requests are welcome. Please open an issue before large changes.

## Before you start

1. Follow [Setup](Setup)
2. Check existing issues and PRs to avoid duplication
3. For large or controversial work, agree on the approach in an issue first

## Branch and PR

1. Branch from `main` (`fix/…`, `feat/…`, `docs/…`)
2. Keep the change focused; avoid unrelated refactors in the same PR
3. Add or update tests when needed
4. Verify locally:

```bash
INCLUDE_UI_TESTS=0 ./scripts/run_tests.sh
```

Also run UI smoke if you changed UI or user flows.

5. Open a PR with a short why/what summary. If you touch SwiftData, state **migration impact** and **risk to existing user data**.

CI (`iOS Tests`) runs unit + UI tests on `main` pushes and PRs; it should stay green.

## Code conventions

- Match existing SwiftUI / SwiftData style; avoid unnecessary abstraction
- Stay strict-concurrency friendly
- User-facing strings go in `Localizable.xcstrings` (TR + EN; premium surfaces also ship AR / DE / IT)
- Do not add third-party SDKs or analytics

### SwiftData / persistence (required)

Users trust local trips, vehicles, places, and categories. Data loss on update is not acceptable.

- Add / remove / rename `@Model` fields only with a versioned migration (`TrailhoundSchemaMigration`, `ModelContainerFactory.currentSchemaVersion`)
- No silent store reset or “clean slate” in production paths
- Prefer read-path optimizations (filters, caches, query shape) over new stored fields when migration cost is high
- Empty in-memory tests alone are not enough — consider an on-disk store

Typical touchpoints: `ModelContainerFactory.swift`, `TrailhoundSchemaMigration.swift`, `Trailhound/Models/*`.

## Good contribution types

- Bug fixes with regression tests
- Performance (read path, list/map) — see [PERFORMANCE.md](https://github.com/nurettinbas/Trailhound/blob/main/docs/PERFORMANCE.md)
- Accessibility and L10n gaps
- Documentation (README, `docs/`, wiki)
- Test coverage (especially recording / migration / export)

## Discuss first

- Schema / migration
- Recording policy (GPS filtering, battery, background)
- New platforms (Watch, Mac, …)
- Product behavior changes (Shortcuts, privacy radius, auto-delete)

## Author checklist

- [ ] Goal is clear; scope is narrow
- [ ] Relevant tests pass
- [ ] If SwiftData changed: migration plan exists, or “no impact” is justified
- [ ] New UI copy is localized
- [ ] No unnecessary changes to signing / App Group / bundle IDs

## Contact

- Bugs / features: GitHub Issues
- Code review: Pull Requests

License: [MIT](https://github.com/nurettinbas/Trailhound/blob/main/LICENSE)

## Related pages

- [Setup](Setup)
- [Architecture](Architecture)
- [Appearance](Appearance)
- [Stats](Stats)
- [Fuel Estimation](Fuel-Estimation)
- [Shortcuts](Shortcuts)
- [Travel Journal](Travel-Journal)
- [Vehicle Care](Vehicle-Care)
