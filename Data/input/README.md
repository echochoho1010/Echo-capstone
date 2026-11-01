# East Coast Pro — external release

Simulator input for `v1_lane_design.ipynb` and `v1_event_level_milp.ipynb`. The OD forecast is the file that changes between runs. The other files at this folder's root are network parameters.

Run results live in [`../output/`](../output/).

## Layout

| Path | Role |
|---|---|
| `./` | Current forecast and network parameters |
| `scenarios/` | Alternate OD forecasts, same columns and same use as `od_volume.csv` |
| `docs/` | Write-up and covariates for those forecasts |

## Root files

- `sites.csv` — location, dock doors, sort window, then site identity
- `od_volume.csv` — OD-day package count and average cube
- `hourly_sort_rate.csv` — one parcels/hour number per site
- `injection_by_hour.csv` — local-hour injection share by origin
- `od_routes.xlsx` — ordered OD paths
- `lane_transit.xlsx` — public-bounded 2 / 3 / 4-day OD promises by weekday
- `trailer_geometry.csv` — 53' water / hard / plan cube: 4,060 / 3,248 / 2,639 ft³
- `trailer_cost.csv` — scheduled, expedited, and TONU cost card
- `handling_policy.csv` — touch costs and dispatch thresholds
- `PUBLIC_BENCHMARKS.md` — public sources, inference, and limitations for the
  network parameters, including the transit-promise derivation
- `AGENTS.md` — required synchronization workflow for `pro` and every
  `pro_external` mirror

## Scenario forecasts

Eight scenarios, two replicates each. Each forecast is 30 days, indexed `day` = 0 … 29. There is no calendar date.

`scenarios/<scenario_id>/replicate_0{1,2}/od_volume.csv` replaces the root `od_volume.csv`. Columns: `destination_code, average_cube_ft3, origin_code, packages, day, shipper_name, shipper_id`. `day` is the day index. The root file still labels the same idea `service_date`; the notebooks turn that label into day 0 at its first row.

Each replicate folder contains only that `od_volume.csv`. Hourly injection stays the root `injection_by_hour.csv`.

`scenarios/all_scenarios_od.csv` stacks every scenario and adds `scenario_id` and `replicate`.

Use one replicate per run. `replicate_01` and `replicate_02` are two draws of the same assumptions; adding them doubles demand.

- `S00_public_demographic_baseline`
- `S01_holiday_ecommerce_peak`
- `S02_sunbelt_growth`
- `S03_northeast_urban_concentration`
- `S04_southern_merchant_relocation`
- `S05_helene_like_weather_shock`
- `S06_ohio_pa_supply_expansion`
- `S07_cross_region_fulfillment`

Example: `scenarios/S04_southern_merchant_relocation/replicate_01/od_volume.csv`.

## Documentation

[`docs/OD_SCENARIOS_METHODOLOGY.md`](docs/OD_SCENARIOS_METHODOLOGY.md) is the generative model: which figures are public data, and which are assumptions. The other files in `docs/` are the covariates, summary tables, validation, and `generate_scenarios.py`.

[`PUBLIC_BENCHMARKS.md`](PUBLIC_BENCHMARKS.md) documents the operating
parameters separately. The 2 / 3 / 4-day promise is a public-bounded modeling
assumption, not an observed carrier OD table: it combines published ground
service ranges with the Pro network's path tiers and the one-day correction
supported by the comparison runs.

## Schema

- Site roles are `Sort Center` and `Delivery Station`. Codes stay short (`BOSC`); names are plain (`Boston Sort Center`).
- Package size is `average_cube_ft3` on each OD-day row.
