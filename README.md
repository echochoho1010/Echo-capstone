# Echo capstone

Lane design for the East Coast Pro network. The OD forecast is the input that changes between runs. Sites, sort rates, injection profiles, routes, transit times, trailer geometry, trailer cost, and handling policy are network parameters.

## Folder structure

```
.
├── README.md
├── codebook/
│   ├── v1_lane_design.ipynb       # which lanes to open, and how each cohort is routed
│   └── v1_event_level_milp.ipynb  # the same dispatch rules as one MILP
└── Data/
    ├── pro_external.zip           # archive of the external network release
    ├── input/                     # forecast and network parameters
    │   ├── README.md              # file list and column schema
    │   ├── PUBLIC_BENCHMARKS.md
    │   ├── AGENTS.md
    │   ├── sites.csv
    │   ├── od_volume.csv          # current forecast
    │   ├── hourly_sort_rate.csv
    │   ├── injection_by_hour.csv
    │   ├── od_routes.xlsx
    │   ├── lane_transit.xlsx
    │   ├── trailer_geometry.csv
    │   ├── trailer_cost.csv
    │   ├── handling_policy.csv
    │   ├── scenarios.zip
    │   ├── scenarios/             # eight alternate forecasts, one od_volume.csv each
    │   └── docs/OD_SCENARIOS_METHODOLOGY.md
    └── output/
        ├── milp output/           # one lane-design run per scenario, S00–S07
        ├── initial comparison/    # earlier MILP-vs-ALNS engine run, not a scenario
        └── initial comparison.zip
```

Both notebooks load `Data/input` and expect the notebook directory as the working directory. Requirements: pandas, Pyomo, HiGHS (`highspy`), and openpyxl. The notebooks set `SOLVER_NAME = "appsi_highs"`.

## Input

Column-level schema, scenario ids, and how a scenario file replaces the root forecast are in [`Data/input/README.md`](Data/input/README.md). How the eight forecasts were built is in [`Data/input/docs/OD_SCENARIOS_METHODOLOGY.md`](Data/input/docs/OD_SCENARIOS_METHODOLOGY.md).

Each `Data/input/scenarios/<scenario_id>/` folder holds one `od_volume.csv`. That file is the forecast. It is not copied into the output folders.

| Scenario folder | What it stresses |
|---|---|
| `S00_public_demographic_baseline` | Public-data baseline |
| `S01_holiday_ecommerce_peak` | Holiday / e-commerce peak |
| `S02_sunbelt_growth` | Sunbelt growth |
| `S03_northeast_urban_concentration` | Northeast urban concentration |
| `S04_southern_merchant_relocation` | Southern merchant relocation |
| `S05_helene_like_weather_shock` | Southeast weather-like shock |
| `S06_ohio_pa_supply_expansion` | Ohio / Pennsylvania supply expansion |
| `S07_cross_region_fulfillment` | Cross-region fulfillment |

## Output — `Data/output/milp output/`

One folder per scenario, `S00` through `S07`, from `codebook/v1_lane_design.ipynb`. `index.json` at this folder's root is a JSON array of the eight `meta.json` objects below, in scenario order.

The forecast stays in `Data/input`. The chosen design's scorecard is the `design` object inside `meta.json`, so the output folders do not keep a separate OD file or a separate outcomes table.

### `meta.json`

One object. Run settings, then the chosen V1 design.

| Field | Meaning |
|---|---|
| `scenario`, `slug` | Short id (`S05`) and the input scenario folder name |
| `notebook`, `network` | Notebook that produced the run, and the network name |
| `plan_fill_frac`, `hard_fill_frac` | Plan fill (0.65) and hard cap (0.80) of water cube |
| `water_cube_cuft`, `plan_cube_cuft`, `hard_cube_cuft` | 4,060 / 2,639 / 3,248 ft³ |
| `packages_at_fill_target`, `packages_at_hard_cap` | Packages that fill a trailer at the plan cube and at the hard cap |
| `od_rows`, `daily_packages` | OD rows in the forecast used for the run, and packages that day |
| `lane_status` | Counts of lanes `kept`, `added`, and `dropped` against the baseline |
| `design` | Scorecard of the chosen V1 design. Same fields as one row of the notebook's outcome table: `demand`, `delivered by T`, `in flight at T`, `OTD`, `trailers`, `mean fill (plan)`, `dock dwell (h)`, `through pkgs`, `truck $`, `sort+xdock $`, `total $`, `max door wait`, `max sort backlog`, `open lanes`, `MILP expects delivered`, `MILP expects $` |

