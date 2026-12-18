# Apple Intelligence and questions

Milehound answers questions about your own trips and costs, and can make small suggestions with Apple’s **on-device** language model (Foundation Models). Everything is optional. The model never sees data the screen does not already show, never invents a number, and never changes anything until you tap it.

## Where it shows up

| Surface | What it does |
|---------|--------------|
| **Ask** panel | Trailing **Ask** button on the Stats filter card and in the vehicle expenses header. Type a question or tap an example; the answer shows the number, its source line, and **Show Records** |
| Siri, Shortcuts, Spotlight | Read-only intents: period distance, twelve expense questions, next service, fuel range, last trip. Same answer as the Ask panel. See [Shortcuts](Shortcuts) |
| Stats | One sentence explaining a clear distance change against the previous period |
| Recap | The year recap line, written from the year’s facts |
| Trip detail | A suggested trip note |
| Categories | A category for trips the rules left alone, and a category for a new expense |
| Trips search | Understands dates — *dün*, *last week*, *bu ay*, *March* — plus any other words, without hiding results the old text search found |
| Visual Intelligence (iOS 26) | Offers your own vehicles that look like the car in the camera |
| Writing Tools | On in notes; off in every number field |

## Questions the Ask panel understands

Distance for a period; total spend; spend by category; a category’s share; fuel spend with litres; cost per km; change from the previous period; the top category; the month-end forecast; spend by vehicle; monthly average; upcoming installments; the last fill-up; next service; fuel range; and last trip. Follow-ups (“What about last month?”) keep the previous question’s subject.

Every number comes from the same loaders as [Stats](Stats) (`VehicleCostSnapshotLoader`, `MonthCostForecastLoader`), through one engine (`MilehoundQueryEngine`, an actor). The model only turns the sentence into a structured question. When the model is not available, a keyword parser still understands common Turkish and English questions.

## Layout

| Where | Panel |
|-------|-------|
| Phone, closed Duo cover, upright Duo, narrow Split View | Bottom Liquid Glass panel. It is modal over the tab bar; tap outside or drag down to close |
| Open Duo book, wide landscape iPhone | Trailing pane, never across the hinge |
| Full-size iPad | Floating panel on the trailing edge with its own Close; switching tabs closes it |

A posture change moves the same session. See [Device Support](Device-Support).

## When it runs

- Only with **Settings → Apple Intelligence Suggestions** on, on a device where Apple Intelligence is available and ready.
- Never while a trip is recording or paused, never in the background, and never while App Lock guards the app. Siri answers need the device unlocked.
- On devices without Apple Intelligence the same screens keep their fixed text; the Ask entry is hidden and Settings explains why.
- Model calls are cached per set of facts and cancelled after 8 seconds. Category suggestions ask for at most five trips per pass, each trip once.

## Privacy

- The model runs on the device. No question, answer, trip, or receipt leaves it; there is no cloud model and no new network call.
- Generated text is checked against the facts before it is shown: a sentence with a number that is not in those facts is dropped.
- Nothing is stored by the model. Suggestions are applied only when you tap them.
- Spotlight indexes vehicles, saved places, and trips from the last 24 months; trips and places leave the index while App Lock is on.
- Privacy policy: [EN](https://github.com/nurettinbas/Milehound/blob/main/docs/PRIVACY.md) · [TR](https://github.com/nurettinbas/Milehound/blob/main/docs/PRIVACY_TR.md)

## Related

- Fill-ups, tank level, and range: [Fuel Estimation](Fuel-Estimation)
- Reading the odometer and pump display: [Vehicle Care](Vehicle-Care)
- Repo detail: [SHORTCUTS_AUTORECORD.md](https://github.com/nurettinbas/Milehound/blob/main/docs/SHORTCUTS_AUTORECORD.md) (questions), [PERFORMANCE.md](https://github.com/nurettinbas/Milehound/blob/main/docs/PERFORMANCE.md) (Apple Intelligence and questions), [DESIGN_SYSTEM.md](https://github.com/nurettinbas/Milehound/blob/main/docs/DESIGN_SYSTEM.md) (Ask panel)
- [Home](Home)
