# Recap

The **Recap** tab sits between Statistics and Settings (Trips → Vehicles → Statistics → **Recap** → Settings). English label **Recap**, Turkish **Yıllık**. Sparkles icon. Same glass-card chrome as [Stats](Stats) (`statsFullCard`). Colors follow the selected **shell palette**.

This tab does **not** run `StatsSnapshotLoader`. Recap, forecast, and badges start when the tab appears. Forecast and recap are unfiltered (all vehicles / full year — not the Stats chips).

Phone Recap puts each section title on its glass card. As you scroll, the title stays pinned while the card shortens from the top; the year picker stays on the awards card. Badges, frequent routes, and the month forecast open and close like Settings → Support the developer: the card dissolves, then the full-screen surface scales up from that card’s center (a slight overshoot, and a blur that clears). Closing shrinks and blurs it back toward the card while the card sharpens. A leading-edge swipe runs that same close. Reduce Motion fades only. The routes map itself is not blurred.

Upright Duo and iPad portrait, including iPad mini, pack the four hubs into two equal columns from the top: Year in Review then Frequent routes, Badges then This month’s forecast. A short card does not leave a hole above the next one. The year recap story stays full width under that grid.

When the Duo hinge is fully open, the leading card column is 45% of the content and the trailing column is 55%. A landscape iPhone wider than the closed Duo cover, and iPad landscape, pack the same cards into those columns. A partially open hinge keeps the seam on the fold. Those landscape columns still drop a card into the shorter column. The closed cover and a narrower phone stay one column. Badges, Frequent routes, and month-forecast close circles sit on the **leading** side so they clear the Duo camera and status cluster. Open landscape Badges is four columns. See [Device Support](Device-Support).

