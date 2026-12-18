# Architecture

Milehound is a native SwiftUI + SwiftData app: offline-first, no account, no cloud, no third-party SDKs.

## High level

```
┌─────────────────────────────────────────────────────────┐
│  Milehound (app)                                       │
│  App → Views / ViewModels → Services → SwiftData Models │
└───────────────┬──────────────────────────▲──────────────┘
                │ App Group                │
                ▼                          │
┌──────────────────────────┐    ┌─────────────────────────┐
│ MilehoundShared         │◄───│ MilehoundWidget        │
│ Recording bridge, Live   │    │ WidgetKit + Live        │
│ Activity attrs, L10n     │    │ Activity + intents      │
└──────────────────────────┘    └─────────────────────────┘
```

Recording controls (widget, Live Activity, deep links, App Intents) reach the main app through the App Group (`RecordingControlBridge` / `AppSettings`). `TripRecordingService` writes points via CoreLocation.

## Directory layout

```
Milehound/
├── App/              # Entry, bootstrap, scene lifecycle
├── Models/           # SwiftData @Model types
├── Services/         # Location, recording, geocoding, export, pairing, vehicle care
│   └── Recording/    # Movement policy, sync, diagnostics
├── Views/            # SwiftUI screens (Pairing, VehicleCare, …)
├── ViewModels/       # List, detail, stats, vehicle cost snapshots
├── Intents/          # App Intents / Siri Shortcuts (recording + read-only questions)
├── Intelligence/     # Query engine, keyword parser, formatter, on-device model gate and runner
└── Utilities/        # L10n, migration, ModelContainer, live-follow camera/presentation, …

MilehoundShared/     # App Group bridge
MilehoundWidget/     # Widget + Live Activity
MilehoundTests/      # Unit / integration (incl. VehicleCare/)
MilehoundUITests/    # UI smoke (XCUITest)
scripts/              # CI simulator + xcodebuild
docs/                 # Battery, design system, Stats, performance, TestFlight, privacy, support
```

## Data layer (SwiftData)

Persistent models (`Milehound/Models/`):

| Model | Role |
|-------|------|
| `Trip` | Trip (distance, duration, avg fuel cost, optional per-trip consumption/unit price, GPS-adjusted estimated fuel + volume, night/cruise/stop derived fields, start/end locality + country, optional journal + smart-category suggestion) |
| `TripPoint` | GPS points |
| `TripStop` | Dwell / stop |
| `TravelJournal` | Named group of completed trips (Seyahat); denormalized totals for the Travels list |
| `VehicleProfile` | Vehicle (petrol, diesel, LPG, hybrid, EV; optional `photoFileName` avatar; optional odometer anchor, V24; optional `fuelTankCapacityLitres`, V26). LPG is a new raw value on the existing string — no schema bump |
| `VehicleSchedule` | Care due dates / reminders (inspection, insurance, service, …) |
| `VehicleExpense` | Paid vehicle costs (separate from schedules). Optional `receiptFileName` points at a JPEG on disk (V23); image bytes are never in the store. Optional `fuelVolume` and `isFullTank` on fuel rows (V26). Category is the existing string `categoryRaw` (fuel, traffic insurance, casco, service, inspection, repair, accessory, HGS, parking, MTV, other) — new cases do not bump the schema |
| `VehicleFuelCalibration` | Per-vehicle estimated-fuel bias from measured L/100 (V22; derived) |
| `SavedPlace` | Home/work etc. + privacy radius; optional `createdAt` (V25) for the destination list order |
| `UserCategory` | Personal / business / custom categories |
| `MatchedRoutePoint` | Frequent-route matching |
| `FrequentRouteAggregate` | Derived start→end corridor totals for the Stats habit map (V21) |
| `AchievementProgress` | Persisted badge progress / unlock timestamps (V21; unlocks are not revoked on delete) |
| `VisitedLocality` | Distinct privacy-safe city names for city badges (V21; derived) |
| `TripDailyRollup` | Daily aggregate (derived; includes cruise/stop, avg + estimated fuel totals and volumes) |

