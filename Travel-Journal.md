# Travel journal (Seyahat)

Group completed trips under one named travel so the map can show **every member route**. It is a route archive, not a photo diary, social map, or live broadcast. Shipped with schema **V19**.

**Entry point:** Trips tab → segment **Trips | Travels** (TR: **Trip’ler | Seyahatler**). No fifth tab. `AppTab` stays `trips | stats | pairing | settings`.

## Two layers (do not mix)

| Layer | Purpose | UI |
|-------|---------|-----|
| **Trip** | One recorded drive | List + trip detail |
| **Travel journal** | Named group of trips + multi-route map | Travels segment + journal detail |

Adding a trip to a journal does not change category, vehicle, fuel, or Stats rollups. Deleting a journal **nullifies** membership; it does not delete trips.

A trip belongs to **at most one** journal (`Trip.journalID`). Moving it reassigns; it is not duplicated.

## Product

- Create a **Seyahat** with a title, dates derived from members, optional note.
- The journal map draws every member route. Tapping a day-row or a polyline selects that trip (speed-colored); others stay muted brand strokes.
- From trip detail, **Add to travel** sits under the note field (Move / Remove if already a member). Hidden while a trip is still recording.
- Empty state: create the first journal, plus an optional **Suggested travel** chip. Nothing is auto-filed.

Out of v1: journal photos, multi-trip share poster, iCloud sharing, live travel.

## Suggestion chip (opt-in)

Silent auto-folder is forbidden. A chip appears above the Travels list when a candidate has not been dismissed.

**Away day:** neither start nor end sits inside a saved **Home** place. Days that start or end at home break a chain. **No home place:** no suggestions.

**Candidate:** a run of consecutive away days not already covered by a journal, and either ≥ **2 nights** or total distance ≥ **150 km**.

**Accept** creates the journal and assigns those completed trips. **Dismiss** stores a fingerprint so the same run does not nag.

## Stats

A **Travel** chip next to the favorite-place filter (independent per tab). Place and journal filters force the trip-fetch path (rollups have no those dimensions).

## Schema (V19, additive)

- New model `TravelJournal` (title, date range, optional note, denormalized trip count / distance / fuel, mosaic cover).
- Optional `Trip.journalID` + relationship (`deleteRule: .nullify`).
- Existing trips open unassigned. Live tip schema is **V20** (smart-category fields on `Trip`); journals are unchanged by V20.

List rows read denormalized totals. Do not fault `trips` or GPS points while scrolling. Mosaic cover thumbs come from `TripMapSnapshotCache` and follow light/dark appearance (same as trip-list maps; share cards stay dark).

## Key types

| Area | Types |
|------|--------|
| Model | `TravelJournal` |
| Totals | `TravelJournalTotals` |
| Suggest | `TravelJournalSuggester` |
| Paging | `TravelJournalPage` |
| UI | `TravelJournalDetailView`, `TravelJournalEditPanel`, `TravelJournalEditorSheet`, `TravelJournalRowView` |

## Related

- Repo plan: [TRAVEL_JOURNAL_PLAN.md](https://github.com/nurettinbas/Trailhound/blob/main/docs/TRAVEL_JOURNAL_PLAN.md)
- TestFlight: [TESTFLIGHT_RELEASE.md](https://github.com/nurettinbas/Trailhound/blob/main/docs/TESTFLIGHT_RELEASE.md) → Travel journal
- Architecture data layer: [Architecture](Architecture)