Repo layout: [docs/YEAR_TAB.md](https://github.com/nurettinbas/Milehound/blob/main/docs/YEAR_TAB.md).

## Layout

1. **Year awards** — unfiltered calendar-year medal grid first (distance, night owl, goal months, busiest day, costliest vehicle / month). Year picker when more than one year has trips. Recap is the story; awards are the grid. Locked medals keep the full-color disc + dim scrim + rim lock — not a washed-out fill. Rollups + expenses only (never yearly trip GPS).
2. **Badges** — unlocked medals only on the compact strip.
3. **Frequent routes** — top corridor + MapKit thumbnail; expand is the map itself.
4. **Month cost forecast** — Recap-style poster hub (Canvas sparkline).
5. **Year recap** — last. Compact poster + **Get your Recap**; a chapter rail under the poster jumps into that story page. The first story page is a **title card** (kicker + huge year + whisper), not a km caption. A later **purpose** page names the year’s dominant category and lists every share of the year’s km — not a business-vs-personal table. A **cost** page stacks dual-hue pumps with separate frozen glass cards for estimated driving fuel and logged expenses (never summed). The two amount cards stay the same size.

## Year recap

Compact poster when the year has trips: intro scene fills the **glass plate** (vanishing road + horizon bloom — no flag or app-icon plate), year chip top-left, km + **Get your Recap** on one row, trips caption below (same overlay padding as forecast). Under the poster, a horizontal **chapter rail** sits on the Recap tab atmosphere (not inside a second glass plate). Each chapter is a wrap-dark tile: one palette glyph, a theme-tint title chip, frozen backdrop (Time keeps night navy). Tap a chapter to open the story on that page. Empty years show a static teaser — no Get your Recap, no rail.

Full-screen cinematic story. On iPhone the cover stays portrait even when the phone is already sideways; turning the phone does not lay the story out landscape. The January invitation uses that same lock. The open book and iPad keep the vertical 9:16 column. Palette Canvas pages fill the cover with looping scenes. Copy ignores the horizontal safe area and shares the canvas center, including on Duo portrait where only the trailing edge is inset. The **first page is a title card** — tracked kicker, huge year (plain digits, not a grouped distance), one-line whisper; copy sits on the horizon, not as a bottom caption. Reduce Motion skips the staged reveal. A later **purpose** page appears only when one category truly leads (Personal, Business, or a name you created). Same title-card layout: how you drove, the winner, “% of this year’s km,” then the ranked mix (percent + name + km). Extra buckets fold into Other. Not a Business vs personal table — and the page is skipped when the year is a single category or a dead heat. A **cost** page appears when the year has estimated driving fuel or logged vehicle expenses. Dual-hue pumps and frozen `.glassCard()` amount plates are **one centered block**: pumps on top, copy directly underneath, equal space above and below — never overlapping the pumps. Fuel and expenses use different inks and stay on separate lines — never added together. When both amount cards show, they share one width and a two-line label slot, so a longer title does not make one plate taller. Not a vanishing-road title card. Tap the **left third** of the screen (including the edge) to go back and the rest to go forward like Instagram — no Next. Segment bars tuck under the Dynamic Island. Close and Share sit under them as **44pt Liquid Glass circles** (same chrome as Trip detail back) and stay tappable. Share exports the **page you’re on** as a **9:16 JPEG** (same scene and copy), not a leftover km poster. Instagram / Facebook get the image only; WhatsApp / Messages / Mail keep that page’s title as the caption. The badges page sits 3D medals inside glowing orbs. The last page wraps the year (not a slogan); its segment fills like the others, then the story closes. Hold to pause.

With Apple Intelligence on, the recap line is written on the device from the same year snapshot the story already shows; it is prepared while the hub is on screen and read once when the story opens. Without the model, or if the sentence carries a number that is not in those facts, the fixed line stays. See [Apple Intelligence](Apple-Intelligence).

January plays the **previous** calendar year; other months are year-to-date. Corridor counts are for that year only. Estimated driving fuel and logged expenses stay on separate lines. Replay any time from Settings → **Play year recap**. In January a **7-day full-screen invitation** (Close or Get your Recap) replaces the old Dec/Jan story autoplay; after 7 Jan still in January it shows once (catch-up). Inbox / recap deep link skips the invitation and plays the story. A local notification + inbox row opens last year’s recap when that year has trips and you have not watched it yet.

## Badges

Cumulative km (100 silver, 1,000 gold, 10,000 teal platinum, 100,000 lavender diamond — the full km ladder stays in the gallery even while locked), plus business / streak / cities / night / corridor ladders and trips, hours, long haul, dawn, weekend, fleet, and countries. Each family has its own color, icon, and idle.

The Recap strip shows **unlocked medals only**. Expand is a plain toolbar glyph on the card; once expanded, collapse is a **44pt Liquid Glass circle** (`GlassToolbarCollapseButton`). The gallery is full screen, with 3D round medals: most recently unlocked first, then locked badges in catalog order (so the km ladder stays together). Medals stay still until the open has settled. Locked badges show formatted progress (km or counts) without spoiling the next non-km tier.

Share on an unlocked medal is a compact palette-tint chip and exports a **9:16 JPEG story card** (atmosphere, Milehound mark, glass plate, 3D medal + copy). Instagram / Facebook get the image only; WhatsApp / Messages / Mail keep the badge caption — not a title string.

Newly unlocked badges celebrate on Recap (3 s each, then the next) and also land in the notifications inbox with a local banner (tap opens the gallery). Once the gallery has finished growing — and after achievements load on a cold deep link — the newest badge gets a short **spotlight**: a sheen in its medal colour, a steady glow, then a fade, with one haptic and a VoiceOver "new" value. Reduce Motion keeps only the glowing rim. The spotlight clears itself; nothing is stored. Medals already earned from trips that existed before badges shipped show as unlocked without inbox spam; Recap plays that overlay once so missed unlocks can be watched.

## Frequent routes

Top corridor + MapKit snapshot thumbnail framed on that corridor (not a regional overview). Same open and close as Badges. The map stays sharp; the legend and close circle take the blur.

The map is a **habit portrait**: repeated corridors (count ≥ 2) in the same city as your top run (at most 8 on screen; store cap 40). Strokes are **driving polylines on the road**, not sky-arcs; the hero stroke is strongest. Tapping another line zooms to it. Corridors merge by saved place or a ~500 m geo cell and treat A→B as the same as B→A. Home/work labels stay privacy-safe. Collapse is the same 44pt Liquid Glass circle as Badges.

## Month cost forecast

Projected month-end total: driving fuel estimate + this month’s installments and other expenses. **Logged pump fuel is a separate line** and is never double-counted into the hero total. Independent of the Stats comparison Logged vehicle expenses card. Unfiltered (all vehicles).

The hub is a **poster**: Canvas sparkline fills the card edge-to-edge. On the phone the collapsing section title replaces the frost chip and keeps the standard card inset, so the corner does not clip the title; the sparkline stays edge-to-edge. The wide book and the expanded poster keep the frost chip top-left. Huge amount + caption metrics sit bottom-left, copy on a bottom atmosphere gradient (no whitish veil). The sparkline is a glow stroke in the **complementary hue** of the selected shell (Gold reads blue, Sky reads warm — never a fixed orange). The “higher / lower this month” line uses that same ink. Same open and close as Badges. The surface is a taller poster, a composition bar, and frost breakdown rows — not a grouped list. Collapse is a 44pt Liquid Glass circle.

## Widgets and deep links

Extra Home Screen widgets: **goal ring** opens Statistics; **monthly cost forecast** and last-trip stay as before. Deep links `milehound://stats/forecast|recap|routes|achievements` open **this** tab and the matching full-screen card (URLs stay under `stats/` so widgets and inbox rows keep working). A badge notification opens the gallery already grown. `milehound://stats/goal` stays on Statistics.

## Performance

- Mounts only while selected. Does **not** run `StatsSnapshotLoader`.
- Recap / forecast / badges / routes start on appear. Year awards loads on appear (first card).
- Year recap never faults GPS `points`. Frequent-route strokes are cached road polylines (`MKDirections`), not a GPS walk.
- Forecast sparkline is Canvas — not Swift Charts, no list `TimelineView`.

Repo detail: [docs/YEAR_TAB.md](https://github.com/nurettinbas/Milehound/blob/main/docs/YEAR_TAB.md) and the Recap tab section in [PERFORMANCE.md](https://github.com/nurettinbas/Milehound/blob/main/docs/PERFORMANCE.md). Palette / glass: [Appearance](Appearance). Stats filters stay on [Stats](Stats).
