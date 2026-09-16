# Stats

The Stats tab is a **List** of glass cards — one chrome, not three. Colors follow the selected **shell palette** (`GlassContrast` / `StatsChartTheme`), not a fixed brand-blue skin. Opening the tab does not add a third store scan.

Premium surfaces shipped with schema **V21** (year recap, badges, frequent routes, month forecast, extra widgets). Estimated fuel volume fields are **V22**. See [Architecture](Architecture).

## Layout

1. **Filter** — full-width card. Period chips (Last 7 days / Month / Custom) stay on the card with month stepper and custom dates. Category, vehicle, place, and travel are titled selection fields: one-line truncated values, 44 pt tap targets, two columns at standard type (one column at accessibility sizes). **Clear All** appears when anything is not the default and restores Last 7 days plus empty category / vehicle / place / travel. No extra fetch.
2. **2-up** — goal ring (monthly, unfiltered) beside hero numbers (distance, duration, expenses; trips instead of expenses when expense MoM is hidden). Previous-period values sit under the numbers.
3. **Summary** — remaining metrics as nested tiles in one full-width card (frost fills, not extra Material). While a filter snapshot is in flight, packed tile skeletons fill the grid so trips/expenses moving to the hero cannot leave an empty cell. Comparison data that used to live in a spreadsheet strip is on those tiles / the hero.
4. **Logged vehicle expenses** — its own full-width card. Sums **Pairing** expenses, not trip GPS fuel. A `?` explains the source. Cost/km and vehicle share bars live here; vehicle donut charts stay in the following pager.
5. **Daily / vehicles / categories** — existing swipe pagers, each in a full-width card.
6. **Premium** — year recap, badges, frequent routes, month cost forecast (after the by-category pager). Same full-card chrome. They do **not** replace year awards.
7. **Year awards** — full-width medal grid last. Loads after the first snapshot (idle ~300 ms unless the row is on screen). Rollups + expenses only — never yearly trip GPS. Recap is the story; awards are the grid. Both can be on screen. Unfiltered.

Place, journal, or category chips hide expense MoM and vehicle $/km (those filters have no expense dimension). The goal ring, premium recap, and year awards stay unfiltered.

## Premium cards

### Year recap

Compact poster hub when the year has trips: intro scene fills the card, year chip top-left, km/trips bottom-left, **Play** bottom-right (never truncates; the whole card opens the story). Empty years show a static teaser — no Play.

Full-screen cinematic story: palette Canvas pages fill the cover with looping scenes. Tap the **left third** of the screen (including the edge) to go back and the rest to go forward like Instagram — no Next. Segment bars tuck under the Dynamic Island. Close and Share sit under them as **44pt Liquid Glass circles** (same chrome as Trip detail back) and stay tappable. Share exports the **page you’re on** (same scene and copy, 9:16), not a leftover km poster. The badges page sits 3D medals inside glowing orbs. The last page wraps the year (not a slogan); its segment fills like the others, then the story closes. Hold to pause.

January plays the **previous** calendar year; other months are year-to-date. Corridor counts are for that year only. Estimated driving fuel and logged expenses stay on separate lines. Replay any time from Settings → **Play year recap**. December–January autoplay once. In January a local notification + inbox row opens the story when last year’s recap has trips and you have not watched it yet.

### Badges

Cumulative km (100 silver, 1,000 gold, 10,000 teal platinum, 100,000 lavender diamond — the full km ladder stays in the gallery even while locked), plus business / streak / cities / night / corridor ladders and trips, hours, long haul, dawn, weekend, fleet, and countries. Each family has its own color, icon, and idle.

Stats strip shows **unlocked medals only**. Expand is a plain toolbar glyph on the card; once expanded, collapse is a **44pt Liquid Glass circle** (`GlassToolbarCollapseButton`). The card grows into a glass gallery with 3D round medals (unlocked first). Locked badges show formatted progress (km or counts) without spoiling the next non-km tier.

Share on an unlocked medal is a compact palette-tint chip and exports a **9:16 story card** (atmosphere, Trailhound mark, glass plate, 3D medal + copy) for Instagram / WhatsApp stories or Messages — not a title string.

Newly unlocked badges celebrate on Stats (3 s each, then the next) and also land in the notifications inbox with a local banner (tap opens the gallery). Medals already earned from trips that existed before badges shipped show as unlocked without inbox spam; Stats plays that overlay once so missed unlocks can be watched.

### Frequent routes

Top corridor + MapKit snapshot thumbnail framed on that corridor (not a regional overview). Same compact expand as Badges: the rounded card grows into a habit map.

The map is a **habit portrait**: repeated corridors (count ≥ 2) in the same city as your top run (at most 8 on screen; store cap 40). Strokes are **driving polylines on the road**, not sky-arcs; the hero stroke is strongest. Tapping another line zooms to it. Corridors merge by saved place or a ~500 m geo cell and treat A→B as the same as B→A. Home/work labels stay privacy-safe. Collapse is the same 44pt Liquid Glass circle as Badges.

### Month cost forecast

Projected month-end total: driving fuel estimate + this month’s installments and other expenses. **Logged pump fuel is a separate line** and is never double-counted into the hero total. Independent of the comparison Logged vehicle expenses card.

The hub is a Recap-style **poster**: Canvas sparkline fills the card edge-to-edge. Title frost chip top-left, huge amount + caption metrics bottom-left, copy on a bottom atmosphere gradient (no whitish veil). The sparkline is a glow stroke in the **complementary hue** of the selected shell (Gold reads blue, Sky reads warm — never a fixed orange). The “higher / lower this month” line uses that same ink. Same compact expand glyph as Badges; the card grows into a taller poster, composition bar, and frost breakdown rows — not a grouped list. Collapse is a 44pt Liquid Glass circle.

## Widgets and deep links

Extra Home Screen widgets: **goal ring**, **last trip** (privacy-clipped thumbnail, optional), **monthly cost forecast**. Deep links `trailhound://stats/goal|forecast|recap|routes|achievements` open this tab and the matching expand/cover. Recording Pause/Stop stay on the original control widget.

## Performance

- Still a `List`. Do not flatten into one `ScrollView`.
- One native `glassEffect` per card (`glassCard` on a clear row, behind content). Nested tiles are fills.
- No `GeometryReader` in the 2-up row (fixed half-card height).
- `StatsSnapshotLoader` / `VehicleCostSnapshotLoader` on a `@ModelActor`. Window stays `selected ∪ previous ∪ goalMonth`.
- Pagers mount Swift Charts only for the visible slide (`StatsDeferredChart` / `isPageActive`).
- Filter changes show packed summary-tile skeletons until the snapshot returns (no extra fetch).
- Premium loaders run after the first snapshot path, not as an extra fetch on tab open.
- Year recap never faults GPS `points`. Frequent-route strokes are cached road polylines (`MKDirections`), not a GPS walk.

Repo detail: [docs/STATS_TAB.md](https://github.com/nurettinbas/Trailhound/blob/main/docs/STATS_TAB.md) and the Stats / Premium derived caches sections in [PERFORMANCE.md](https://github.com/nurettinbas/Trailhound/blob/main/docs/PERFORMANCE.md). Palette / glass: [Appearance](Appearance). Fuel totals: [Fuel Estimation](Fuel-Estimation).
