# Live follow map

Optional full-screen MapKit view while a trip is recording. Open it from the **map control on the Trips recording card**.

No schema change — presentation and camera math only. Existing trip data is untouched.

## Product flow

1. Tap the map button on the active recording card.
2. A transparent `fullScreenCover` presents (system slide disabled).
3. The recording **card expands** into a full-screen map while the map **fades in** and the road **vehicle mark** flies into the follow **nav puck** (same timeline).
4. On the map: heading follow, live breadcrumb, **3D / 2D** toggle, recenter after pan, pause / resume / stop.
5. Close (**X**) **shrinks** the map window back onto the list card while fading out, and reverses the hero flight.
6. **Stop** from the map skips the reverse morph and plays end credits on the list.

While the cover is open, the card’s road `TimelineView` stays paused. **Reduce Motion** opens and closes instantly settled (no expand, shrink, or hero flight).

Heading only advances when GPS course is trustworthy and speed is high enough (~5 km/h); otherwise the last good heading is held so the map does not spin at a light. The camera looks a short distance ahead of the vehicle (CarPlay-style).

## Presentation (implementation)

| Piece | Role |
|-------|------|
| `LiveFollowMapView` | Cover UI, open/close choreography, map + HUD, breadcrumb polylines |
| `LiveFollowExpandingWindow` | Rounded clip from list-card frame → full screen (`clipsToBounds` for MapKit) |
| `LiveFollowCamera` | Follow pose: heading hold, look-ahead, 3D/2D pitch & distance |
| `LiveFollowPresentation` | Source/dest rects, expanding clip, hero flight Bezier, HUD morph math |
| `RecordingCardAnchor` | Card + vehicle mark global frames from `ActiveTripView` |
| `TrailhoundMotion.liveFollowReveal` | Shared ease-in-out (~1.05s) for map fade + card expand/shrink + hero |
| `AppSettings.liveFollowMap3DEnabled` | Persisted 3D/2D preference (defaults on) |

Open sequence (high level):

1. Write follow camera **before** Map mounts (`disablesAnimations`) so MapKit does not fly world → local.
2. Grow a rounded clip from the recording-card frame to full screen **together with** map opacity, chrome, and vehicle→puck hero (`revealProgress`).
3. Crossfade handoff: hide hero, show map annotation puck.
4. Enable follow-camera easing only after `openSettled`. Drop the clip once it is full-screen.

Close is the reverse: re-enable the clip at full screen, shrink it back to the list card, fade map/chrome, fly the hero back.

The map stays laid out at canvas size inside the window — only the visible rounded rect changes — so the follow camera does not appear to zoom. Hero flight stays **outside** the clip so the vehicle mark is not cut off mid-arc.

Hero path uses a quadratic Bezier (`heroFlightPoint`); placement is driven by `LiveFollowHeroArcPlacement` (`AnimatableModifier`) so progress samples the curve each frame.

Live breadcrumb polylines are decimated via `RouteDisplayPath` (max 1500 points) and split on GPS gaps — stored trip points are never rewritten.

## Tests

Unit (in `TrailhoundTests`):

- `LiveFollowCameraTests` — heading hold, pause freeze, smoothing, 3D/2D pose, recenter
- `LiveFollowPresentationTests` — HUD/hero rects, expanding clip, Reduce Motion start, close morph
- `LiveFollowMapViewTests` — breadcrumb segment assembly
- `AppSettingsLiveFollowMapTests` — 3D preference default + persist

Device checks live in `DeviceTestChecklist` and [TestFlight checklist](https://github.com/nurettinbas/Trailhound/blob/main/docs/TESTFLIGHT_RELEASE.md).

## Related repo docs

- [Performance notes](https://github.com/nurettinbas/Trailhound/blob/main/docs/PERFORMANCE.md) — recording card + live follow cost
- [TestFlight checklist](https://github.com/nurettinbas/Trailhound/blob/main/docs/TESTFLIGHT_RELEASE.md) — device checks for follow feel

## See also

- [Architecture](Architecture) — UI layer overview
- [Home](Home)
