# Architecture

Trailhound is a native SwiftUI + SwiftData app: offline-first, no account, no cloud, no third-party SDKs.

## High level

```
┌─────────────────────────────────────────────────────────┐
│  Trailhound (app)                                       │
│  App → Views / ViewModels → Services → SwiftData Models │
└───────────────┬──────────────────────────▲──────────────┘
                │ App Group                │
                ▼                          │
┌──────────────────────────┐    ┌─────────────────────────┐
│ TrailhoundShared         │◄───│ TrailhoundWidget        │
│ Recording bridge, Live   │    │ WidgetKit + Live        │
│ Activity attrs, L10n     │    │ Activity + intents      │
└──────────────────────────┘    └─────────────────────────┘
```

Recording controls (widget, Live Activity, deep links, App Intents) reach the main app through the App Group (`RecordingControlBridge` / `AppSettings`). `TripRecordingService` writes points via CoreLocation.

## Directory layout

```
Trailhound/
├── App/              # Entry, bootstrap, scene lifecycle
├── Models/           # SwiftData @Model types
├── Services/         # Location, recording, geocoding, export, pairing, vehicle care
│   └── Recording/    # Movement policy, sync, diagnostics
├── Views/            # SwiftUI screens (Pairing, VehicleCare, …)
├── ViewModels/       # List, detail, stats, vehicle cost snapshots
├── Intents/          # App Intents / Siri Shortcuts
└── Utilities/        # L10n, migration, ModelContainer, live-follow camera/presentation, …

TrailhoundShared/     # App Group bridge
TrailhoundWidget/     # Widget + Live Activity
TrailhoundTests/      # Unit / integration (incl. VehicleCare/)
TrailhoundUITests/    # UI smoke (XCUITest)
scripts/              # CI simulator + xcodebuild
docs/                 # Battery, design system, Stats, performance, TestFlight, privacy, support
```

## Data layer (SwiftData)

Persistent models (`Trailhound/Models/`):

| Model | Role |
|-------|------|
| `Trip` | Trip (distance, duration, avg fuel cost, optional per-trip consumption/unit price, dynamic/VSP fuel cost, night/cruise/stop derived fields, optional journal + smart-category suggestion) |
| `TripPoint` | GPS points |
| `TripStop` | Dwell / stop |
| `TravelJournal` | Named group of completed trips (Seyahat); denormalized totals for the Travels list |
| `VehicleProfile` | Vehicle (petrol, diesel, hybrid, EV; optional `photoFileName` avatar) |
| `VehicleSchedule` | Care due dates / reminders (inspection, insurance, service, …) |
| `VehicleExpense` | Paid vehicle costs (separate from schedules) |
| `SavedPlace` | Home/work etc. + privacy radius |
| `UserCategory` | Personal / business / custom categories |
| `MatchedRoutePoint` | Frequent-route matching |
| `TripDailyRollup` | Daily aggregate (derived; includes cruise/stop and avg + dynamic fuel totals) |

Supporting enums: `VehicleCareEnums` (`VehicleScheduleKind`, `VehicleExpenseCategory`, due state helpers).

Product rules for schedules vs expenses: [Vehicle Care](Vehicle-Care). Product rules for Seyahat grouping: [Travel Journal](Travel-Journal).

### Schema and migration