Supporting enums: `VehicleCareEnums` (`VehicleScheduleKind`, `VehicleExpenseCategory`, due state helpers).

Product rules for schedules vs expenses: [Vehicle Care](Vehicle-Care). Product rules for Seyahat grouping: [Travel Journal](Travel-Journal). Product rules for Avg vs Est. fuel: [Fuel Estimation](Fuel-Estimation).

### Schema and migration

- Version: `ModelContainerFactory.currentSchemaVersion` (currently **26**)
- Schemas: `MilehoundSchemaMigration.swift` (`MilehoundSchemaV5` … `V26`)
- Production container: `ModelContainerFactory.makeSafe()` — on-disk store `Milehound.store`. A folder that still has `Trailhound.store` is renamed to `Milehound.store` on first open, with its `-wal` and `-shm` files. Trips are kept.
- Tests: `makeInMemory()` and migration-plan tests (incl. vehicle-care migration coverage, a real V22 store opening under V23, and a real V24 disk store opening under V25 with places and trips kept)
- Do **not** pass `MilehoundMigrationPlan` to a runtime disk `ModelContainer` — SwiftData aborts with duplicate version checksums. The live tip schema is a single enum (**V26**).
- **V15:** optional cruise / stop derived fields on `Trip` (`cruiseSpeedKmh`, `cruiseDurationSeconds`, `stopDurationSeconds`) plus matching totals on `TripDailyRollup`; backfilled by `TripDerivedBackfillService`, rollups rebuilt. Shown on trip detail and Stats (summary cards + daily charts). Formula lives in `TripSpeedProfile` (no extra schema fields): **cruise** is moving metres / moving time; **stop** is every interval whose implied speed is below 5 km/h, including multi-minute stands with GPS wander (merge-length gaps are ignored); trip detail shows **travel time** (moving duration, beside clock duration), **most common** (mode of driving pace ≥20 km/h, neighbour-blended; queue crawl does not win the card) and **median** (50th percentile of all moving time). `speedProfileVersion` / `rebuildVersion` bump when the formula changes so existing trips are rewritten — not a schema migration.
- **V16:** optional per-trip fuel estimate inputs on `Trip` (`fuelConsumptionPer100`, `fuelUnitPrice`). Additive only — existing trips keep stored `estimatedFuelCost` until re-saved. Defaults come from the vehicle’s average consumption and Settings fuel/charge price; trip detail **Avg fuel calculate** (with ?) overrides them and previews **Avg fuel estimate**. UI label **Avg fuel** = distance × consumption × unit price (`FuelCostCalculator`), shown as currency · litres (or kWh) next to **Estimated**. Property name stays `estimatedFuelCost`.
- **V17:** optional `Trip.mostCommonSpeedKmh` plus rollup weight/product totals. Additive only — existing trips stay intact and are backfilled; Stats shows a **most common** summary card and daily chart (duration-weighted mean of each trip’s driving-pace mode). Median stays trip-detail-only.
- **V18:** optional `Trip.dynamicFuelCost` plus `TripDailyRollup.dynamicFuelCost`. Additive only — existing trips open with `nil` and are backfilled off the main thread. UI label **Estimated** is GPS-adjusted fuel for this trip (`TripFuelEstimate`). Does **not** rewrite avg `estimatedFuelCost`. Stats shows both totals and a dual daily fuel chart; list chip prefers Estimated when present. The live formula is **v6**: catalog `C₀` plus additive GPS litres (speed shape, idle, transient, cold start). Traffic is a label, not a multiplier. Not a pump reading. See [Fuel Estimation](Fuel-Estimation).
- **V19:** `TravelJournal` plus optional `Trip.journalID`. Additive only — existing trips open unassigned. Trips tab segment **Trips | Travels**; optional suggestion chip; Stats **Travel** filter. See [Travel Journal](Travel-Journal).
- **V20:** optional smart-category fields on `Trip` (`pendingSuggestedCategoryID`, `pendingSuggestionReasonRaw`, `categoryOriginRaw`). Additive only — existing rows keep stored `categoryRaw`. Settings toggle + work hours; list-row swipe accepts; nothing is applied automatically (`TripCategorySuggester`: frequent-route histogram, Home/Work places, weekday hours).
- **V21:** optional `Trip.startLocality` / `endLocality` / `startCountryCode` / `endCountryCode` plus derived `FrequentRouteAggregate`, `AchievementProgress`, and `VisitedLocality`. Additive only — existing trips stay intact; locality backfills from geocoding. Recap-tab cards (year recap, badges, frequent-route map, month forecast, year awards) and extra Home Screen widgets (goal ring, last trip, cost forecast) sit on this schema. Derived tables rebuild from `Trip` (and expenses for cash); GPS `points` are not faulted on the delta path. Product flow: [Recap](Recap).
- **V22:** optional GPS-fuel volume / measurement fields on `Trip` (`dynamicFuelVolume`, `dynamicFuelRatePer100`, `dynamicFuelModelVersion`, …), matching volume totals on `TripDailyRollup`, and `VehicleFuelCalibration` (per-vehicle bias once enough measured L/100 values exist). Additive only — existing trips keep `estimatedFuelCost` and GPS traces. LPG uses this same liquid path (litres, L/100 km) with its own Settings liter price; it does not add a column.
- **V23:** optional `VehicleExpense.receiptFileName`. Additive only — existing expenses open with `nil` and keep amounts, dates, and installments. The JPEG lives in Application Support `ExpenseReceipts/` (`ExpenseReceiptStore`, long edge ≤ 1600 px). **Read Amount** runs Apple Vision on the device (`ReceiptAmountParser`); nothing fills the amount until the user confirms. Expense category stays the string `categoryRaw`. HGS, parking, and vehicle tax (MTV) are enum cases only — they do not bump the store, and rows are not rewritten on open. Legacy `tax` reads as MTV; stored `parking` stays parking. See [Vehicle Care](Vehicle-Care).
- **V24:** optional odometer anchor on `VehicleProfile` (`odometerAnchorKm`, `odometerAnchorAt`, `odometerTripMetersSinceAnchor`). Additive only — existing vehicles keep `currentOdometerKm`. The first launch copies that reading into the anchor and does not add older trips. Later trips add on top (`VehicleOdometerService`). See [Vehicle Care](Vehicle-Care).
- **V25:** optional `SavedPlace.createdAt`. Additive lightweight migration — existing places open with `nil` and keep every other field; nothing is deleted, renamed, or backfilled. New places get the current date. The live-map destination list sorts most-driven first, then newest added (places without a date sort after dated ones), then by name. See [Live Follow](Live-Follow).
- **V26:** optional `VehicleExpense.fuelVolume`, `VehicleExpense.isFullTank`, and `VehicleProfile.fuelTankCapacityLitres`. Additive lightweight migration — existing expenses and vehicles open with `nil`; nothing is renamed, backfilled, or reset. Full fills give measured intervals, the tank level, and range (`FillUpIntervalCalibrator`, `FuelTankLevelEstimator`). See [Fuel Estimation](Fuel-Estimation).

