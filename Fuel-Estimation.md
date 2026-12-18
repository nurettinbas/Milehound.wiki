# Fuel estimation

Milehound shows **two** fuel figures. Neither is a pump reading. Fill-ups you log are pump facts; they drive the tank estimate and check the estimate (see [Fill-ups, tank level, and range](#fill-ups-tank-level-and-range-v26)).

| Label | What it is |
|-------|------------|
| **Avg fuel** | Catalog cost: `distance × C₀ / 100 × unit price` |
| **Est. fuel** | The same `C₀`, plus GPS litres for this trip’s speeds, waiting, acceleration, and likely cold start |

`C₀` is **this car’s** average (L/100 km or kWh/100 km) from the vehicle or a trip snapshot — not a fleet default. Unit price is per litre or per kWh. If `C₀` is missing, both lines stay empty.

## Product flow

1. Set consumption and unit price on the **vehicle** (and optionally in Settings).
2. Trip detail shows **Avg fuel** next to **Estimated** (currency · litres or kWh · L/100). Estimated also shows driving efficiency, a traffic **label**, and factor chips.
3. **Avg fuel calculate** (with ?) edits this trip’s consumption and unit price; the live line is **Avg fuel estimate**.
4. Stats totals and the dual daily chart match after backfill. Month forecast, year recap, travel-journal totals, the trip-list chip, and widgets stay on **Avg** (catalog), not GPS-adjusted Est.

A map **Stop** pin is **not** engine-off. Auto-detected parking sits on the same GPS hole as a traffic queue.

## Additive litres (model v6)

```
Avg  = km × C₀ / 100

Est litres = Avg
           + speedDelta      // km × C₀/100 × (distance-weighted speed factor − 1)
           + idle            // idle hours × idle L/h(C₀)
           + transient       // acceleration energy, ≤ 35% of Avg
           + cold start      // previous trip soak, scaled to C₀

L/100 = 100 × Est litres / km
cost  = Est litres × unit price
```

Traffic is a label, not a multiplier. Same GPS trace at C₀=5 vs C₀=12 keeps `rate/C₀`. Unusable GPS shrinks confidence so Est. falls back toward catalog plus a cautious cold start.

Short stop-go is usually **above** your average; a steady highway trip is usually **below**.

## LPG

LPG is a liquid fuel next to petrol, diesel, and hybrid. It uses the petrol speed knots, idle, cold start, and transient. It is still litres and L/100 km. Absolute volume scales with that vehicle’s `C₀` — switching a car to LPG does not invent a higher consumption.

Settings shows one price row per fuel type on your vehicles. LPG has its own liter price (not the petrol/diesel/hybrid price, and not the EV kWh price). A trip that already stored `fuelUnitPrice` keeps that snapshot. No schema change: `fuelTypeRaw` is already a string (`lpg`).

In a mixed Stats filter, cost still totals. Litres and kWh are not added together. LPG counts as liquid litres, so it adds with petrol, diesel, and hybrid.

## Measurements

Changing L/100 on a trip and saving marks **that trip** as a measurement. It does not replace the vehicle average. Enough accepted samples learn a bounded per-vehicle bias (`VehicleFuelCalibration`, schema **V22**). Measured intervals between full fills (below) join those samples, weighted by distance.

## Fill-ups, tank level, and range (V26)

A **Fuel** expense can carry litres (or kWh) and a **Full tank** switch, and the vehicle can carry a **Tank capacity**. These are pump facts, kept apart from the GPS estimate. Litres can come from the pump or e-Archive QR, the printed `LT` line on the receipt, or a photo of the pump display — always confirmed by you.

- **Measured interval:** between two full fills, litres are every fill after the first full one up to and including the next full one; km are the trips started inside that window. Intervals under 50 km or outside 1.5–40 L/100 are dropped. An interval is compared with the estimate only when estimated trips cover at least 80% of its km.
- **Measured vs estimated:** after three full fills (two intervals), the vehicle screen says how far trip estimates were from what you filled, over the last five usable intervals. Within ±2% reads as on target.
- **Tank level:** start full at the last full fill, add later partial fills (never above capacity), subtract each later trip’s estimate (or km × L/100 when it has none). L/100 is the last measured interval when one exists (**measured**), else the vehicle setting (**setting**). Range = litres ÷ L/100 × 100. Below 15% is low.
- **Without a tank size** the card shows litres used since the last full fill.
- **Low-fuel reminder (optional):** one notification per vehicle per full fill, after a trip is saved, never while recording.

It is still an estimate, not a gauge reading. Card layout: [Vehicle Care](Vehicle-Care). Fuel range is also a Siri / Shortcuts question: [Apple Intelligence](Apple-Intelligence).

## Schema

Optional GPS-fuel volume / measurement fields on `Trip`, matching rollup volumes, and `VehicleFuelCalibration` (V22). **V26** adds optional `VehicleExpense.fuelVolume`, `VehicleExpense.isFullTank`, and `VehicleProfile.fuelTankCapacityLitres`. Additive only — existing trips, expenses, GPS traces, and Avg fuel stay; existing rows open with `nil` and nothing is backfilled. Opening an existing store does **not** reset `Milehound.store`.

Engine, bands, and write/read paths: [docs/FUEL_ESTIMATION.md](https://github.com/nurettinbas/Milehound/blob/main/docs/FUEL_ESTIMATION.md). Models: [Architecture](Architecture). Stats display: [Stats](Stats).

## See also

- [Architecture](Architecture) — V18 / V22 fuel fields; V26 fill-up litres, full tank, and tank capacity. V23 is the receipt column, V24 the odometer anchor
- [Stats](Stats) — dual avg / estimated charts
- [Home](Home)
