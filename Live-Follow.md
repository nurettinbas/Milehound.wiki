# Live follow map

Optional full-screen MapKit view while a trip is recording. Open it from the **map control on the Trips recording card**.

No schema change — presentation, camera math, and session-local pins only. Existing trip data is untouched (manual pauses ≥5s may append a `TripStop` for trip-detail consistency).

## Product flow

1. Tap the map button on the active recording card.
2. A transparent `fullScreenCover` presents (system slide disabled).
3. Map fades in while the road **vehicle mark** flies into the follow **nav puck** (curved side-sweep). If that handoff never settles, a short failsafe still reveals the map and unlocks follow.
4. On the map: Maps-style heading follow with the **vehicle mark locked to screen center** while following, a **single traveled path** in the selected Appearance hue that fills in behind you **smoothly** (same thickness in 2D and 3D — not glued on in 1 Hz chunks), **start / pause / stop pins**, **3D / 2D** toggle. The camera **pulls back as speed rises** so a motorway sweep stays readable. Panning while recording unlocks the camera so you can look back at the start; the trail and puck keep advancing with GPS. **Show entire route** pulls the camera back just enough to fit the traveled path into the clear map — above the recording card on a phone, beside it on a landscape cover and the open Duo — north-up, on a short smooth zoom, then leaves the camera free. The vehicle photo and heading chevron still face the direction of travel. The fit runs once per tap from the card frame already stored off the SwiftUI graph; it does not enter the display-link camera. Recenter keeps its existing linear flight. Recenter re-locks follow (screen-up puck) without clearing the trail. Pause / resume / stop stay on the HUD. **Pause** is opaque orange; **Stop** and close stay solid red. While **paused**, the map cannot pan/zoom and 2D/3D / overview tools are locked so the vehicle stays put — Resume, Stop, and close still work.
5. While the cover is open the **screen stays awake** (idle timer disabled); closing the map restores auto-lock.
6. Close (**X**) reverses the hero flight back to the list-card vehicle while the map and chrome fade out.
7. **Stop** from the map skips the reverse morph and plays end credits on the list.

While the cover is open, the card’s road animation stays paused (`TrailhoundDisplayLinkTicker`, not `TimelineView`). **Reduce Motion** opens and closes instantly settled (no hero flight / no pose interpolation).

Heading only advances when GPS course is trustworthy and speed is high enough (~5 km/h); otherwise the last good heading is held so the map does not spin at a light. Between GPS fixes the camera **integrates speed × dt** at 60 fps (implied speed and path bearing when Core Location omits them, as Simulator often does). The published center aims at where the car should be *now* (last fix advanced by speed × age), so the traveled path stays **behind** the puck instead of drawing out ahead and hitching once a second. A spent coast never rewinds.

## Presentation (implementation)

| Piece | Role |
|-------|------|
| `LiveFollowMapView` | Cover UI, open/close choreography, HUD, idle lock, display-link loop (does **not** subscribe to breadcrumbs) |
| `LiveFollowMapKitView` | `MKMapView` host: follow camera, chunked completed-history polylines, growing tail + vehicle tip, pins, heading puck |
| `LiveFollowSession` | Reference-type session so 60 fps pose writes stay off the SwiftUI graph; weak `recordingService` is the route source |
| `LiveFollowCamera` | Target (GPS) + published pose: velocity integration, live GPS target, speed-based eye distance, 3D/2D |
| `DisplayLinkClock` | `CADisplayLink` → `dt` from `targetTimestamp` (presentation time, not callback jitter) |
| `ScreenIdleLock` | Ref-counted `isIdleTimerDisabled` while the cover is visible |
| `LiveFollowMapPin` / `LiveFollowGrowingRoute` | Pins + history/tip/overview geometry (display-only) |
| `LiveFollowPresentation` | Source/dest rects, hero flight Bezier, HUD morph, puck rotation vs map heading |
| `RecordingCardAnchor` | Card + vehicle mark global frames from `ActiveTripView` |
| `TrailhoundMotion.liveFollowReveal` | Shared ease-in-out (~1.05s) for map/hero/chrome |
| `AppSettings.liveFollowMap3DEnabled` | Persisted 3D/2D preference (defaults on) |

Open sequence (high level):