Apple Intelligence and the question intents add no schema. `MilehoundQueryEngine` (an actor) answers the Ask panel, Siri, and Shortcuts from the Stats loaders; store reads run in a `@ModelActor` worker. See [Apple Intelligence](Apple-Intelligence).

**User data is sacred.** Adding, removing, or renaming `@Model` properties requires a versioned migration. Resetting the store on a normal release is not acceptable; `resetStoreWithBackup()` is last-resort disaster recovery only (on-disk `Milehound.store.backup-*`). If the store cannot open, surface a clear error — do not silently replace the database with an empty store. There is no Settings restore UI.

See also `docs/PERFORMANCE.md` in the repo.

## Runtime bootstrap

`MilehoundApp` → `AppServices.modelContainer` → `AppRuntime`:

1. `bootstrapRecording` — recording service + ModelContext, launch reconcile
2. Full bootstrap — geocoding retry, cleanup, rollup/backfill, notifications (incl. vehicle-care reschedule), etc.

Core services:

- `LocationService` — CoreLocation
- `TripRecordingService` — session, pause/resume, point writes
- `PlannedRouteStore` — live-map destination and Apple Maps (`MKDirections`) driving route for the active recording; memory only, never written to SwiftData, cleared when the trip ends
- `GeocodingService` / `GeocodingRetryService` — offline-first reverse geocode
- `ExportService` — JSON, CSV, GPX, KML
- `VehiclePairingService` — Shortcuts / vehicle pairing
- `VehiclePhotoStore` — on-disk avatar thumbs; source chooser → ~70% gallery/camera overlay → framing
- `ExpenseReceiptStore` / `ReceiptAmountParser` — receipt JPEG on disk; on-device total line; confirm before the amount changes
- `TipJarStore` — StoreKit 2 consumable tips (`com.milehound.app.tip.small` / `.medium` / `.large`). A tip unlocks nothing and is not written to SwiftData. Apple handles the payment
- `TripMapSnapshotCache` — list, travel-mosaic, and share-card route thumbs; memory/disk keyed by trip **and** appearance (`{uuid}-light.jpg` / `{uuid}-dark.jpg`); MapKit `traitCollection` on miss only
- `SocialImageShare` — JPEG temp file + `UIActivityItemSource`. Instagram / Facebook omit caption; WhatsApp / Messages / Mail keep it. Recap story, badge gallery, and trip share all use this payload.
- `AppIconSync` — selected `shellPalette` → alternate Home Screen icon (coalesced `setAlternateIconName`); Sky keeps the primary Liquid Glass icon
- `DevLog` — on-device sanitized recording diagnostics (30-day / 2 MB cap). Settings → About → **Report a problem** mails or shares `milehound-debug.txt`. There is no Dev Log tab.
- `VehicleOdometerService` — typed odometer plus later trips; O(1) add/remove, full recompute only when the anchor changes or trips are merged
- `VehicleCareDueCalculator` / `VehicleCareSummaryStore` — due state (date and kilometres) + shared UI summary
- `VehicleCareNotificationScheduler` — local care reminders
- `VehicleScheduleCompletionService` — mark-done / rollover
- `TravelJournalTotals` / `TravelJournalSuggester` — journal membership totals and opt-in suggestions
- `TripCategorySuggester` — pending Personal/Business suggestion (not auto-applied)
- `PremiumDerivedMaintenance` / `FrequentRouteAggregateService` — habit-corridor tables on trip finalize/merge/delete
- `AchievementCatalog` / `AchievementEvaluator` — badge progress; live unlocks notify, historical replay does not
- `YearRecapSnapshotLoader` / `RecapNotificationScheduler` — year story snapshot + January recap push
- `MonthCostForecastLoader` — month-end poster (catalog fuel + installments + other expenses)
- `TripFuelCalibrationService` / `TripFuelDependencyService` — measured L/100 bias; soak chain when a trip’s time/vehicle changes
- `PremiumWidgetBridge` — reloads goal / last-trip / cost-forecast widget timelines (not on every GPS tick)
- `AppLockService` — Face ID lock
- `TripRollupService` / `TripDerivedBackfillService` — derived metrics

