# OD Scenarios — Methodology, Validation & Public Sources

> Single reference document for the existing eight scenario OD files. **No OD data is changed by this document.**

## 1. Scope and simulator time semantics

- **Network:** 34 existing facilities; **8 origins**, **28 destinations**, and **222 allowed OD pairs** from `pro_external/od_routes.xlsx`. Only facilities already present in `pro_external/sites.csv` are permitted.
- **Horizon:** 30 ordered simulation steps, **Day 1 … Day 30**, not calendar dates. The simulator should index consecutive OD snapshots by sequence. **Do not use literal dates, calendar parsing, timestamps, weekdays, or date-dependent routing to identify a simulation day.**
- **Package volume:** `volume` is the count of packages injected for one origin–destination pair on one simulation day; each physical package is counted once, not once per route leg.
- **Data schema:** existing OD files contain `origin`, `dest`, `volume`, `small`, `carton`, `irreg` (and some archived copies may still have a `date` column). In the date-free simulator version, day identity must come from the file/day grouping or sequence used by the simulator; this document does not request adding a date column back.
- **This is a demand-generation model, not a routing or capacity-feasibility guarantee.** Each OD is on an allowed path. Whether all parcels move on time depends on the simulator’s vehicles, lanes, processing and departure constraints.

## 2. Scenario overview

30-simulation-day totals below are calculated from the eight `od_volume.csv` files in the supplied scenario archive. Differences are against **S00**, the independently generated public-data baseline.

| ID | Scenario | Total packages (30 days) | vs S00 | National multiplier input | OD TV distance vs S00 |
|---|---|---:|---:|---:|---:|
| `S00_public_demographic_baseline` | Public-data baseline | 3,844,759 | +0.0% | 1.00× | 0.000 |
| `S01_holiday_ecommerce_peak` | E-commerce / holiday-like peak | 5,249,766 | +36.5% | 1.25× | 0.144 |
| `S02_sunbelt_growth` | Sunbelt growth | 4,297,356 | +11.8% | 1.08× | 0.141 |
| `S03_northeast_urban_concentration` | Northeast urban concentration | 3,972,328 | +3.3% | 1.03× | 0.178 |
| `S04_southern_merchant_relocation` | Southern merchant relocation | 4,005,778 | +4.2% | 1.02× | 0.277 |
| `S05_helene_like_weather_shock` | Southeast weather-like shock | 3,682,151 | -4.2% | 1.00× | 0.040 |
| `S06_ohio_pa_supply_expansion` | Ohio / Pennsylvania supply expansion | 3,896,173 | +1.3% | 1.00× | 0.200 |
| `S07_cross_region_fulfillment` | Cross-region fulfillment | 3,813,071 | -0.8% | 0.99× | 0.145 |

**Interpretation:** The “national multiplier input” is one parameter used in the construction, **not** a promise of an equal final network-wide percentage change. Regional redistribution, scenario-specific intensity and daily patterns also affect the realized totals. Total Variation (TV) summarizes the difference in OD share distributions: `TV = 0.5 × Σ_OD |p_s(OD) − p_S00(OD)|`.

## 3. How public data is converted into OD demand

**Observed inputs** and **analyst assumptions** are deliberately separated:

1. **Destination market exposure:** attach each delivery facility to a geographic catchment, using observed **2020 Census urban-area population**, with an **assumed division** for cities served by multiple existing facilities. The assigned catchment share is a modeling choice, not an official observed station market share.
2. **Origin-side supply:** use the **2022 County Business Patterns** state establishment footprint as a rough proxy for merchandise/merchant origination. Existing origin location and modeled fulfillment specializations determine how state-level establishments are allocated to the actual source facilities. Total establishments are **not** parcel-producing establishments specifically.
3. **Geographic affinity:** use existing facility coordinates and a modeled distance-friction function to encourage plausible closer OD movement, subject to the **222 supported OD pairs**. Both distance sensitivity and other origin–destination affinity terms are assumptions.
4. **Demand scale:** anchor total daily packages to an approximately **130,000-packages-per-day synthetic network scale**. This is a scale parameter, **not** an observed market share or a copy of original OD proportions. Public population/business data determine relative origins and destinations instead of fitting the supplied original forecast cell by cell.
5. **Scenario modification:** adjust the publicly informed population/business/e-commerce/geographic weights by scenario-specific growth, concentration, relocation, shock or distance-friction factors. These factors represent counterfactual **stress tests**, not directly observed parcel elasticities.
6. **Normalize and allocate integer volume:** form positive weights only for permitted pairs, normalize their sum, apply each scenario/day total, and round to integer package counts while preserving the target total. Do not allocate a nonzero amount to an unsupported facility or OD.

A conceptual representation of the flow construction (not a claim that the unavailable implementation uses this exact parameterization) is:

```text
destination_weight[j] = urban_population[j] × assumed_catchment_share[j]
origin_weight[i]      = CBP_business_exposure[i] × assumed_origin_modifier[i]
raw_weight[i,j]       = origin_weight[i] × destination_weight[j]
                        × distance_affinity(i,j) × scenario_modifier(i,j)
                        × allowed_route(i,j)
od_share[i,j]         = raw_weight[i,j] / sum_over_allowed_pairs(raw_weight)
packages[i,j,day]    = integer_allocation(day_total × od_share[i,j,day])
```

`allowed_route(i,j)` is 1 only when the OD is explicitly supported by the existing network route table; otherwise 0. Since the precise code and all parameter values from the screenshot’s `docs/` directory were not provided as readable files, this section describes the evidenced design and **does not pretend to reproduce undisclosed coefficients**.