- Version: `ModelContainerFactory.currentSchemaVersion` (currently **20**)
- Schemas: `TrailhoundSchemaMigration.swift` (`TrailhoundSchemaV5` … `V20`)
- Production container: `ModelContainerFactory.makeSafe()` — on-disk store `Trailhound.store`
- Tests: `makeInMemory()` and migration-plan tests (incl. vehicle-care migration coverage)
- **V15:** optional cruise / stop derived fields on `Trip` (`cruiseSpeedKmh`, `cruiseDurationSeconds`, `stopDurationSeconds`) plus matching totals on `TripDailyRollup`; backfilled by `TripDerivedBackfillService`, rollups rebuilt. Shown on trip detail and Stats (summary cards + daily charts). Formula lives in `TripSpeedProfile` (no extra schema fields): **cruise** is moving metres / moving time; **stop** is every interval whose implied speed is below 5 km/h, including multi-minute stands with GPS wander (merge-length gaps are ignored); trip detail shows **travel time** (moving duration, beside clock duration), **most common** (mode of driving pace ≥20 km/h, neighbour-blended; queue crawl does not win the card) and **median** (50th percentile of all moving time). `speedProfileVersion` / `rebuildVersion` bump when the formula changes so existing trips are rewritten — not a schema migration.
- **V16:** optional per-trip fuel estimate inputs on `Trip` (`fuelConsumptionPer100`, `fuelUnitPrice`). Additive only — existing trips keep stored `estimatedFuelCost` until re-saved. Defaults come from the vehicle’s average consumption and Settings fuel/charge price; trip detail **Avg fuel calculate** (with ?) overrides them and previews **Avg fuel estimate**. UI label **Avg fuel** = distance × consumption × unit price (`FuelCostCalculator`), shown as currency · litres (or kWh) next to **Estimated**. Property name stays `estimatedFuelCost`.
- **V17:** optional `Trip.mostCommonSpeedKmh` plus rollup weight/product totals. Additive only — existing trips stay intact and are backfilled; Stats shows a **most common** summary card and daily chart (duration-weighted mean of each trip’s driving-pace mode). Median stays trip-detail-only.
- **V18:** optional `Trip.dynamicFuelCost` plus `TripDailyRollup.dynamicFuelCost`. Additive only — existing trips open with `nil` and are backfilled off the main thread; rollups rebuild (`rebuildVersion` 9). UI label **Estimated** uses Jiménez VSP + Willans/VT-CPFM over the GPS trace (idle included), scaled to the trip’s catalog `C₀` (`TripFuelEstimate`). Does **not** rewrite avg `estimatedFuelCost`. Stats shows both totals and a dual daily fuel chart; list chip prefers Estimated when present.
- **V19:** `TravelJournal` plus optional `Trip.journalID`. Additive only — existing trips open unassigned. Trips tab segment **Trips | Travels**; optional suggestion chip; Stats **Travel** filter. See [Travel Journal](Travel-Journal).
- **V20:** optional smart-category fields on `Trip` (`pendingSuggestedCategoryID`, `pendingSuggestionReasonRaw`, `categoryOriginRaw`). Additive only — existing rows keep stored `categoryRaw`. Settings toggle + work hours; list-row swipe accepts; nothing is applied automatically (`TripCategorySuggester`: frequent-route histogram, Home/Work places, weekday hours).

**User data is sacred.** Adding, removing, or renaming `@Model` properties requires a versioned migration. Resetting the store on a normal release is not acceptable; `resetStoreWithBackup()` is last-resort disaster recovery only (on-disk `Trailhound.store.backup-*`). If the store cannot open, surface a clear error — do not silently replace the database with an empty store. There is no Settings restore UI.

See also `docs/PERFORMANCE.md` in the repo.

## Runtime bootstrap

`TrailhoundApp` → `AppServices.modelContainer` → `AppRuntime`:

1. `bootstrapRecording` — recording service + ModelContext, launch reconcile
2. Full bootstrap — geocoding retry, cleanup, rollup/backfill, notifications (incl. vehicle-care reschedule), etc.

Core services:

- `LocationService` — CoreLocation
- `TripRecordingService` — session, pause/resume, point writes
- `GeocodingService` / `GeocodingRetryService` — offline-first reverse geocode
- `ExportService` — JSON, CSV, GPX, KML
- `VehiclePairingService` — Shortcuts / vehicle pairing
- `VehiclePhotoStore` — on-disk avatar thumbs; source chooser → ~70% gallery/camera overlay → framing
- `TripMapSnapshotCache` — list, travel-mosaic, and share-card route thumbs; memory/disk keyed by trip **and** appearance (`{uuid}-light.jpg` / `{uuid}-dark.jpg`); MapKit `traitCollection` on miss only
- `AppIconSync` — selected `shellPalette` → alternate Home Screen icon (coalesced `setAlternateIconName`); Sky keeps the primary Liquid Glass icon
- `DevLog` — on-device sanitized recording diagnostics (30-day / 2 MB cap). Settings → About → **Report a problem** mails or shares `trailhound-debug.txt`. There is no Dev Log tab.
- `VehicleCareDueCalculator` / `VehicleCareSummaryStore` — due state + shared UI summary
- `VehicleCareNotificationScheduler` — local care reminders
- `VehicleScheduleCompletionService` — mark-done / rollover
- `TravelJournalTotals` / `TravelJournalSuggester` — journal membership totals and opt-in suggestions
- `TripCategorySuggester` — pending Personal/Business suggestion (not auto-applied)
- `AppLockService` — Face ID lock
- `TripRollupService` / `TripDerivedBackfillService` — derived metrics

## UI layer