## UI layer

- **Views:** Trip list (care overdue banner; phone portrait uses a **Trips | Travels** segment; the wide book shows both libraries side by side — see [Device Support](Device-Support); route thumbnails follow Light/Dark **and** the selected palette), travel journal detail (multi-route map), trip detail (full-screen MapKit polyline + details card; toolbar expands the map in place; on a full-screen map — phone, upright Duo, narrow landscape phone — the card has two detents, rest at half the screen and full just under the navigation bar, picked by grabber drag, flick, or tap (`TripDetailPanelDetentLayout`); split, side-panel, and stacked layouts keep the map in its own pane; narrow landscape rests the card on the bottom edge; the wide book puts details leading and the map trailing; after a turn, fold, or unfold the route recenters in the visible map; summary metrics pack left-to-right in a 3-column grid — **travel time** next to duration, cruise, most-common / median speeds, stop time, **Avg fuel** and **Estimated** fuel both as currency · volume; **Avg fuel calculate** section with ? plus **Avg fuel estimate** preview for consumption/price; **share card** is a 9:16 JPEG (privacy-clipped map + the trip-detail 3-column glass metric tiles) in the current Light/Dark palette plus matching app mark; Instagram Stories fills edge-to-edge; **Add to travel**), active recording, **live follow map** (transparent cover; `LiveFollowMapKitView` completed-chunk history + growing tail; 60 fps display-link camera with speed-based eye distance; heading puck on overview; **Show entire route** fits the clear map above or beside the recording card; keep-awake; start/pause pins; planned route to a destination drawn see-through ahead of the car with distance · arrival chip — see [Live Follow](Live-Follow)), stats (Swift Charts + vehicle cost charts + daily cruise / most-common / stop / night driving / dual avg+estimated fuel; polarity-aware MoM, logged-expense card; 45/55 on the flat book — see [Stats](Stats)), Recap tab (`YearView`: year awards, badges, frequent-route map, month forecast, year recap story — see [Recap](Recap)), settings (Appearance System/Light/Dark + 20-color palette; smart-category toggle; **Play year recap**; **Play launch intro**; **Support the developer**; **Report a problem**; **Developed by Nurettin Baş**), notifications inbox (phone closes then navigates; the book previews in place — see [Notifications](Notifications)), Pairing (Shortcuts setup wizard), Vehicle care detail / editors (receipt photo + optional Read Amount)
- **ViewModels:** List paging, detail reveal, `StatsSnapshotLoader` / `StatsTrend` / `StatsYearAwardsLoader`, `VehicleCostSnapshotLoader`, `YearRecapSnapshotLoader`, `MonthCostForecastLoader`
- **L10n:** `Localizable.xcstrings` (TR + EN). Premium surfaces also ship Arabic, German, and Italian copy.

