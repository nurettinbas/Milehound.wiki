# Live follow map

Optional full-screen MapKit view while a trip is recording. Open it from the **map control on the Trips recording card**.

No schema change — presentation and camera math only.

## Product flow

1. Tap the map button on the active recording card.
2. A transparent `fullScreenCover` presents (system slide disabled).
3. Map fades in while the road **vehicle mark** flies into the follow **nav puck** (curved side-sweep).
4. On the map: heading follow, live breadcrumb, **3D / 2D** toggle, pause / resume / stop.
5. Close reverses the hero flight back to the list-card vehicle while the map and chrome fade out.

While the cover is open, the card’s road `TimelineView` stays paused.

## Presentation (implementation)

| Piece | Role |
|-------|------|
| `LiveFollowMapView` | Cover UI, open/close choreography, map + HUD |
| `LiveFollowPresentation` | Source/dest rects, hero flight Bezier, camera helpers |
| `RecordingCardAnchor` | Card + vehicle mark global frames from `ActiveTripView` |
| `TrailhoundMotion.liveFollowReveal` | Shared ease-in-out (~1.05s) for map/hero/chrome |

Open sequence (high level):

1. Write follow camera **before** Map mounts (`disablesAnimations`) so MapKit does not fly world → local.
2. Fade map opacity + chrome + vehicle→puck hero together.
3. Crossfade handoff: hide hero, show map annotation puck.
4. Enable follow-camera easing only after `openSettled`.

Close is the reverse: hide puck, show hero at puck, fly back to the card vehicle, fade map/chrome.

Hero path uses a quadratic Bezier (`heroFlightPoint`); placement is driven by `LiveFollowHeroArcPlacement` (`AnimatableModifier`) so progress samples the curve each frame.

## Settings

- **3D follow** preference: `AppSettings.liveFollowMap3DEnabled` (pitch / buildings).

## Related repo docs

- [Performance notes](https://github.com/nurettinbas/Trailhound/blob/main/docs/PERFORMANCE.md) — recording card + live follow cost
- [TestFlight checklist](https://github.com/nurettinbas/Trailhound/blob/main/docs/TESTFLIGHT_RELEASE.md) — device checks for follow feel

## See also

- [Architecture](Architecture) — UI layer overview
- [Home](Home)
