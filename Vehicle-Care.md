# Vehicle care & expenses

Track due dates (reminders) and paid costs (expenses) per vehicle. Shipped with schema **V13**; monthly installments in **V14**.

**Entry point:** **Pairing** tab → vehicle detail (single screen). Tabs are `trips | stats | pairing | settings` — there is no separate Vehicles tab.

## Two layers (do not mix)

| Layer | Purpose | Model |
|-------|---------|-------|
| **Tracking & reminders** | Inspection, insurance, comprehensive cover, service due dates + local push | `VehicleSchedule` |
| **Expenses** | Amount paid (separate ledger) | `VehicleExpense` |

Adding a reminder is not logging an expense. **Mark done** (visible checkmark on the reminder row, or leading swipe) opens completion, logs the cost, and rolls the next due date. **Add expense** only writes a cost row.

## Screen order

1. **Vehicle info** — profile draft + Save (`PairingVehicleEditorForm` embedded)
2. **Tracking & reminders** — due list, Add reminder, Done on each row
3. **Expenses** — list + Add expense

### Vehicle avatar photo

On vehicle info: **Add / Change** opens the atmospheric Library / Camera chooser. Choosing either presents an in-app ~70% overlay (recent gallery grid + All Photos, or live camera). After pick/capture, inline framing crops the avatar; Save writes a 256px thumb via `VehiclePhotoStore` (`photoFileName` on `VehicleProfile`). Used in lists, recording, and Live Activity.

Cost charts live only on **Stats** (`VehicleCostSnapshotLoader` / Vehicle costs).

## Installments (V14)

When adding (or completing) an expense, split the purchase into **monthly installments** (2–24). Each month’s equal share appears on Stats in that month (leftover kuruş on the last slice). Existing one-shot expenses stay one-shot.

## Expense categories (picker)

Fuel · Traffic insurance · Comprehensive · Service · Inspection · Breakdown · Accessory · Other

Legacy raw values (`insurance` → traffic insurance, `tax` / `parking` → other, `parts` → accessory) map on read; no extra schema bump.

**Mark done** on a traffic-insurance reminder prefills **Traffic insurance**; the same category is available when adding an expense manually.

## Notifications

Staged ladder (each stage at most once; no daily spam):

- Service / inspection / custom: **30 days** → **1 week** → **due day** → **one overdue** (morning after due)
- Insurance / comprehensive: **1 week** → **due day** → **one overdue**
- OS push + in-app inbox; overdue catch-up fires once if the due date already passed when the app opens
- Overdue also shows as a red **in-app banner** on Trips

Tap notification → open that vehicle’s care screen (`VehicleCareNotificationScheduler` / `TabSelection.openVehicleCare`).

## Key types

| Area | Types |
|------|--------|
| Models | `VehicleSchedule`, `VehicleExpense`, `VehicleCareEnums` |
| Due / summary | `VehicleCareDueCalculator`, `VehicleCareSummaryStore` |
| Notifications | `CareReminderPlanner`, `VehicleCareNotificationScheduler` |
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