`delivered by T` is packages the dispatch simulator delivered before the horizon ended. `in flight at T` is the rest. `OTD` is the on-time share among packages whose promise falls inside the horizon. `MILP expects *` is what the design MILP predicted; the other fields are what the simulator did.

### `ablation.csv`

Three rows. Same demand, three ways of building the design MILP. One header row, then:

| Column | Meaning |
|---|---|
| `configuration` | `V1 design layer` (column generation and the D5 hour-by-hour sort deadline), `without column generation`, or `daily sort aggregate instead of D5` |
| `columns` | Path columns in the solved model |
| `MILP_cost` | Objective the solver reported |
| `simulated_delivered`, `simulated_cost`, `OTD` | That design after the dispatch simulator |
| `certified` | `True` when the LP bound covers the path pool |
| `seconds` | Solve time |

### `full_network_lane_plan.csv`

One row per lane that is open in the design or in the baseline.

| Column | Meaning |
|---|---|
| `lane` | `ORIGIN->DEST` |
| `status` | `kept` (open in both), `added` (design only), `dropped` (baseline only) |
| `existing` | Whether the lane is in the baseline network |
| `miles` | Lane miles |
| `design_pkgs` | Packages the design assigns to the lane |
| `baseline_pkgs` | Packages the baseline assigns to the lane |

### `v1_lane_design_routes.csv`

The routing plan, one row per injected cohort on the path the design chose. This is the file the global simulator reads.

| Column | Meaning |
|---|---|
| `cohort` | `ORIGIN-DEST-d{day}-{hour}h`, for example `ATLS-ALBY-d0-00h` |
| `origin_code`, `destination_code` | First and last stop |
| `path` | Stops joined by `-` |
| `hops` | Number of legs (`stops - 1`) |
| `packages` | Packages on that path |

## Output — `Data/output/initial comparison/`

An earlier East Coast demo run: one MILP lane design and one ALNS search, each scored by the global engine. It is not scenario `S00`, and it is not the first of the `milp output/` scenario runs. Those eight runs live under `Data/output/milp output/`.

The engine window here is 14 measured days (`2026-05-04` through `2026-05-17`) plus warmup and cooldown. These files predate the 2 / 3 / 4-day transit-promise update in `Data/input/lane_transit.xlsx`. Rerun before using their on-time rates as results for that promise.

`Data/output/initial comparison.zip` is a zip of this folder. Inside the archive the root directory is still named `comparison/`.

`milp/` and `alns/best_outputs/` each contain the same four engine files. `milp/outputs/` is the MILP plan. `alns/best_outputs/` is the accepted ALNS plan.

### `milp/plan.json`

The lane decision sent to the engine.

| Field | Meaning |
|---|---|
| `sessionId`, `sessionName`, `runId` | Engine session and run ids |
| `networkVersion` | Demo network id, label, and when it was built |
| `trailerFillCap`, `trailerMaxCap` | 0.65 plan fill and 0.80 hard cap |
| `newLanes` | Lanes turned on, `ORIGIN->DEST` |
| `offlineLanes` | Lanes turned off |
| `useExistingLanes` | Whether baseline lanes stay available |
| `note` | Short label for the plan |

### `milp/notebook_routes.csv`

Same columns as `v1_lane_design_routes.csv`: `cohort`, `origin_code`, `destination_code`, `path`, `hops`, `packages`.

### `milp/results.json`

Engine scorecard for that MILP plan.

| Field | Meaning |
|---|---|
| `runId`, `runDays` | Run id and measured days (14) |
| `runMetrics` | `slaRate`, `adhocRate`, `meanFillRate` |
| `comparison` | One object per metric. `key`, `label`, `format` (`currency`, `percent`, `number`), then `historical`, `baseline`, `optimised`, the two changes, and `canonical` |

### `alns/best.json`

The accepted ALNS search, without the full engine dump.

| Field | Meaning |
|---|---|
| `sessionId`, `sessionName`, `optimisationId` | Search ids |
| `method`, `seed`, `status` | `alns_v1`, seed, and `completed` |
| `objectiveContract` | Cost and service weights, transit target, and metric goals |
| `baselineObjective`, `baselineScorecard` | Starting plan |
| `bestIteration`, `bestObjective`, `feasible` | Accepted iterate |
| `constraintViolations` | Violations on the accepted plan |
| `plan` | Lane on/off decisions |
| `scorecard`, `savings` | Accepted plan against the baseline |
| `seedValidation` | Check that the seeded baseline matches |

### `alns/best_results.json`