## 4. Scenario definitions and assumptions

| Scenario | Public evidence / driver | Modeled intervention (assumption) |
|---|---|---|
| **S00** Public baseline | Census 2020 urban population; 2022 CBP establishment counts; 2024–2025 state population | Baseline catchment allocation, origin exposure, OD distance friction, synthetic total package scale |
| **S01** E-commerce / peak | Census/FRED quarterly e-commerce share (2025 Q3 15.8%, Q4 18.3%) | Intensify package demand and retailer-origin concentration during a **relative simulation-day peak window**; 1.25× national multiplier input |
| **S02** Sunbelt growth | 2024–2025 state population changes | Multiyear-equivalent growth sensitivity and Southeast OD reallocation; 1.08× national multiplier input |
| **S03** Northeast urban concentration | Census city/urban populations and CBP in NY/NJ/MA/MD | Concentrate destinations in dense Northeast markets and increase selected merchant-origination weights; 1.03× input |
| **S04** Southern merchant relocation | 2022 CBP establishment exposure and existing site geography | Reassign a share of origination to existing Southern sources **without creating new facilities**; 1.02× input |
| **S05** Helene-like weather shock | NOAA historical Hurricane Helene affected geography (GA/NC and surrounding Southeast) | Hypothetical Southeast demand/injection reductions and recovery during a **relative simulation-day shock window**; input multiplier 1.00×, realized total lower |
| **S06** Ohio/PA supply expansion | Ohio/Pennsylvania CBP establishment exposure and urban populations | Increase production weighting at existing OH/PA origins and favor closer destinations; input multiplier 1.00× |
| **S07** Cross-region fulfillment | Geographic distances and state CBP business footprint | Reduce distance friction and diversify longer-haul OD allocation **on routes that already exist**; 0.99× input |

**Important:** “holiday” and “Helene-like” label **scenario mechanisms**, not a claim that the simulated days correspond to a particular calendar month, holiday or storm date. An event is a numbered window within a run, not a real-world timestamp.

## 5. Network and data validation

Checks performed on the eight supplied scenario files (the versions available in this conversation):

- **Facility membership:** all origin and destination codes belong to the 34 facilities in the original `sites.csv`.
- **OD feasibility:** all nonzero routes and OD pairs are in the original route table (222 allowed OD pairs). **0** scenario rows reference a missing facility or unsupported route.
- **Scenario coverage:** each scenario has **8 origins**, **28 destinations**, **222 unique supported OD pairs** over **30 ordered daily snapshots**.
- **Volume accounting:** the sum of the scenario CSV `volume` column equals the 30-day totals in §2; each `small + carton + irreg` category sum also equals `volume` in these copies (all are carton).
- **Sparse daily rows:** a zero-volume OD may be omitted for a given day. Do not confuse an omitted row with an invalid OD; interpret it as zero if supported by the simulator interface.
- **Capacity is separate:** route existence does **not** establish that lane capacities, sort-hour limits, vehicle schedules or daily service levels are satisfied.
- **Implementation note:** the supplied archive retained a calendar-date column, while the requested final simulator representation is **date-free**. Do not use that archived field as a time or routing key; use the simulator’s ordinal day grouping. No OD files were edited in this consolidation.

## 6. Public source references and limitations

| Source | Public measure and use | Limitation |
|---|---|---|
| [US DOT / Census urban-rural data](https://www.transportation.gov/grants/infra-urban-and-rural-areas) | Census 2020 urban-area populations; model destination market proxies | Urban-area population ≠ delivery station catchment |
| [FRED / Census Population Estimates](https://fred.stlouisfed.org/release/tables?eid=259194&rid=118) | State populations and 2024→2025 changes; regional growth inputs | State change does not give individual station parcel growth |
| [2022 Census County Business Patterns — StatsAmerica summary](https://www.statsamerica.org/sip/rank_list.aspx?item_in=00&rank_label=cbp1_a) | Establishment counts by state; origin exposure proxy | All establishments are not warehouses, retailers or parcel shippers |
| [FRED e-commerce share series (ECOMPCTNSA)](https://fred.stlouisfed.org/series/ECOMPCTNSA/) | 2025 quarterly e-commerce share used for peak scenario | Sales share ≠ number of shipped packages; conversion is assumed |
| [NOAA WPC — Hurricane Helene rainfall (2024)](https://www.wpc.ncep.noaa.gov/tropical/rain/helene2024.html) | Historical affected-region geography for a hypothetical shock | Not a prediction of weather on any simulation day |
| [BTS Freight Analysis Framework](https://www.bts.gov/faf) | Freight corridor context **reference only** | **Not used numerically**; FAF tonne/value OD cannot be equated to parcel OD |

## 7. Caveats for downstream evaluation

- These outputs are **synthetic, public-data-informed scenario forecasts**, **not measured carrier-level OD counts**. Regional shifts, sensitivities, catchment splits, merchant reallocations and timing of shocks are assumptions.
- A scenario may have a valid OD route but still trigger large backlogs or missed departures. Test service, cost, lane utilization and queueing in the simulator separately.
- The data were designed to generate meaningful differences in geographic flows, not to reproduce the original OD forecast distribution. The external baseline scale is retained for comparable network-size testing.
- **No absolute dates in simulation logic.** Read each run as Day 1 through Day 30; retain source-data publication years and historical event dates only as bibliographic context.
