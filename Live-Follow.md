# Live follow map

Optional full-screen MapKit view while a trip is recording. Open it from the **map control on the Trips recording card**.

No live-map schema change — presentation, camera math, session-local pins, and an in-memory planned route only (the saved-place list order reads `SavedPlace.createdAt`, added in V25; see [Architecture](Architecture)). Existing trip data is untouched (manual pauses ≥5s may append a `TripStop` for trip-detail consistency).

## Product flow

1. Tap the map button on the active recording card.
2. A transparent `fullScreenCover` presents (system slide disabled).
3. Map fades in while the road **vehicle mark** flies into the follow **nav puck** (curved side-sweep). If that handoff never settles, a short failsafe still reveals the map and unlocks follow.
4. On the map: Maps-style heading follow with the **vehicle mark locked to screen center** while following, a **single traveled path** in the selected Appearance hue that fills in behind you **smoothly** (same thickness in 2D and 3D — not glued on in 1 Hz chunks), **start / pause / stop pins**, **3D / 2D** toggle. The camera **pulls back as speed rises** so a motorway sweep stays readable. Panning while recording unlocks the camera so you can look back at the start; the trail and puck keep advancing with GPS. **Show entire route** pulls the camera back just enough to fit the traveled path into the clear map — above the recording card on a phone, beside it on a landscape cover and the open Duo — north-up, on a short smooth zoom, then leaves the camera free. The vehicle photo and heading chevron still face the direction of travel. The fit runs once per tap from the card frame already stored off the SwiftUI graph; it does not enter the display-link camera. Recenter keeps its existing linear flight. Recenter re-locks follow (screen-up puck) without clearing the trail. Pause / resume / stop stay on the HUD. **Pause** is opaque orange; **Stop** and close stay solid red. While **paused**, the map cannot pan/zoom and 2D/3D / overview tools are locked so the vehicle stays put — Resume, Stop, and close still work.
5. While the cover is open the **screen stays awake** (idle timer disabled); closing the map restores auto-lock.
6. Close (**X**) reverses the hero flight back to the list-card vehicle while the map and chrome fade out.
7. **Stop** from the map skips the reverse morph and plays end credits on the list.
8. On the open book (landscape), the wide landscape iPhone, and iPad, the map shares the window with the trip list. Tapping a trip keeps the map open in its pane; the trip opens in the list's pane with its route map on top and the details below. A glass back circle sits on that route map, because the navigation bar is hidden over the live map. Back returns to the list, and the live map never closes. Without the live map, the trip opens the same way beside the recording card. On the upright open Duo, where the card sits on the fold and there is no trip pane, the trip opens as a full page.

While the cover is open, the card’s road animation stays paused (`MilehoundDisplayLinkTicker`, not `TimelineView`). **Reduce Motion** opens and closes instantly settled (no hero flight / no pose interpolation).

## Planned route

1. Tap **Destination** on the live map.
2. Pick a saved place — one tap at any speed — one of up to four **nearby places** listed under the empty search field, or search for a place, including while the trip is moving. Saved places are listed most-driven first (counted from the frequent-route corridors), then newest added, then by name. A long list scrolls inside a fixed-height glass box (`.glassScrollableListCard`) so the search field stays on screen; the box shows about 4.5 rows on a phone, 2.5 on a landscape phone, and 6.5 on the open Duo and iPad, and a short list keeps its own height.
3. Apple Maps driving directions (`MKDirections`) draw ahead of the car as **one solid line in a lighter shade of the theme colour**, the same width as the driven trail. The driven part stays the solid trail; the plan is never drawn beside it. A red finish pin marks the destination, and **Show entire route** includes it.
4. The next turn from that same Apple reply shares one card with the destination under the back button. The card shows remaining distance, a red countdown of the remaining minutes, and the estimated arrival time. A longer estimate says the route is being calculated, then shows the new minutes and clock. The card's collapse control folds it into a small glass chip with the next-turn icon, the minutes left, and the distance; tapping the chip widens it back into the card.
5. Missing a turn does not drag the line back to that turn: two short notes say the turn was missed and a new route is being calculated. The first miss recalculates immediately; a further miss waits 8 s. Within 50 m of the destination the route clears. Offline and “no route found” show a clear note.

