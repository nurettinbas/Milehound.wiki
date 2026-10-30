# Vehicle care & expenses

Track due dates (reminders) and paid costs (expenses) per vehicle. Shipped with schema **V13**; monthly installments in **V14**; receipt photos in **V23**; odometer anchor in **V24**.

**Entry point:** **Pairing** tab → vehicle detail (single screen). Wide layouts: [Device Support](Device-Support).

## Two layers (do not mix)

| Layer | Purpose | Model |
|-------|---------|-------|
| **Tracking & reminders** | Inspection, insurance, comprehensive cover, service — by date, by kilometres, or whichever comes first — plus local push | `VehicleSchedule` |
| **Expenses** | Amount paid (separate ledger) | `VehicleExpense` |

Adding a reminder is not logging an expense. **Mark done** (visible checkmark on the reminder row, or leading swipe) opens completion, logs the cost, and rolls the next due date. **Add expense** only writes a cost row.

## Screen order

1. **Vehicle info** — profile draft, including an optional **Odometer**. Save sits under the vehicle card, not in the nav bar (`PairingVehicleEditorForm` embedded)
2. **Tracking & reminders** — **Add reminder** is the row button at the top of the section, above the rows. Done stays on each row
3. **Expenses** — **Add expense** is the same kind of row button, at the top of the section, above the rows

On the open book, on a landscape iPhone wider than the closed Duo cover, and on iPad in both orientations, the focused vehicle’s photo or icon sits beside its name, on one atmosphere. When the hinge is fully open, the Vehicles list is 60% and the focus pane is 40%. Vehicle detail on that same pose, and on iPad landscape, keeps the profile on the leading side (40%) and scrolls Tracking & reminders plus expenses together on the trailing side (60%). iPad portrait keeps vehicle detail as one column. A partially open hinge keeps both seams on the fold. Add reminder and Add expense slide in from the trailing edge and fill that pane; back and Save slide it back out. The closed cover and a narrower phone, including iPhone SE, stay one list in landscape. The Shortcuts card keeps the setup copy above the guide.

### Vehicle avatar photo

On vehicle info: **Add / Change** opens the atmospheric Library / Camera chooser. Choosing either presents an in-app ~70% overlay (recent gallery grid + All Photos, or live camera). After pick/capture, inline framing crops the avatar; Save writes a 256px thumb via `VehiclePhotoStore` (`photoFileName` on `VehicleProfile`). Used in lists, recording, and Live Activity.

Cost charts live only on **Stats** (`VehicleCostSnapshotLoader` / Vehicle costs).

## Receipt photo (V23)

An expense can carry one receipt photo. Take a photo or pick one from the library (same Library / Camera sheet as vehicle photos, no framing step). The form shows a thumbnail; tap it for a full-screen viewer with pinch and double-tap zoom. A receipt glyph marks expenses that have one. Every slice of an installment plan shares the same file. Deleting one slice keeps the file while any expense still references it.

**Read Amount** is optional. Apple’s on-device text recognition (Vision) finds the total line (GENEL TOPLAM, ÖDENECEK, TOPLAM, TOTAL…, skipping ARA TOPLAM / KDV / change), outlines it on the photo, and can offer other amounts it found. Nothing fills in until **Use This Amount**. The sheet warns that text recognition can make mistakes. It works offline. The photo and its text never leave the iPhone.

The JPEG is stored in Application Support `ExpenseReceipts/` (`ExpenseReceiptStore`). SwiftData stores only `receiptFileName`. Opening an existing store adds that optional column; amounts, dates, and installments stay.

## Installments (V14)

When adding (or completing) an expense, split the purchase into **monthly installments** (2–24). Each month’s equal share appears on Stats in that month (leftover kuruş on the last slice). Existing one-shot expenses stay one-shot.

## Expense categories (picker)

Fuel · Traffic insurance · Casco · Service · Inspection · Repair · Accessory · HGS · Parking · Vehicle tax (MTV) · Other

