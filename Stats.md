# Stats

The Stats tab is a **List** of glass cards — one chrome, not three. Colors follow the selected **shell palette** (`GlassContrast` / `StatsChartTheme`), not a fixed brand-blue skin. Opening the tab does not add a third store scan.

Year recap, badges, frequent routes, month forecast, and year awards live on the **[Recap](Recap)** tab — not here.

Premium derived caches shipped with schema **V21**. Estimated fuel volume fields are **V22**. The Ask panel and the why sentence add no schema. See [Architecture](Architecture).

## Layout

1. **Filter** — full-width card. Period chips (Last 7 days / Month / Custom) stay on the card with month stepper and custom dates. Category, vehicle, place, and travel are titled selection fields: one-line truncated values, 44 pt tap targets, two columns at standard type (one column at accessibility sizes). **Clear All** appears when anything is not the default and restores Last 7 days plus empty category / vehicle / place / travel. No extra fetch.
2. **2-up** — goal ring (monthly, unfiltered) beside hero numbers (distance, duration, expenses; trips instead of expenses when expense MoM is hidden). Previous-period values sit under the numbers.
3. **Summary** — remaining metrics as nested tiles in one full-width card (frost fills, not extra Material). While a filter snapshot is in flight, packed tile skeletons fill the grid so trips/expenses moving to the hero cannot leave an empty cell. Comparison data that used to live in a spreadsheet strip is on those tiles / the hero.
4. **Logged vehicle expenses** — its own full-width card. Sums **Pairing** expenses, not trip GPS fuel. A `?` explains the source. Cost/km and vehicle share bars live here; vehicle donut charts stay in the following pager.
5. **Daily / vehicles / categories** — existing swipe pagers, each in a full-width card. Section titles sit on the card: Daily, Weekday, Split, Vehicles, Categories.

Phone Stats puts **Summary** on the goal card and the period inside the hero card and the metrics grid. As you scroll, that title stays on the card while the card shortens from the top. Once only the title strip is left, the strip fades out where it sits and fades back in when you scroll down. The filter card stays in the list.

With Apple Intelligence available and **Settings → Apple Intelligence Suggestions** on, the filter card carries a trailing **Ask** button (hidden while recording, so the card keeps its old layout without a model). The answer uses the same loaders as this tab. When distance changed clearly against the previous period, one generated sentence under the summary metrics grid says why, from the facts already on screen; it loads after the snapshot and never re-renders the page. See [Apple Intelligence](Apple-Intelligence).

Place, journal, or category chips hide expense MoM and vehicle $/km (those filters have no expense dimension). The goal ring stays unfiltered.

On an open Duo, Daily distance is a titled card on the trailing chart column in both the upright fold and the landscape book.

When the Duo hinge is fully open, the summary column is 45% of the content and the distribution charts are 55%. A landscape iPhone wider than the closed Duo cover uses that same 45/55. A partially open hinge keeps the seam on the fold. The closed cover and a narrower phone stay one column. See [Device Support](Device-Support).

LPG litres add with petrol, diesel, and hybrid. Kilowatt-hours stay on their own total. See [Fuel Estimation](Fuel-Estimation).

## Widgets and deep links

Extra Home Screen widgets: **goal ring**, **last trip** (privacy-clipped thumbnail, optional), **monthly cost forecast**. Goal opens **this** tab (`milehound://stats/goal`). Forecast, recap, routes, and achievements open [Recap](Recap). Recording Pause/Stop stay on the original control widget.

## Performance

- Still a `List`. Do not flatten into one `ScrollView`.
- One native `glassEffect` per card (`glassCard` on a clear row, behind content). Nested tiles are fills.
- No `GeometryReader` in the 2-up row (fixed half-card height).
- `StatsSnapshotLoader` / `VehicleCostSnapshotLoader` on a `@ModelActor`. Window stays `selected ∪ previous ∪ goalMonth`.
- Pagers mount Swift Charts only for the visible slide (`StatsDeferredChart` / `isPageActive`).
- Filter changes show packed summary-tile skeletons until the snapshot returns (no extra fetch).
- Recap-tab loaders do **not** run on Stats open.

Repo detail: [docs/STATS_TAB.md](https://github.com/nurettinbas/Milehound/blob/main/docs/STATS_TAB.md) and the Stats section in [PERFORMANCE.md](https://github.com/nurettinbas/Milehound/blob/main/docs/PERFORMANCE.md). Palette / glass: [Appearance](Appearance). Fuel totals: [Fuel Estimation](Fuel-Estimation). Recap story / badges / forecast: [Recap](Recap).
