# Stats

The Stats tab is a **List** of glass cards — one chrome, not three. Colors follow the selected **shell palette** (`GlassContrast` / `StatsChartTheme`), not a fixed brand-blue skin. Opening the tab does not add a third store scan.

## Layout

1. **Filter** — full-width card. Period chips (Last 7 days / Month / Custom) stay on the card with month stepper and custom dates. Category, vehicle, place, and travel are titled selection fields: one-line truncated values, 44 pt tap targets, two columns at standard type (one column at accessibility sizes). **Clear All** appears when anything is not the default and restores Last 7 days plus empty category / vehicle / place / travel. No extra fetch.
2. **2-up** — goal ring (monthly, unfiltered) beside hero numbers (distance, duration, expenses; trips instead of expenses when expense MoM is hidden). Previous-period values sit under the numbers.
3. **Summary** — remaining metrics as nested tiles in one full-width card (frost fills, not extra Material). While a filter snapshot is in flight, packed tile skeletons fill the grid so trips/expenses moving to the hero cannot leave an empty cell. Comparison data that used to live in a spreadsheet strip is on those tiles / the hero.
4. **Daily / vehicles / categories** — existing swipe pagers, each in a full-width card. Vehicle ranking (Capsule bars, not Swift Charts) is inside the vehicles card, above the donut pager.
5. **Year in review** — full-width card, medals nested 2×3. Loads after the first snapshot (idle ~300 ms unless the row is on screen). Rollups + expenses only — never yearly trip GPS.

## Premium (recap, badges, routes, forecast)

Inserted after the chart pagers. **Badges** expand in place into a glass gallery. Unlocked medals have a compact palette-tint **Share** chip (same in-card CTA as recap Play). Share exports a **9:16 story PNG** — atmosphere, Trailhound mark, frozen glass plate, 3D medal and copy — so Instagram / WhatsApp stories and Messages get the card, not a title string. Year recap Share is the visible story page at the same 9:16 size.

## Performance

- Still a `List`. Do not flatten into one `ScrollView`.
- One `Material` per card (`glassCard` on a clear row). Nested tiles are fills.
- No `GeometryReader` in the 2-up row (fixed half-card height).
- `StatsSnapshotLoader` / `VehicleCostSnapshotLoader` on a `@ModelActor`. Window stays `selected ∪ previous ∪ goalMonth`.
- Pagers mount Swift Charts only for the visible slide (`StatsDeferredChart` / `isPageActive`).
- Filter changes show packed summary-tile skeletons until the snapshot returns (no extra fetch).
- Place, journal, or category chips hide expense MoM and vehicle $/km.

Repo detail: [docs/STATS_TAB.md](https://github.com/nurettinbas/Trailhound/blob/main/docs/STATS_TAB.md) and the Stats section in [PERFORMANCE.md](https://github.com/nurettinbas/Trailhound/blob/main/docs/PERFORMANCE.md). Palette / glass: [Appearance](Appearance).
