# Milehound Wiki

Privacy-first trip recorder for iOS — GPS routes, fuel/EV/LPG cost estimates, a tank estimate from your fill-ups, questions answered on device (Ask, Siri, Shortcuts), travel journals, vehicle care reminders & expenses (including an on-device receipt photo), Recap tab (year awards / badges / habit routes / forecast / year story), a 20-color Liquid Glass shell, wide-phone and Duo books, and every mile kept on device. Optional tips in Settings → About unlock nothing.

## Pages

| Page | Description |
|------|-------------|
| [Setup](Setup) | Development setup, signing, tests, Shortcuts |
| [Architecture](Architecture) | Project layout, data layer, Stats comparison loaders, recording stack (schema **V26**) |
| [Apple Intelligence](Apple-Intelligence) | Ask panel, Siri / Shortcuts / Spotlight questions, on-device suggestions, trip search by date, privacy |
| [Device Support](Device-Support) | iPhone, wide landscape phone book, Duo closed/open, upright Recap columns, iPad pane shares |
| [Appearance](Appearance) | Light/Dark switch, Match iPhone, text size, in-app language, 20-color palette, Home Screen icon, Places and categories page, cold-launch intro, Start gallop, themed share cards |
| [Stats](Stats) | Glass-card layout, pinned section titles, filters, comparison, 45/55 book, widgets |
| [Recap](Recap) | Recap tab: pinned titles, upright two-column hubs, year awards, 3D badges, frequent-route map, month forecast, year recap story + chapter rail, January invitation |
| [Live Follow](Live-Follow) | Maps-style follow, speed-based camera, palette-colored traveled path, route overview clear of the recording card, planned route with junction icons and a median U-turn shown as one U-turn, pause locks pan/zoom, keep-awake, start/pause pins |
| [Fuel Estimation](Fuel-Estimation) | Avg vs estimated fuel (v6 additive GPS litres), LPG on the petrol curve, not a pump reading (V22 fields); fill-ups, tank level, range, and measured-vs-estimated (V26) |
| [Shortcuts](Shortcuts) | Pairing wizard, named Shortcut + Run Shortcut Personal Automations |
| [Notifications](Notifications) | Inbox from the bell: phone push-through vs book preview, place names, trip deep links, kilometre care reminders |
| [Travel Journal](Travel-Journal) | Seyahat grouping; side-by-side Trips \| Travels on the wide book (V19) |
| [Vehicle Care](Vehicle-Care) | Reminders vs expenses, odometer that trips advance (V24), kilometre or date reminders, HGS / parking / vehicle tax, installments (V14), receipt photo + on-device amount (V23), fuel status card + tank capacity (V26), odometer and pump-display reading |
| [Contributing](Contributing) | How to contribute (issues, PRs, conventions) |

## Also in the repo

- [README](https://github.com/nurettinbas/Milehound#readme)
- [Battery optimization](https://github.com/nurettinbas/Milehound/blob/main/docs/BATTERY_OPTIMIZATION.md)
- [Design system](https://github.com/nurettinbas/Milehound/blob/main/docs/DESIGN_SYSTEM.md) — Liquid Glass, 20-color shell palette, engine rules
- [Performance notes](https://github.com/nurettinbas/Milehound/blob/main/docs/PERFORMANCE.md)
- [Fuel estimation (engine)](https://github.com/nurettinbas/Milehound/blob/main/docs/FUEL_ESTIMATION.md) — bands, write/read paths, calibration (wiki: [Fuel Estimation](Fuel-Estimation))
- [Stats tab](https://github.com/nurettinbas/Milehound/blob/main/docs/STATS_TAB.md)
- [Recap tab](https://github.com/nurettinbas/Milehound/blob/main/docs/YEAR_TAB.md) (wiki: [Recap](Recap))
- [Shortcuts wizard (repo)](https://github.com/nurettinbas/Milehound/blob/main/docs/SHORTCUTS_AUTORECORD.md) (wiki: [Shortcuts](Shortcuts))
- [TestFlight checklist](https://github.com/nurettinbas/Milehound/blob/main/docs/TESTFLIGHT_RELEASE.md)
- [Vehicle care plan (TR)](https://github.com/nurettinbas/Milehound/blob/main/docs/VEHICLE_CARE_PLAN.md)
- [Travel journal plan](https://github.com/nurettinbas/Milehound/blob/main/docs/TRAVEL_JOURNAL_PLAN.md)
- [Privacy policy](https://github.com/nurettinbas/Milehound/blob/main/docs/PRIVACY.md) — on-device data, receipt photos, optional tips, diagnostic reports, GDPR / KVKK rights
- [Gizlilik Politikası ve KVKK Aydınlatma Metni](https://github.com/nurettinbas/Milehound/blob/main/docs/PRIVACY_TR.md) — Turkish privacy policy and KVKK notice
- [Acknowledgements](https://github.com/nurettinbas/Milehound/blob/main/docs/ACKNOWLEDGEMENTS.md) — CC BY-SA 3.0 credits for the trip sounds
- [Support](https://github.com/nurettinbas/Milehound/blob/main/docs/SUPPORT.md) — contact and Report a problem

---

**Stack:** SwiftUI · SwiftData · MapKit · CoreLocation · App Intents · Foundation Models · Vision · WidgetKit · ActivityKit  
**License:** [MIT](https://github.com/nurettinbas/Milehound/blob/main/LICENSE)