`VehicleExpense.categoryRaw` is already a string. HGS, parking, and MTV are cases on that string — they did not bump the store. The live store is **V24** for the odometer anchor. Opening the store does not rewrite or delete rows. Legacy raw values map on read: `insurance` → traffic insurance, `tax` → MTV, `parts` → accessory. Stored `parking` is the parking case. A row saved as `other` is not guessed into HGS from its note.

Stats and Recap do not add a query. HGS, parking, and MTV roll into the **other** cost bucket with inspection and accessory. The month-forecast hero counts them on the non-fuel line. Year-recap logged pump fuel stays fuel only. The category bar still draws every amount; its legend names the eight largest when more than eight categories are present.

**Mark done** on a traffic-insurance reminder prefills **Traffic insurance**; the same category is available when adding an expense manually.

## Odometer (V24)

The vehicle profile has an optional **Odometer** (digits only, 0…2,000,000). The typed number is the anchor. Trips that start at or after that moment add their distance. Earlier trips are not added again. Clearing the field turns kilometre reminders off; date reminders stay. A typed reading, including one entered when a service is marked done, replaces the anchor. Deleting or editing a trip adjusts the cache. Merging trips recomputes it from the trips that remain.

V24 only adds `odometerAnchorKm`, `odometerAnchorAt`, and `odometerTripMetersSinceAnchor` on `VehicleProfile`. `currentOdometerKm` stays the cached total. Existing rows open with `nil`. The first launch copies a stored reading into the anchor and does not add old trips.

A service or inspection can repeat every N kilometres, or use whichever of the date and the kilometre comes first. The first target can differ from the repeating interval (first service at 1,000 km, then every 4,000). Quick picks are 1,000, 4,000, 6,000, 10,000, and 15,000; the stepper runs from 500 to 50,000. The “soon” window is 15% of the interval, clamped to 300…1,500 km. With no odometer, only the date is used.

## Notifications

Staged ladder (each stage at most once; no daily spam):

- Service / inspection / custom: **30 days** → **1 week** → **due day** → **one overdue** (morning after due)
- Insurance / comprehensive: **1 week** → **due day** → **one overdue**
- OS push + in-app inbox; overdue catch-up fires once if the due date already passed when the app opens
- Kilometres: one early, one at the target, one overdue, per target kilometre. They fire after a trip is saved or when the app becomes active. They do not fire while a trip is recording or paused. Marking the service done moves the target, so the next cycle can notify again
- Overdue also shows as a red **in-app banner** on Trips

Tap notification → open that vehicle’s care screen (`VehicleCareNotificationScheduler` / `TabSelection.openVehicleCare`). Inbox layout: [Notifications](Notifications).

## Key types

| Area | Types |
|------|--------|
| Models | `VehicleSchedule`, `VehicleExpense` (`receiptFileName`), `VehicleCareEnums` |
| Receipt | `ExpenseReceiptStore`, `ReceiptAmountParser` |
| Odometer | `VehicleOdometerService` |
| Due / summary | `VehicleCareDueCalculator`, `VehicleCareSummaryStore` |
| Notifications | `CareReminderPlanner`, `KmReminderPlanner`, `VehicleCareNotificationScheduler` |
| Complete schedule | `VehicleScheduleCompletionService` |
| Stats costs | `VehicleCostSnapshot`, `VehicleCostSnapshotLoader` |
| UI | `Views/VehicleCare/*`, banner on trip list, recording service badge |

## Performance notes

- Profile edits: draft + Save
- Due state: `VehicleCareSummaryStore` (shared summary, not heavy per-row work)
- Mini cost chart: debounce; avoid faulting trip GPS points
- Charts use glass / brand colors (no rainbow series)

## Related

- Repo plan: [VEHICLE_CARE_PLAN.md](https://github.com/nurettinbas/Trailhound/blob/main/docs/VEHICLE_CARE_PLAN.md)
- TestFlight checks: [TESTFLIGHT_RELEASE.md](https://github.com/nurettinbas/Trailhound/blob/main/docs/TESTFLIGHT_RELEASE.md) → Vehicle care & expenses
- Architecture data layer: [Architecture](Architecture)
