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
└── Utilities/        # L10n, migration, ModelContainer, PDF, …

TrailhoundShared/     # App Group bridge
TrailhoundWidget/     # Widget + Live Activity
TrailhoundTests/      # Unit / integration (incl. VehicleCare/)
TrailhoundUITests/    # UI smoke (XCUITest)
scripts/              # CI simulator + xcodebuild
docs/                 # Battery, performance, TestFlight, vehicle care
```

## Data layer (SwiftData)

Persistent models (`Trailhound/Models/`):

| Model | Role |
|-------|------|
| `Trip` | Trip (distance, duration, cost, derived fields) |
| `TripPoint` | GPS points |
| `TripStop` | Dwell / stop |
| `VehicleProfile` | Vehicle (petrol, diesel, hybrid, EV; optional `photoFileName` avatar) |
| `VehicleSchedule` | Care due dates / reminders (inspection, insurance, service, …) |
| `VehicleExpense` | Paid vehicle costs (separate from schedules) |
| `SavedPlace` | Home/work etc. + privacy radius |
| `UserCategory` | Personal / business / custom categories |
| `MatchedRoutePoint` | Frequent-route matching |
| `TripDailyRollup` | Daily aggregate (derived) |

Supporting enums: `VehicleCareEnums` (`VehicleScheduleKind`, `VehicleExpenseCategory`, due state helpers).

Product rules for schedules vs expenses: [Vehicle Care](Vehicle-Care).

### Schema and migration

- Version: `ModelContainerFactory.currentSchemaVersion` (currently **13**)
- Schemas: `TrailhoundSchemaMigration.swift` (`TrailhoundSchemaV5` … `V13`)
- Production container: `ModelContainerFactory.makeSafe()` — on-disk store `Trailhound.store`
- Tests: `makeInMemory()` and migration-plan tests (incl. vehicle-care migration coverage)

**User data is sacred.** Adding, removing, or renaming `@Model` properties requires a versioned migration. Resetting the store on a normal release is not acceptable; `resetStoreWithBackup()` is last-resort disaster recovery only. If the store cannot open, prefer a clear error and Settings backup restore over a silent empty database.

See also `.cursor/rules/user-data-persistence.mdc` and `docs/PERFORMANCE.md` in the repo.

## Runtime bootstrap

`TrailhoundApp` → `AppServices.modelContainer` → `AppRuntime`:

1. `bootstrapRecording` — recording service + ModelContext, launch reconcile
2. Full bootstrap — geocoding retry, cleanup, rollup/backfill, notifications (incl. vehicle-care reschedule), etc.

Core services:

- `LocationService` — CoreLocation
- `TripRecordingService` — session, pause/resume, point writes
- `GeocodingService` / `GeocodingRetryService` — offline-first reverse geocode
- `ExportService` — JSON, CSV, GPX, KML, PDF
- `VehiclePairingService` — Shortcuts / vehicle pairing
- `VehiclePhotoStore` — on-disk avatar thumbs; source chooser → ~70% gallery/camera overlay → framing
- `VehicleCareDueCalculator` / `VehicleCareSummaryStore` — due state + shared UI summary
- `VehicleCareNotificationScheduler` — local care reminders
- `VehicleScheduleCompletionService` — mark-done / rollover
- `AppLockService` — Face ID lock
- `TripRollupService` / `TripDerivedBackfillService` — derived metrics

## UI layer

- **Views:** Trip list (care overdue banner), detail (MapKit polyline), active recording, stats (Swift Charts + vehicle cost charts), settings, Pairing, Vehicle care detail / editors
- **ViewModels:** List paging, detail reveal, stats snapshot, `VehicleCostSnapshotLoader`
- **L10n:** `Localizable.xcstrings` (TR + EN)

## Extensions and intents

- **App Intents:** Start / Pause / Resume / End trip
- **Widget + Live Activity:** recording state and controls
- **Deep link / App Group:** widget or shortcut request → app foreground → recording
- **Care notification tap:** opens Vehicles → that vehicle’s care screen

Product decision for auto start/stop: not in-app Bluetooth audio-route; **Shortcuts Personal Automations**.

## Test layout

| Target | Contents |
|--------|----------|
| `TrailhoundTests` | Recording, pairing, data/migration, ViewModels, export, utilities, VehicleCare |
| `TrailhoundUITests` | UI smoke |
| `scripts/run_tests.sh` | Single entry for local + CI |

When changing SwiftData, update migration tests; do not rely only on empty in-memory containers.

## Intentional limits

- iPhone-first (iPad runs as iPhone app)
- No macOS / visionOS / tvOS
- No analytics / tracking / third-party SDKs
