# Setup

How to run Milehound for local development.

## Requirements

| | |
|---|---|
| **Xcode** | 15.0+ (iOS 17 SDK); CI uses **Xcode 26.5** on `macos-26` |
| **Swift** | 5.0 (strict concurrency) |
| **iOS deployment target** | 17.0 |
| **Dependencies** | None (Apple frameworks only) |
| **Bundle IDs** | `com.milehound.app` · widget: `com.milehound.app.widget` |
| **App Group** | `group.com.milehound.app` |

**iOS 17 is required** — SwiftData, App Intents, and modern WidgetKit need this version. **Live Activity / CarPlay dashboard tile** needs **iOS 18** (`activityFamily.small` four-column layout).

## Open the project

```bash
git clone https://github.com/nurettinbas/Milehound.git
cd Milehound
open Milehound.xcodeproj
```

1. Select an **iPhone** simulator or device
2. Update **Signing & Capabilities** with your Team
3. Ensure App Group `group.com.milehound.app` is enabled for the app and widget targets
4. Press **⌘R** to run

### Bundle / capabilities

- App Groups
- Background Modes (location)
- Widget extension shares the same App Group

## Simulator quick test

1. Tap **Start** in the app
2. Simulator: **Features → Location → Freeway Drive**
3. Stop after 1–2 minutes

For real GPS, background recording, and Shortcuts automations, a **physical iPhone** is recommended.

## Tests

Full suite (unit + UI smoke):

```bash
chmod +x scripts/run_tests.sh scripts/ci_pick_simulator.sh
DESTINATION="$(./scripts/ci_pick_simulator.sh)" ./scripts/run_tests.sh
```

Unit tests only (faster):

```bash
INCLUDE_UI_TESTS=0 ./scripts/run_tests.sh
```

UI tests only:

```bash
ONLY_UI_TESTS=1 ./scripts/run_tests.sh
```

Override simulator destination:

```bash
DESTINATION='platform=iOS Simulator,name=iPhone 17,OS=26.5' ./scripts/run_tests.sh
```

Focused runs with live progress, hang detection, and resume (`scripts/test_focus.py`, Python 3, no packages):

```bash
python3 scripts/test_focus.py                               # turn-guidance suite
python3 scripts/test_focus.py --only RouteMatcherTests      # one class (repeatable; Class/testName for one test)
python3 scripts/test_focus.py --suite all                   # every unit test class
python3 scripts/test_focus.py --resume                      # unfinished + failed tests of the last run
python3 scripts/test_focus.py --no-build --failed           # rerun last failures without building
```

Each test gets 60 s (at most 180 s). A test that stops moving for 90 s has its stack sampled to `build/test-focus/hang-*.txt`. Results land in `build/test-focus/last-run.json` as they finish, so an interrupted run resumes where it stopped.

### Replaying a confusing drive

DEBUG builds record every drive with a destination to `Documents/route-traces/*.jsonl` in the app container (never the support log, never in Release). Turn one into a regression test:

```bash
python3 scripts/trace_to_fixture.py trace.jsonl --print-timeline
python3 scripts/trace_to_fixture.py trace.jsonl --name kadikoy-fork \
    --from 120 --to 300 --expect 210-236:right --shift 0.0123,-0.0456
python3 scripts/test_focus.py --only TurnScenarioReplayTests
```

`--shift` moves every coordinate by a fixed offset so a committed fixture does not reveal where you drove. See [Live Follow](Live-Follow#turn-approach).

CI runs the same script on every push and pull request to `main` via `.github/workflows/ios-tests.yml`.

## Siri Shortcuts and auto-recording

1. In Milehound open **Pairing** → follow **Auto-start with Shortcuts**  
   or add Milehound actions in the **Shortcuts** app: *Start trip*, *Pause trip*, *Resume trip*, *End trip*
2. **Vehicle for automations:** create a *named Shortcut* with *Start trip* and pick **Vehicle** there (e.g. “Start Vespa”). Personal Automations often hide the Vehicle picker if you add Start trip directly.
3. Create a Personal Automation (Bluetooth / CarPlay / Wi‑Fi connect) whose action is **Run Shortcut** → that named Shortcut. Use *End trip* on disconnect.
4. Repeat with a second named Shortcut + automation for another vehicle/trigger.

**Siri (EN):** “Start Vespa trip in Milehound” (vehicle is part of the phrase)  
**Siri (TR):** vehicle-aware start phrases; pause / resume / end as before

> In-app Bluetooth audio-route auto-start was removed. Auto-record relies on Shortcuts (named Shortcut + Run Shortcut automation).


## Permissions

| Permission | Used for |
|------------|----------|
| Location (Always / When In Use) | Route and background recording |
| Notifications | Trip started/ended alerts; vehicle care due reminders (date and kilometres; kilometres never while recording); badge unlocks; January year recap |
| Face ID (optional) | App lock |
| Shortcuts (system) | Auto-start/stop |

## Next steps

- Architecture: [Architecture](Architecture)
- Appearance: [Appearance](Appearance)
- Recap (year awards / recap / badges / routes / forecast): [Recap](Recap)
- Stats (filters / comparison): [Stats](Stats)
- Live follow map: [Live Follow](Live-Follow)
- Fuel estimation: [Fuel Estimation](Fuel-Estimation)
- Shortcuts wizard: [Shortcuts](Shortcuts)
- Travel journal: [Travel Journal](Travel-Journal)
- Vehicle care: [Vehicle Care](Vehicle-Care)
- Contributing: [Contributing](Contributing)
- Fuel engine (repo): [docs/FUEL_ESTIMATION.md](https://github.com/nurettinbas/Milehound/blob/main/docs/FUEL_ESTIMATION.md)
- Shortcuts wizard (repo): [docs/SHORTCUTS_AUTORECORD.md](https://github.com/nurettinbas/Milehound/blob/main/docs/SHORTCUTS_AUTORECORD.md)
- Release checklist: [TestFlight](https://github.com/nurettinbas/Milehound/blob/main/docs/TESTFLIGHT_RELEASE.md)