## Design system / Glass engine

One stored hue (`ShellPalette`, App Group `shellPalette`; default Sky) plus Light / Dark / System (`AppearanceMode`, default system). Text size (`appearance.textSize`, default standard) steps from the iPhone Dynamic Type size and does not force accessibility sizes down. Language (`app.languageCode`: `system`, `en`, or `tr`) switches the in-app bundle immediately and writes `AppleLanguages` only when the user picks English or Türkçe. None of these are SwiftData fields. Light is an **open frosted wash** of that family with white type (`GlassContrast` mid-family tint — not chrome plates). Dark is a deep shade of the same color. Reduce Transparency uses opaque mid-family fill.

`GlassEngineResolver` (`GlassEngine.swift`) chooses **solid** (Reduce Transparency / frozen map panels), **material** (dark, iOS 17/18, pinned overlays), or **native** (`glassEffect` behind content on iOS 26+ Light cards, Stats full/half cards, grouped list rows, and Badges gallery cells). Overlay collapse and Year recap Share/Close stay native `glassEffect` circles in **Dark** as well. Do not wrap a `List` in `GlassEffectContainer`. Camera, map overlays, share rasters, and the Recap expand plate stay pinned. That expand uses the Support the developer open and close (`RecapCardExpandPresenter` on the app root, not a `fullScreenCover`). Nested tiles are frost fills, not a second glass host. Keyboard accessory chips are frozen overlay chrome. Tokens: `GlassPalette.swift` / `GlassContrast.swift`. Root shell: `.onGlassShell()`. Home Screen icon: `AppIconSync`. Merge/delete confirm is `DeleteConfirmPresenter` on the root host (palette `tintColor`, not system blue). Custom buttons use `.glassPlainHit` so the chrome — not the glyph — is the control. The tab bar is the system iOS 26 `UITabBar` in Light and Dark, bottom and side (do not copy `UITabBarAppearance`). Unselected items stay the system ink. The selected tab uses that appearance’s palette tint. A cold launch plays `LaunchIntroSceneView` (about 1.7 s; tap to skip; skipped for VoiceOver, Shortcut, widget, and deep link). Confirmation toasts rise from the bottom as Liquid Glass cards.

