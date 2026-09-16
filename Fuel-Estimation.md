# Fuel estimation

Trailhound shows **two** fuel figures. Neither is a pump reading.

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

## Measurements

Changing L/100 on a trip and saving marks **that trip** as a measurement. It does not replace the vehicle average. Enough accepted samples learn a bounded per-vehicle bias (`VehicleFuelCalibration`, schema **V22**). Logged pump expenses are not training labels.

## Schema

Optional GPS-fuel volume / measurement fields on `Trip`, matching rollup volumes, and `VehicleFuelCalibration`. Additive only — existing trips, GPS traces, and Avg fuel stay. Opening an existing store does **not** reset `Trailhound.store`.

Engine, bands, and write/read paths: [docs/FUEL_ESTIMATION.md](https://github.com/nurettinbas/Trailhound/blob/main/docs/FUEL_ESTIMATION.md). Models: [Architecture](Architecture). Stats display: [Stats](Stats).

## See also

- [Architecture](Architecture) — V18 / V22 fuel fields
- [Stats](Stats) — dual avg / estimated charts
- [Home](Home)