- **Views:** Trip list (care overdue banner; **Trips | Travels** segment; route thumbnails follow Light/Dark **and** the selected palette), travel journal detail (multi-route map), trip detail (full-screen MapKit polyline + fixed-height details card; toolbar expands the map in place — card is not user-resizable; summary metrics pack left-to-right in a 3-column grid — **travel time** next to duration, cruise, most-common / median speeds, stop time, **Avg fuel** and **Estimated** fuel both as currency · volume; **Avg fuel calculate** section with ? plus **Avg fuel estimate** preview for consumption/price; **share card** with privacy-clipped route in the current Light/Dark palette plus matching app mark; **Add to travel**), active recording, **live follow map** (transparent cover; `LiveFollowMapKitView` completed-chunk history + growing tail; 60 fps display-link camera with speed-based eye distance; heading puck on overview; keep-awake; start/pause pins — see [Live Follow](Live-Follow)), stats (Swift Charts + vehicle cost charts + daily cruise / most-common / stop / night driving / dual avg+estimated fuel; polarity-aware MoM strip, vehicle expense ranking, deferred year-in-review), settings (Appearance System/Light/Dark + 20-color palette; smart-category toggle; **Report a problem**), Pairing, Vehicle care detail / editors
- **ViewModels:** List paging, detail reveal, `StatsSnapshotLoader` / `StatsTrend` / `StatsYearAwardsLoader`, `VehicleCostSnapshotLoader`
- **L10n:** `Localizable.xcstrings` (TR + EN)

## Design system / Glass engine

One stored hue (`ShellPalette`, App Group `shellPalette`; default Sky) plus Light / Dark / System (`AppearanceMode`). Light is an **open frosted wash** of that family with white type (`GlassContrast` mid-family tint — not chrome plates). Dark is a deep shade of the same color. Reduce Transparency uses opaque mid-family fill.

`GlassEngineResolver` (`GlassEngine.swift`) chooses **solid** (Reduce Transparency / frozen map panels), **material** (dark, iOS 17/18, list rows), or **native** (`glassEffect` + `GlassEffectContainer` on iOS 26+ standalone cards/chips/chrome only). List rows never host native glass. Tokens: `GlassPalette.swift` / `GlassContrast.swift`. Root shell: `.onGlassShell()`. Home Screen icon: `AppIconSync`.

Product flow: [Appearance](Appearance). Tokens: [Design system](https://github.com/nurettinbas/Trailhound/blob/main/docs/DESIGN_SYSTEM.md). No schema change.

## Trip & Stats filters

- Trips and Stats keep **independent** filter state (not synced across tabs).
- Shared filter dimensions: date (Trips chips), period (Stats chips), category, vehicle, **favorite place**, and on Stats a **Travel** journal field. Stats uses titled one-line selection fields plus **Clear All** (not a dense picker grid).
- Favorite place matches a trip when `startPlaceName` **or** `endPlaceName` equals the selected `SavedPlace.name` (no place ID on `Trip`; no schema change).
- Stats: category / vehicle / place / journal scope trip summary **and** chart series; the monthly goal ring and year-in-review card stay unfiltered.
- Place, journal, or category chips **hide** expense MoM and vehicle $/km (expenses have no those dimensions). Vehicle filter still scopes recorded expenses. In-progress month comparison uses the same days last month (MTD), not the full prior month.
- Comparison does **not** add a third store scan on tab open: MoM is a slice of the existing trip/cost snapshots; year awards load after the first snapshot from rollups + expenses only (schema still **V20**).
- Stats **card chrome** (2-up + nested tiles, one `glassCard` per List row) is documented on [Stats](Stats) — no schema change.
- Performance: place or journal filter on Stats forces the trip fetch path (rollups have no those dimensions); see [Performance notes](https://github.com/nurettinbas/Trailhound/blob/main/docs/PERFORMANCE.md).

## Extensions and intents

- **App Intents:** Start / Pause / Resume / End trip. *Start trip* requires **Vehicle**. For Personal Automations, bind vehicle in a named Shortcut then **Run Shortcut** (automation UI often hides the picker).
- **Widget (Home / Lock):** recording state and controls (iOS 17+)
- **Live Activity (iOS 18+):** Lock Screen + Dynamic Island; CarPlay Dashboard uses `activityFamily.small` with four equal columns (vehicle icon, duration, distance, speed). CarPlay is non-interactive (no pause/stop on the tile). Declared via `supplementalActivityFamilies([.small])` in `TrailhoundWidget`.
- **Deep link / App Group:** widget or shortcut request → app foreground → recording
- **Care notification tap:** opens Pairing → that vehicle’s care screen

Product decision for auto start/stop: not in-app Bluetooth audio-route; **Shortcuts Personal Automations**.

## Test layout

| Target | Contents |
|--------|----------|
| `TrailhoundTests` | Recording, pairing, data/migration, ViewModels, export, utilities (incl. live follow), VehicleCare |
| `TrailhoundUITests` | UI smoke |
| `scripts/run_tests.sh` | Single entry for local + CI |

When changing SwiftData, update migration tests; do not rely only on empty in-memory containers.

## Intentional limits

- iPhone-first (iPad runs as iPhone app)
- No macOS / visionOS / tvOS
- No analytics / tracking / third-party SDKs
- No public Dev Log tab — support uses Settings → **Report a problem** only
