# Appearance

Settings → **Appearance**. No schema change — Light/Dark/System and the shell hue live in the App Group (`appearanceMode`, `shellPalette`).

## Product flow

1. Open **Settings → Appearance**.
2. Pick **System** (default; follows the iPhone), **Light**, or **Dark**.
3. Pick a **shell color** from the 20-hue palette (default **Sky**). Light cards use native Liquid Glass **behind** the content so the atmosphere shows through as colored glass — not ice, not a dark chrome plate. Type is **white**. Dark uses a deep shade of the same color. Reduce Transparency uses an opaque mid-family fill.
4. The **Home Screen icon** follows the selected color. **Sky** keeps the Liquid Glass icon; every other hue uses a matching light/dark pair. iOS shows **one** confirmation when the icon changes. Home Screen light/dark still follows the **iPhone** appearance, not the in-app Light/Dark picker.
5. The live recording card, live-follow path, and vehicle puck use the same hue. **Stop** stays solid red. The live-follow **Pause** chip stays opaque orange.
6. The **tab bar** is the system iOS 26 Liquid Glass bar (`UITabBar`). Light uses the default system bar with a **white selected** tab (icon + title). Dark keeps unselected white and a palette selected tint. Native press + pill morph — do not copy `UITabBarAppearance`.
7. **Toolbar circles** (Trip/Travel back, share, map-expand; Stats expand collapse; Year recap Share/Close) are the **whole** 44pt Liquid Glass circle (`GlassNavCircleIcon` / `GlassToolbarCollapseButton` / `.glassCircleChrome()`). Native `glassEffect` in Light **and** Dark — same chrome as Trip detail back. Text actions (Save / Cancel / Done / Merge) stay `GlassToolbarTitle` on the system platter. The Trips merge + bell pair uses a tighter shared platter so the inline title is not truncated.
8. Trip-list thumbnails, travel-mosaic maps, and **share cards** follow Light/Dark and the selected palette (including the themed app mark). Trip / recap / badge share all export **9:16 JPEG** so Instagram Stories fills edge-to-edge. **Trip share** is the trip-detail poster (privacy-clipped map + the same 3-column `glassChrome` metric tiles as the details card). The preview **Share** capsule uses `.trailhoundProminentButton()` — Appearance `tintColor`, never a fixed Sky blue. **Year recap Share** is the visible story page. **Badge share** is atmosphere + Trailhound mark + glass plate + 3D medal. Instagram / Facebook get the image only; WhatsApp / Messages / Mail keep the caption. Switching Light/Dark keeps the last thumbnail on screen until the matching map image is ready.
9. **CarPlay Dashboard** Live Activity uses CarPlay’s system Liquid Glass like Now Playing — no solid plate and no `activityBackgroundTint`. Phone-call snapshot stacking is skipped while the in-call UI owns the dashboard. Lock Screen / Dynamic Island chrome is unchanged.

Palette hues: Sky, Ocean, Teal, Mint, Forest, Lime, Gold, Sunset, Orange, Coral, Rose, Pink, Magenta, Purple, Violet, Indigo, Slate, Graphite, Sand, Ember.

Help sheets (`?`) keep black type in Light so body copy stays readable on the system sheet. Overlay chrome (camera, photo grid, delete / merge confirm) is Material / solid — never native `glassEffect` over a live camera or map. Keyboard accessory Place name / OK chips use the same frozen overlay API; Dark chips wash palette tint so they are not a system gray plate. Horizontal chip rows inside a card clip plates at the trailing corner (`.glassChipScroller()`). `.glassNavigationChrome()` hides the bar background and the iOS 26 scroll-edge blur; map screens also hide the cream top-edge flash over MapKit. Custom back still hides the system chevron; edge-swipe pop is restored except while a vehicle editor has unsaved edits.

Glass **delete / merge confirm** (`DeleteConfirmPresenter`) is a root overlay, not a system `.alert`. Destructive confirm stays solid red. **Merge trips** uses the selected palette `tintColor` for the glyph, the Merge capsule, and the “Merging trips…” spinner — never iOS system blue / default Sky. The overlay reads `AppSettings.shellPalette` so it matches Appearance even though it sits above the tab tree.

**Buttons are the chrome**, not the label. Taps on a capsule, circle, or row fire the action — not only the title glyphs or SF Symbol. Custom controls use `.buttonStyle(.glassPlainHit)`; icon-only field clears use `.glassGlyphHit()`. Destructive / prominent recipes put the fill in `ButtonStyle.makeBody`. `.trailhoundProminentButton()` is a `shellPalette.tintColor` capsule + white rim in Light **and** Dark — never system blue. Compact DatePicker and menu Picker stay system `.plain`.

## Engine

`GlassEngineResolver` picks one renderer:

1. Reduce Transparency or `frozen` → **solid** fill (no Material resampling of a live map).
2. Dark → **material** (legacy).
3. Light + iOS 26+ + `allowsNative` → **native** (`glassEffect` + `GlassEffectContainer`).
4. Otherwise → **material**.

Overlay collapse and Year recap Share/Close are native `glassEffect` circles in Light **and** Dark (they are not Dark material plates).

Light cards, Stats full/half cards, grouped list rows, and Badges gallery cells use native `glassEffect` **behind** content (deeper mid-family tint). Do **not** wrap a `List` in `GlassEffectContainer` — that milks every row. Nested tiles and field wells stay frost fills. Camera, map overlays, share rasters, and the Badges expand morph plate stay pinned (`allowsNative: false` / `frozen:`). Budget: at most eight native glass hosts on screen.

Form/list nav text actions (Save / Cancel / Done / Merge) are `GlassToolbarTitle` (`tintColor` ink) on the system iOS 26 toolbar platter — never white / accent. Trip/Travel **back / share / map-expand**, Stats collapse, and Year recap Share/Close are 44 pt Liquid Glass circles; the **circle** is the control, not the chevron. Do not add extra live `glassEffect` hosts on a map beyond the Stats collapse circle. Compact frozen 36pt stays available for a smaller map chip.

Tokens and code map: [docs/DESIGN_SYSTEM.md](https://github.com/nurettinbas/Trailhound/blob/main/docs/DESIGN_SYSTEM.md). Performance / glass budget: [PERFORMANCE.md](https://github.com/nurettinbas/Trailhound/blob/main/docs/PERFORMANCE.md).

## Tests

Unit: `GlassPaletteTests`, `GlassContrastTests`, `ShellPaletteTests`, `GlassEngineTests`, `DeleteConfirmPresenterTests` (palette merge confirm, not system blue), `TripShareCaptionTests` (9:16 story canvas + palette wash, not fixed charcoal), `SocialImageShareTests` (JPEG file; Instagram/Facebook omit caption), `AchievementShareRendererTests` (9:16 badge poster), `BundleBrandAssetTests`.

Device checks live in `DeviceTestChecklist` (open Light wash on Forest/Gold, one iOS icon confirmation, share card is 9:16 and follows palette including the Share capsule, merge confirm + spinner match the shell hue, tap the **capsule** on delete/merge confirm — not only the title).

## See also

- [Architecture](Architecture) — glass engine, `AppIconSync`, snapshot cache
- [Live Follow](Live-Follow) — path and puck use the selected hue
- [Stats](Stats) — glass cards follow the same palette
- [Fuel Estimation](Fuel-Estimation) — trip detail fuel lines
- [Home](Home)