Full engine payload for the accepted ALNS plan. Top-level fields include `runId`, `runDays`, `changesApplied`, `comparison` (same metric rows as `milp/results.json`), `comparisonByFacility`, `serviceCounts`, `laneModel`, `linehaul`, `odImpact`, `odOnTime`, `capacityImpact`, `trailerImpact`, `flowPaths`, and `truckFrames`.

### `alns/iterations.csv` and `alns/iterations.jsonl`

One search step per row. The csv is the flat score. The jsonl row is `iteration`, `phase`, `accepted_as_best`, `objective`, `seed`, `plan`, `move`, and `result`.

| csv column | Meaning |
|---|---|
| `iteration`, `phase` | Step number and phase (`search`) |
| `accepted_as_best` | Whether this step became the incumbent |
| `objective`, `seed` | Scalar objective and the seed in use |
| `cost_per_package`, `total_cost`, `transport_cost`, `touch_cost` | Cost |
| `on_time_rate`, `avg_transit_minutes` | Service |
| `mean_water_fill`, `trailers`, `total_miles` | Trailers |
| `adhoc_share`, `drops` | Unscheduled trailers and dropped packages |
| `engine_fulfillment_pct`, `engine_touches_per_pkg`, `engine_linehaul_per_day_usd`, `engine_touch_per_day_usd`, `engine_fill_mean_target` | Engine readings for that step |
| `move`, `plan` | Lane adds and offs applied at this step, written twice |

### Engine files in `milp/outputs/` and `alns/best_outputs/`

**`engine_summary.json`.** One flat object for the measured window: packages processed and shipped, trailers departed, fill, fulfillment and on-time rate, cost and miles, cost per package, dwell and transit, trailer role counts (`cpt`, `sweeper`, `adhoc`), cost by category, the top `materialLanes`, dock and sort pressure, per-facility rows, and `forecastSummary`.

**`network_summary.json`.** Same run with the window spelled out.

| Field | Meaning |
|---|---|
| `schema_version`, `bundle_hash`, `seed` | Schema, input bundle, seed |
| `start_date`, `warmup_days`, `measured_days`, `cooldown_days` | Calendar of the run |
| `measured_window_start_ts`, `measured_window_end_ts`, `sim_end_ts` | Measured window and simulation end |
| `packages_total`, `packages_measured`, `delivered`, `delivered_measured`, `on_time_measured`, `fulfillment_pct` | Volume and service |
| `trailers_*`, `trailers_per_day`, `adhoc_rate`, `cancel_rate` | Trailer counts. Roles are `scheduled`, `overflow`, `adhoc`, `sweeper`, `dispatched` |
| `slots_dispatched`, `slots_cancelled`, `slots_lapsed`, `slot_lapse_rate`, `holds_total` | Dock slots |
| `total_cost_cents`, `total_cost_usd`, `cost_by_category_cents`, `linehaul_cost_*`, `touch_cost_*` | Money, in cents and in dollars per day |
| `package_legs_measured`, `touches_per_pkg`, `cpp_*` | Touches and cost per package (`leg`, `linehaul`, `middle_mile`) |
| `total_miles_measured`, `avg_transit_hours`, `bypass_pct`, `fill_mean_target` | Distance, transit, bypass, fill |
| `ob_dock_util_*`, `ob_door_util_*`, `ob_load_queue_*` | Outbound dock, mean and peak |
| `routing_drops`, `side_lane_flags`, `sort_pressure_*`, `yard_depth_*` | Drops, sort pressure, yard |
| `material_lanes`, `material_lanes_total`, `estimated_rate_exposure`, `in_flight_at_end` | Lanes that carry the cost, and freight still moving at the end |

**`lane_summary.parquet`.** One row per lane per day.

| Column | Meaning |
|---|---|
| `lane`, `origin`, `dest`, `day` | Lane identity and calendar day |
| `trailers_scheduled_dispatched`, `trailers_overflow`, `trailers_adhoc`, `trailers_sweeper` | Trailers by role |
| `slots_cancelled`, `slots_lapsed`, `holds` | Slots that did not go, and holds |
| `pkgs`, `content_cube`, `mean_fill_target` | Packages, cube (ft³), fill against the plan target |
| `cost_cents` | Lane-day cost in cents |

**`path_summary.parquet`.** One row per origin–destination path.

| Column | Meaning |
|---|---|
| `origin`, `final_dest`, `path`, `legs` | Path. Stops in `path` are joined by `>` |
| `pkgs`, `cube_cuft`, `truncated` | Volume, cube, and whether the path was cut off |
| `cost_cents`, `touch_cents` | Path cost and the touch portion, in cents |
| `delivered`, `on_time` | Delivered packages and how many were on time |
| `transit_ticks`, `promise_ticks` | Travel time and the promise, in engine ticks |