The destination survives closing and reopening the map, is cleared when the trip ends, and is **never saved** — memory only. Directions and searches go straight from the iPhone to Apple; Milehound has no server (see the [privacy policy](https://github.com/nurettinbas/Milehound/blob/main/docs/PRIVACY.md)).

Layouts: phone and landscape phone get a bottom sheet; the open Duo and iPad get a centered form. The top row keeps status and GPS only — GPS on the leading edge, except on the open Duo and the closed landscape cover where it stays trailing, clear of the corner camera.

Drawing: one planned overlay per route (new route or reroute only), inserted under the trail. Progress moves the renderer’s `strokeStart` on the tip’s 10 Hz gate rather than swapping the overlay, so the line shrinks smoothly under the puck with no hitch. The cut only moves forward and searches at most 400 m ahead, so a U-turn or the other carriageway close by cannot make it jump.

## Turn approach

The route card under the back button walks through each junction in five phases (`TurnApproach`):

| Phase | When | Card |
|-------|------|------|
| Cruise | Far from the next junction | Thin banner: next-turn icon and instruction, ETA row |
| Prepare | 500 m before (leaves at 540 m) | Banner focuses on the coming turn |
| Expanded | 100 m before in town; at speed 8 s ahead, up to 400 m (about 270 m at 120 km/h) | Large plate in a deepened theme colour (white text at 4.5:1 or better) that fills in ten slices as the junction nears. One haptic and one VoiceOver line per junction. A turn that follows closely shows as **Then** |
| Turn moment | About 10 m or 1.5 s before the junction, for 1.2 s | The turn icon rises into the largest clear square of the map, traces the arm to take once, and sinks back into the card |
| Settling | 0.5 s after the moment | Back to cruise for the next junction |

- The turn moment never covers the car's puck, the card, the HUD and side controls, the Duo hinge, or the camera housing (`TurnMomentLayout`). With no clear square the card flashes instead. Reduce Motion and pause skip it.
- Straight-ahead and arrival steps have no moment. A missed turn or reroute empties the card and never fires the moment. A junction first met already at its moment (a fresh route or reroute) never says "now". If GPS lag carries the car past before the moment fires, the card only settles.
- The countdown between fixes moves on by speed, never more than 1.5 s ahead of the last fix.
- Icons (`ManeuverKind` + `ManeuverGlyph`) draw the real junction: straight, a turn at its real sharpness with only the road ahead beside it, keep / fork as a Y with the other arm dimmed, exit, merge, U-turn, a roundabout ring with the exit number (clockwise in left-hand traffic), and arrival. Apple Maps does not say whether a junction is a T or a crossroads, so no side road is invented.
- A U-turn through a median gap, which Apple Maps sends as a left and another left a few metres apart, shows as one **U-turn** on every card, chip, and map marker. `ManeuverMerge` folds that same-side pair when the road between them is under 45 m and the two bends add up to 150° or more. Any bend of 150° or more that is not called sharp is also a U-turn. VoiceOver reads the merged sentence.
- `RouteCardMetrics` sizes the card from the width it actually got: narrow (under 230 pt: closed Duo upright, Slide Over), regular (every upright iPhone, open Duo upright), wide (landscape phones, the closed cover sideways, iPad, book panes). Short landscape screens lay the expanded card out in one row; accessibility text sizes always stack. The same U-turn card is used on the closed and open Duo.

### Route matching

`RouteMatcher` places the car on the planned route the way a driver would: in a window from 40 m behind its last position to at least 200 m ahead (farther at speed or after a gap), only on segments pointing within 100° of the car's heading (above 2 m/s). Position can slip back at most 20 m per fix. After three fixes with nothing near, it searches the whole route again. The old nearest-segment search could land on the other side of a divided road, a parallel street, or an overpass, show that part's (often opposite) turn, and call a missed turn.

### Replaying a drive (DEBUG only)

DEBUG builds record every drive with a destination (`RouteTraceRecorder`) to the app's own `Documents/route-traces/*.jsonl` — never to the support log, never in Release. `scripts/trace_to_fixture.py` turns a trace into a `MilehoundTests/Fixtures/RouteTraces` fixture (`--shift` offsets every coordinate so a committed fixture does not reveal where you drove), and `TurnScenarioReplayTests` replays it and checks what the card showed second by second. See [Setup](Setup).

## Following the car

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
| `MilehoundMotion.liveFollowReveal` | Shared ease-in-out (~1.05s) for map/hero/chrome |
| `AppSettings.liveFollowMap3DEnabled` | Persisted 3D/2D preference (defaults on) |
| `PlannedRouteStore` | Destination, MapKit route, remaining distance / time, reroute throttle. Owned by `TripRecordingService`, memory only |
| `PlannedRouteProgress` / `DestinationEntryPolicy` | Projection onto the route, arrival, reroute rules; search stays available while moving |
| `LiveFollowPlannedTrim` | Forward-only `strokeStart` cut that follows the car along the planned line |
| `RecordingRouteChip` / `LiveFollowDestinationSheet` | Destination card under the back button; saved places, nearby places, and search |
| `SavedPlaceDestinationOrdering` / `DestinationListSizing` | Saved-place order (most driven, newest, name) and the scrolling list height per screen class |
| `RouteMatcher` | Windowed, heading-aware placement of the car on the planned route |
| `TurnApproach` | Pure phase machine for the next junction (prepare, expanded slices, turn moment, settling) |
| `ManeuverKind` / `ManeuverGlyph` / `ManeuverMerge` | Junction classification from MapKit steps, the drawn junction icon, and the median U-turn fold |
| `RouteCardMetrics` | Route card sizes per width class; clear square for the turn moment; plate colours |
| `TurnMomentLayer` | The turn moment overlay; reads the approach on its own so the map body does not re-render per fix |
| `RouteTrace` | DEBUG-only drive recorder and the replay fixture format |

Open sequence (high level):

1. Bootstrap follow pose **before** Map mounts so MapKit does not fly world → local.
2. Fade map opacity + chrome + vehicle→puck hero together.
3. Crossfade handoff: hide hero, show map puck annotation.
4. Display-link ticks advance the interpolated vehicle (puck + growing tail) immediately; after `openSettled`, they also write `map.camera` while following (no SwiftUI `withAnimation` on camera). The coordinator pulls route geometry from the session on those ticks — a GPS breadcrumb must not rebuild the SwiftUI body.

Close stops the display link, releases the idle lock, then reverses the hero.

The traveled path is MapKit vector polylines (`.aboveRoads`) — **not** a custom `MKOverlayRenderer` (those rasterise flat, then fatten under 3D pitch):

- **History** — gap-split GPS pieces, cut into fixed-size `MKPolyline` chunks. Only *completed* chunks are overlays; they are added once and never touched. Per-second work stays bounded no matter how long the drive is.
- **Tail / tip** — the uncommitted remainder of the growing run plus a chord to the puck, one `MKPolyline`, swapped at most 10 Hz (time *and* distance gates). A new breadcrumb therefore never `removeOverlay`/`addOverlay`s history next to the puck (that 1 Hz swap is what read as a stuttering, chunky trail). While paused the recorded tail stays; only the live vehicle chord is dropped. The vehicle chord is dropped if it would be longer than 120 m, or if it points **against** the direction of travel (that would draw as colored road *ahead* of the vehicle).

One solid stroke in the selected palette hue with a thin white edge on each side (a white `TrailCasingPolyline` added just under each chunk and the tip — still MapKit’s own vector renderer). History chunks and the growing tail share only their boundary vertex, so a second parallel line cannot appear. Real GPS gaps stay split (no bird-flight chord). Stored trip points are never rewritten. After the user pans, follow camera stops but the overlays and puck annotation keep updating.

While following, puck artwork stays screen-up (the camera already faces travel). After pan / **Show entire route**, the photo + chevron rotate around the **photo-circle centre** so the sharp tip still faces travel on a north-up (or user-rotated) map. Recenter returns the identity rotation as the camera re-locks.

Start-flag images are drawn in UIKit (`RouteMapPinImage` fallback), not SwiftUI `ImageRenderer`, so the pin is never a blank bitmap when MapKit configures the annotation before a SwiftUI environment exists. The start coordinate is latched from the first breadcrumb (GPS fallback if the map opens first).

## Pins

| Pin | When |
|-----|------|
| Start (green flag) | Latched first breadcrumb (GPS fallback if the map opens first) |
| Pause (orange) | Each user pause; stays after resume |
| Trip stop (orange) | Automatic dwell stops + user pauses ≥5s persisted as `TripStop` |
| Destination (red finish) | Planned-route destination; same end pin as trip detail; removed with the route |

## Tests

Unit (in `MilehoundTests`):

- `LiveFollowCameraTests` — interpolator, coast across a 1 Hz gap, no along-track rewind, live GPS target, speed-based `followDistance`, pause freeze, camera-on-vehicle, 3D/2D lerp, Reduce Motion snap, pose ticks while not following, empty `routeVersion` until a recording service is bound
- `LiveFollowPresentationTests` — HUD/hero rects, circle-on-coordinate puck, heading rotation on north-up overview, Reduce Motion start, close morph
- `LiveFollowMapViewTests` — breadcrumb segment assembly
- `LiveFollowMapPinTests` — start once, pause accumulate, resume keeps pins, latched start coordinate, history pieces, two-point tip (nil across gaps / >120 m / backward chord), growing `tailSegment` (extends to the vehicle; keeps recorded points when the chord is refused), overview rect covers start + puck
- `ScreenIdleLockTests` — retain/release refcount
- `AppSettingsLiveFollowMapTests` — 3D preference default + persist
- `PlannedRouteStoreTests` — set / clear, offline, no route, waits for the first fix, reroute throttle, arrival, decimation, stop and discard clear it, driving along the route never swaps the overlay
- `PlannedRouteProgressTests` — projection, remaining time, search while moving, overlay roles and widths, smooth forward-only trim that ignores a nearby later stretch
- `RouteMatcherTests` / `RouteMatcherPerformanceTests` — window, heading filter, backtrack limit, reacquire; cost on a long route
- `TurnApproachTests` — junction classification (Turkish fork text reads as keep, road angle beats a misleading verb), phase thresholds and hysteresis, speed-scaled expand distance, slices that never drain on jitter, one moment per junction, no moment after a reroute, a late pass, arrival, or straight; card width classes, clear square, plate contrast on every theme
- `ManeuverMergeTests` — a median pair under 45 m folds into one U-turn; a longer gap stays two turns
- `TurnScenarioReplayTests` — synthetic drives (divided boulevard out and back, grid city, motorway fork, stopped at the junction, median U-turn) and recorded traces (an I-280 exit sequence) replayed against the expected card
- `SavedPlaceDestinationOrderingTests` / `DestinationListSizingTests` — destination order and list box height

Snapshot: `LiveFollowPlannedRouteSnapshotTests` — destination sheet on phone, landscape, closed / open Duo and iPad (Light + Dark, search while moving), RTL and accessibility text; route chip states; a long saved-place list scrolling on every shell. `TurnApproachSnapshotTests` — prepare, expanded, and moment cards across iPhone SE to Pro Max, landscape, closed / open Duo, iPad (split, Slide Over), RTL, AX text, the full glyph sheet, and the U-turn card on phone and Duo.

UI (`MilehoundUITests`, `-UITesting.plannedRouteSeed`): pick a saved place → estimate chip → remove; destination survives closing the map; search stays open while moving; iPad centered form. `-UITesting.plannedRouteUTurn` checks that a median U-turn shows as one U-turn.

Device checks live in `DeviceTestChecklist` and [TestFlight checklist](https://github.com/nurettinbas/Milehound/blob/main/docs/TESTFLIGHT_RELEASE.md) (smooth follow of camera + vehicle + palette-colored path with no 1 Hz stall, camera pull-back, trail behind the puck, show entire route with heading chevron, pause locks pan/zoom, keep-awake, start/pause pins).

## Related repo docs

- [Performance notes](https://github.com/nurettinbas/Milehound/blob/main/docs/PERFORMANCE.md) — display-link, session-owned route (no SwiftUI breadcrumb rebuild), completed-chunk history + growing tail, live GPS target, speed-based camera, planned route uploaded once with `strokeStart` progress
- [Design system](https://github.com/nurettinbas/Milehound/blob/main/docs/DESIGN_SYSTEM.md) — route chip, destination sheet, planned line style
- [TestFlight checklist](https://github.com/nurettinbas/Milehound/blob/main/docs/TESTFLIGHT_RELEASE.md) — device checks for follow feel

## See also

- [Appearance](Appearance) — path and puck follow the selected hue
- [Architecture](Architecture) — UI layer overview
- [Home](Home)
