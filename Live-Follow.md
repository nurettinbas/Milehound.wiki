# Live follow map

Optional full-screen MapKit view while a trip is recording. Open it from the **map control on the Trips recording card**.

No schema change — presentation, camera math, and session-local pins only. Existing trip data is untouched (manual pauses ≥5s may append a `TripStop` for trip-detail consistency).

## Product flow

1. Tap the map button on the active recording card.
2. A transparent `fullScreenCover` presents (system slide disabled).
3. Map fades in while the road **vehicle mark** flies into the follow **nav puck** (curved side-sweep). If that handoff never settles, a short failsafe still reveals the map and unlocks follow.
4. On the map: Maps-style heading follow with the **vehicle mark locked to screen center** while following, a **single blue traveled path** that fills in behind you, **start / pause / stop pins**, **3D / 2D** toggle. Panning (including while paused) unlocks the camera so you can look back at the start; the trail and puck keep advancing with GPS. **Show entire route** fits start + traveled path + puck, north-up 2D, then leaves the camera free. Recenter re-locks follow without clearing the trail. Pause / resume / stop stay on the HUD.
5. While the cover is open the **screen stays awake** (idle timer disabled); closing the map restores auto-lock.
6. Close (**X**) reverses the hero flight back to the list-card vehicle while the map and chrome fade out.
7. **Stop** from the map skips the reverse morph and plays end credits on the list.

While the cover is open, the card’s road `TimelineView` stays paused. **Reduce Motion** opens and closes instantly settled (no hero flight / no pose interpolation).

Heading only advances when GPS course is trustworthy and speed is high enough (~5 km/h); otherwise the last good heading is held so the map does not spin at a light. Between GPS fixes the camera **integrates speed × dt** at 60 fps (implied speed and path bearing when Core Location omits them, as Simulator often does). A stale sample behind the puck never rewinds — same continuous follow feel as Apple Maps.

## Presentation (implementation)

| Piece | Role |
|-------|------|
| `LiveFollowMapView` | Cover UI, open/close choreography, HUD, idle lock, display-link loop |
| `LiveFollowMapKitView` | `MKMapView` host: follow camera, in-place history overlay, two-point tip, pins, puck annotation |
| `LiveFollowSession` | Reference-type session so 60 fps pose writes stay off the SwiftUI graph |
| `LiveFollowCamera` | Target (GPS) + published pose: dead-reckon, time-constant heading, camera on the vehicle (screen-center puck), 3D/2D |
| `DisplayLinkClock` | `CADisplayLink` → `dt` for the interpolator |
| `ScreenIdleLock` | Ref-counted `isIdleTimerDisabled` while the cover is visible |
| `LiveFollowMapPin` / `LiveFollowGrowingRoute` | Pins + history/tip/overview geometry (display-only) |
| `LiveFollowPresentation` | Source/dest rects, hero flight Bezier, HUD morph math |
| `RecordingCardAnchor` | Card + vehicle mark global frames from `ActiveTripView` |
| `TrailhoundMotion.liveFollowReveal` | Shared ease-in-out (~1.05s) for map/hero/chrome |
| `AppSettings.liveFollowMap3DEnabled` | Persisted 3D/2D preference (defaults on) |

Open sequence (high level):

1. Bootstrap follow pose **before** Map mounts so MapKit does not fly world → local.
2. Fade map opacity + chrome + vehicle→puck hero together.
3. Crossfade handoff: hide hero, show map puck annotation.
4. Display-link ticks advance the interpolated vehicle (puck + two-point tip) immediately; after `openSettled`, they also write `map.camera` while following (no SwiftUI `withAnimation` on camera).

Close stops the display link, releases the idle lock, then reverses the hero.

The traveled path is two non-overlapping layers (`.aboveRoads`):

- **History** — one overlay added once with **fixed** `.world` bounds. Vertices mutate in place; MapKit only invalidates a small dirty rect. No 1 Hz add/remove (that hitch is what made follow look choppy).
- **Tip** — a two-point overlay from the last breadcrumb to the puck, also world-bounded, dirty-rect invalidated. Cleared while paused, and refused if the chord would be longer than 120 m (GPS gap / dead-reckon runaway).

One solid blue stroke (no white casing). History and tip never share interior vertices, so a second parallel line cannot appear. Real GPS gaps stay split (no bird-flight chord). Stored trip points are never rewritten. After the user pans, follow camera stops but the overlays and puck annotation keep updating.

## Pins

| Pin | When |
|-----|------|
| Start (green flag) | First live breadcrumb point |
| Pause (orange) | Each user pause; stays after resume |
| Trip stop (orange) | Automatic dwell stops + user pauses ≥5s persisted as `TripStop` |

## Tests

Unit (in `TrailhoundTests`):

- `LiveFollowCameraTests` — interpolator, dead-reckon cap, no along-track rewind, pause freeze, camera-on-vehicle, 3D/2D lerp, Reduce Motion snap, pose ticks while not following
- `LiveFollowPresentationTests` — HUD/hero rects, screen-center puck, Reduce Motion start, close morph
- `LiveFollowMapViewTests` — breadcrumb segment assembly
- `LiveFollowMapPinTests` — start once, pause accumulate, resume keeps pins, history pieces, in-place overlay world bounds, two-point tip (nil across gaps / >120 m), overview rect covers start + puck
- `ScreenIdleLockTests` — retain/release refcount
- `AppSettingsLiveFollowMapTests` — 3D preference default + persist

Device checks live in `DeviceTestChecklist` and [TestFlight checklist](https://github.com/nurettinbas/Trailhound/blob/main/docs/TESTFLIGHT_RELEASE.md) (smooth follow, show entire route, pan while paused, keep-awake, start/pause pins).

## Related repo docs

- [Performance notes](https://github.com/nurettinbas/Trailhound/blob/main/docs/PERFORMANCE.md) — display-link + MKMapView camera path
- [TestFlight checklist](https://github.com/nurettinbas/Trailhound/blob/main/docs/TESTFLIGHT_RELEASE.md) — device checks for follow feel

## See also

- [Architecture](Architecture) — UI layer overview
- [Home](Home)