1. Bootstrap follow pose **before** Map mounts so MapKit does not fly world → local.
2. Fade map opacity + chrome + vehicle→puck hero together.
3. Crossfade handoff: hide hero, show map puck annotation.
4. Display-link ticks advance the interpolated vehicle (puck + growing tail) immediately; after `openSettled`, they also write `map.camera` while following (no SwiftUI `withAnimation` on camera). The coordinator pulls route geometry from the session on those ticks — a GPS breadcrumb must not rebuild the SwiftUI body.

Close stops the display link, releases the idle lock, then reverses the hero.

The traveled path is MapKit vector polylines (`.aboveRoads`) — **not** a custom `MKOverlayRenderer` (those rasterise flat, then fatten under 3D pitch):

- **History** — gap-split GPS pieces, cut into fixed-size `MKPolyline` chunks. Only *completed* chunks are overlays; they are added once and never touched. Per-second work stays bounded no matter how long the drive is.
- **Tail / tip** — the uncommitted remainder of the growing run plus a chord to the puck, one `MKPolyline`, swapped at most 10 Hz (time *and* distance gates). A new breadcrumb therefore never `removeOverlay`/`addOverlay`s history next to the puck (that 1 Hz swap is what read as a stuttering, chunky trail). While paused the recorded tail stays; only the live vehicle chord is dropped. The vehicle chord is dropped if it would be longer than 120 m, or if it points **against** the direction of travel (that would draw as colored road *ahead* of the vehicle).

One solid stroke in the selected palette hue (no white casing). History chunks and the growing tail share only their boundary vertex, so a second parallel line cannot appear. Real GPS gaps stay split (no bird-flight chord). Stored trip points are never rewritten. After the user pans, follow camera stops but the overlays and puck annotation keep updating.

While following, puck artwork stays screen-up (the camera already faces travel). After pan / **Show entire route**, the photo + chevron rotate around the **photo-circle centre** so the sharp tip still faces travel on a north-up (or user-rotated) map. Recenter returns the identity rotation as the camera re-locks.

Start-flag images are drawn in UIKit (`RouteMapPinImage` fallback), not SwiftUI `ImageRenderer`, so the pin is never a blank bitmap when MapKit configures the annotation before a SwiftUI environment exists. The start coordinate is latched from the first breadcrumb (GPS fallback if the map opens first).

## Pins

| Pin | When |
|-----|------|
| Start (green flag) | Latched first breadcrumb (GPS fallback if the map opens first) |
| Pause (orange) | Each user pause; stays after resume |
| Trip stop (orange) | Automatic dwell stops + user pauses ≥5s persisted as `TripStop` |

## Tests

Unit (in `TrailhoundTests`):

- `LiveFollowCameraTests` — interpolator, coast across a 1 Hz gap, no along-track rewind, live GPS target, speed-based `followDistance`, pause freeze, camera-on-vehicle, 3D/2D lerp, Reduce Motion snap, pose ticks while not following, empty `routeVersion` until a recording service is bound
- `LiveFollowPresentationTests` — HUD/hero rects, circle-on-coordinate puck, heading rotation on north-up overview, Reduce Motion start, close morph
- `LiveFollowMapViewTests` — breadcrumb segment assembly
- `LiveFollowMapPinTests` — start once, pause accumulate, resume keeps pins, latched start coordinate, history pieces, two-point tip (nil across gaps / >120 m / backward chord), growing `tailSegment` (extends to the vehicle; keeps recorded points when the chord is refused), overview rect covers start + puck
- `ScreenIdleLockTests` — retain/release refcount
- `AppSettingsLiveFollowMapTests` — 3D preference default + persist

Device checks live in `DeviceTestChecklist` and [TestFlight checklist](https://github.com/nurettinbas/Trailhound/blob/main/docs/TESTFLIGHT_RELEASE.md) (smooth follow of camera + vehicle + palette-colored path with no 1 Hz stall, camera pull-back, trail behind the puck, show entire route with heading chevron, pause locks pan/zoom, keep-awake, start/pause pins).

## Related repo docs

- [Performance notes](https://github.com/nurettinbas/Trailhound/blob/main/docs/PERFORMANCE.md) — display-link, session-owned route (no SwiftUI breadcrumb rebuild), completed-chunk history + growing tail, live GPS target, speed-based camera
- [TestFlight checklist](https://github.com/nurettinbas/Trailhound/blob/main/docs/TESTFLIGHT_RELEASE.md) — device checks for follow feel

## See also

- [Appearance](Appearance) — path and puck follow the selected hue
- [Architecture](Architecture) — UI layer overview
- [Home](Home)