Product flow: [Appearance](Appearance). Tokens: [Design system](https://github.com/nurettinbas/Milehound/blob/main/docs/DESIGN_SYSTEM.md). No schema change.

## Trip & Stats filters

- Trips and Stats keep **independent** filter state (not synced across tabs).
- Shared filter dimensions: date (Trips chips), period (Stats chips), category, vehicle, **favorite place**, and on Stats a **Travel** journal field. Stats uses titled one-line selection fields plus **Clear All** (not a dense picker grid).
- Favorite place matches a trip when `startPlaceName` **or** `endPlaceName` equals the selected `SavedPlace.name` (no place ID on `Trip`; no schema change).
- Stats: category / vehicle / place / journal scope trip summary **and** chart series; the monthly goal ring stays unfiltered. Recap year awards and year recap stay unfiltered (see [Recap](Recap)).
- Place, journal, or category chips **hide** expense MoM and vehicle $/km (expenses have no those dimensions). Vehicle filter still scopes recorded expenses. In-progress month comparison uses the same days last month (MTD), not the full prior month.
- Comparison does **not** add a third store scan on Stats open: MoM is a slice of the existing trip/cost snapshots. Recap loaders run when the Recap tab appears (rollups + expenses; derived caches **V21** / **V22**; store tip **V26**). Returning to the Trips tab does not refetch the library (`TripsTabAppear`).
- Stats **card chrome** (2-up + nested tiles, one native `glassCard` per List row) is documented on [Stats](Stats) — no schema change.
- Performance: place or journal filter on Stats forces the trip fetch path (rollups have no those dimensions); see [Performance notes](https://github.com/nurettinbas/Milehound/blob/main/docs/PERFORMANCE.md).

## Extensions and intents

- **App Intents:** Start / Pause / Resume / End trip. *Start trip* requires **Vehicle**. For Personal Automations, bind vehicle in a named Shortcut then **Run Shortcut** (automation UI often hides the picker).
- **Widget (Home / Lock):** recording state and controls (iOS 17+); extra families for **goal ring**, **last trip** (optional privacy-clipped thumb), and **monthly cost forecast**
- **Live Activity (iOS 18+):** Lock Screen + Dynamic Island; CarPlay Dashboard uses `activityFamily.small` with four equal columns (vehicle icon, duration, distance, speed). CarPlay is non-interactive (no pause/stop on the tile). The CarPlay family uses `activityBackgroundTint(nil)` so CarPlay can wrap the tile in the same Liquid Glass as Now Playing — do not paint an opaque plate. While CarPlay Phone UI owns the dashboard, snapshot pushes are skipped so dismissing a call does not stack ghost labels. Declared via `supplementalActivityFamilies([.small])` in `MilehoundWidget`.
- **Deep link / App Group:** widget or shortcut request → app foreground → recording; `milehound://stats/goal` opens Statistics; `milehound://stats/forecast|recap|routes|achievements` open [Recap](Recap)
- **Care notification tap:** opens Pairing → that vehicle’s care screen
- **Trip notification tap:** opens that trip on the Trips tab. A missing trip stays in the inbox with a not-found line. See [Notifications](Notifications)
- **Badge / recap notification tap:** opens Recap gallery or last year’s recap story

Product decision for auto start/stop: not in-app Bluetooth audio-route; **Shortcuts Personal Automations**. Wizard: [Shortcuts](Shortcuts).

## Test layout

| Target | Contents |
|--------|----------|
| `MilehoundTests` | Recording, pairing, data/migration, ViewModels, export, utilities (incl. live follow), VehicleCare |
| `MilehoundUITests` | UI smoke |
| `scripts/run_tests.sh` | Single entry for local + CI |

When changing SwiftData, update migration tests; do not rely only on empty in-memory containers.

## Intentional limits

- iPhone, iPhone Duo, wide landscape iPhone, and iPad landscape are real layouts — see [Device Support](Device-Support). Narrow Split View and iPad portrait stay the phone layout
- No macOS / visionOS / tvOS
- No analytics / tracking / third-party SDKs. Receipt text recognition is Apple Vision on device. Tips are Apple In-App Purchase
- No public Dev Log tab — support uses Settings → **Report a problem** only
- Optional tips do not unlock features and are not stored in the app
