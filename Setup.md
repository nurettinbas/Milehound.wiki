# Setup

How to run Trailhound for local development.

## Requirements

| | |
|---|---|
| **Xcode** | 15.0+ (iOS 17 SDK); CI uses **Xcode 26.5** on `macos-26` |
| **Swift** | 5.0 (strict concurrency) |
| **iOS deployment target** | 17.0 |
| **Dependencies** | None (Apple frameworks only) |
| **Bundle IDs** | `com.trailhound.app` · widget: `com.trailhound.app.widget` |
| **App Group** | `group.com.trailhound.app` |

**iOS 17 is required** — SwiftData, App Intents, and modern WidgetKit need this version. **Live Activity / CarPlay dashboard tile** needs **iOS 18** (`activityFamily.small` four-column layout).

## Open the project

```bash
git clone https://github.com/nurettinbas/Trailhound.git
cd Trailhound
open Trailhound.xcodeproj
```

1. Select an **iPhone** simulator or device
2. Update **Signing & Capabilities** with your Team
3. Ensure App Group `group.com.trailhound.app` is enabled for the app and widget targets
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

CI runs the same script on every push and pull request to `main` via `.github/workflows/ios-tests.yml`.

## Siri Shortcuts and auto-recording

1. In Trailhound open **Pairing** → follow **Auto-start with Shortcuts**  
   or add Trailhound actions in the **Shortcuts** app: *Start trip*, *Pause trip*, *Resume trip*, *End trip*
2. For hands-free start/stop, create Personal Automations (Bluetooth / CarPlay / Wi‑Fi connect & disconnect)
3. On each **Start trip** action, optionally set **Vehicle** so one trigger (e.g. CarPlay) can assign your car and another (e.g. Bluetooth) your bike. Leave empty to use the default / last-selected vehicle.

**Siri (EN):** “Start trip in Trailhound”  
**Siri (TR):** “Trailhound yolculuğu başlat / duraklat / sürdür / bitir”

> In-app Bluetooth audio-route auto-start was removed. Auto-record now relies on Shortcuts Personal Automations.

## Permissions

| Permission | Used for |
|------------|----------|
| Location (Always / When In Use) | Route and background recording |
| Notifications | Trip started/ended alerts; vehicle care due reminders |
| Face ID (optional) | App lock |
| Shortcuts (system) | Auto-start/stop |

## Next steps

- Architecture: [Architecture](Architecture)
- Live follow map: [Live Follow](Live-Follow)
- Vehicle care: [Vehicle Care](Vehicle-Care)
- Contributing: [Contributing](Contributing)
- Release checklist: [TestFlight](https://github.com/nurettinbas/Trailhound/blob/main/docs/TESTFLIGHT_RELEASE.md)
