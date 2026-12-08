# Echo's capstone: learning-guided search for parcel network design

Huihan (Echo) Huang · Computational Science, Minerva University · progress as of December 2026

This repository holds the model, data, and analysis behind my capstone write-up. The project studies lane design on a 34-site East Coast parcel network: when the origin destination (OD) demand forecast changes, which transportation lanes should run, how should packages be routed over them, and how many trailers does each lane need?

The work has two phases.

- **Phase 1 (complete, this repository).** Build a lane design model from public data, validate it, and compare three classical optimizers on eight demand scenarios: a mixed integer linear program (MILP), a greedy lane-addition heuristic, and an adaptive large neighborhood search (ALNS). Then study how the two heuristics search, and whether parts of the network stay fixed while they do.
- **Phase 2 (Spring 2027, not in the repository yet).** Test whether two learning-guided methods from vehicle routing, Learning to Segment and Learning to Delegate, reach the same design quality in less time and with fewer simulations.

## How the repository maps to the write-up

| Write-up section | What it covers | Where it is in this repository |
|---|---|---|
| 3.2, V1 business rules and parameters | Dispatch rules, trailer geometry, cost rates, facility envelopes, all from public sources | [`Data/input/`](Data/input/), [`Data/input/PUBLIC_BENCHMARKS.md`](Data/input/PUBLIC_BENCHMARKS.md) |
| 3.3 to 3.6, design MILP and dispatch simulator | Lane-level MILP with column generation, deterministic dispatch simulator, simulation feedback | [`codebook/v1_lane_design.ipynb`](codebook/v1_lane_design.ipynb) |
| Appendix A, event-level formulation | The same rules written as one MILP over a 15-minute grid; the reference the design MILP must reproduce | [`codebook/v1_event_level_milp.ipynb`](codebook/v1_event_level_milp.ipynb) |
| 4.1, OD scenarios | Eight 30-day demand forecasts built from Census and County Business Patterns data | [`Data/input/scenarios/`](Data/input/scenarios/), [`Data/input/docs/OD_SCENARIOS_METHODOLOGY.md`](Data/input/docs/OD_SCENARIOS_METHODOLOGY.md) |
| 5.1, validation | Design MILP plus simulator against the event-level optimum; full-network ablation | [`codebook/v1_lane_design.ipynb`](codebook/v1_lane_design.ipynb), [`Data/output/milp output/`](Data/output/milp%20output/) |
| 5.2 to 5.4, cost, service, convergence, final lane sets | Baseline, MILP, greedy and ALNS designs scored in the same simulation engine | [`codebook/data viz/01_search_history.ipynb`](codebook/data%20viz/01_search_history.ipynb), reading [`Data/output/s00-s07/`](Data/output/s00-s07/) |
| 5.3 and 5.5, search behavior, stable lanes and blocks | Candidate turnover, lane volatility, stable blocks, block agreement across methods | [`codebook/data viz/02_stable_lanes_and_subnetworks.ipynb`](codebook/data%20viz/02_stable_lanes_and_subnetworks.ipynb), tables in [`analysis_outputs/`](codebook/data%20viz/analysis_outputs/) |
| 6, discussion and open data issues | Interpretation and limits of the findings below | Notebook markdown cells, and the audits in `analysis_outputs/` |
| 7, phase 2 plan | Learning-guided experiments | Not yet in the repository |

The figures in this README are exported from the two notebooks in `codebook/data viz/` and saved in [`docs/figures/`](docs/figures/). The committed notebooks have their outputs cleared, so run them to regenerate the plots.

## The pipeline

```mermaid
flowchart LR
    A["Data/input<br/>forecast and network parameters"] --> B["v1_lane_design.ipynb<br/>design MILP and dispatch simulator"]
    B --> C["Data/output/milp output<br/>one MILP lane design per scenario"]
    C --> D["Global simulation engine<br/>baseline, MILP, greedy, ALNS"]
    A --> D
    D --> E["Data/output/s00-s07<br/>scored designs and search logs"]
    E --> F["data viz notebooks<br/>01 search history, 02 stable lanes"]
    F --> G["analysis_outputs<br/>tables behind the findings"]
```

The OD forecast is the only input that changes between scenarios. Sites, sort rates, injection profiles, routes, transit times, trailer geometry, costs, and handling policy stay fixed. The MILP designs come from the notebook in this repository. The greedy and ALNS searches are the carrier's production heuristics, run in the global simulation engine, which also scores every final design, including the MILP's. Each heuristic scores every candidate design with a full simulation of the network, and running them for the seven stress scenarios in parallel takes four to nine hours.

| Scenario | What it stresses | Packages over 30 days | Change from S00 |
|---|---|---:|---:|
| S00 | Public-data baseline | 3,844,759 | 0.0% |
| S01 | Holiday and e-commerce peak | 5,249,766 | +36.5% |
| S02 | Sunbelt growth | 4,297,356 | +11.8% |
| S03 | Northeast urban concentration | 3,972,328 | +3.3% |
| S04 | Southern merchant relocation | 4,005,778 | +4.2% |
| S05 | Southeast weather-like shock | 3,682,151 | -4.2% |
| S06 | Ohio and Pennsylvania supply expansion | 3,896,173 | +1.3% |
| S07 | Cross-region fulfillment | 3,813,071 | -0.8% |

Totals are from [`OD_SCENARIOS_METHODOLOGY.md`](Data/input/docs/OD_SCENARIOS_METHODOLOGY.md), which also reports how far each scenario's OD distribution moves from S00. Several scenarios change little in total volume but shift where packages start and end.

## Findings from phase 1

### 1. The methods trade cost against service differently

![Cost per package against on-time rate for the four designs in each scenario](docs/figures/cost_vs_ontime.png)

Each panel is one scenario. Left is cheaper and up is more punctual.

- **Greedy** has the highest on-time rate in all eight scenarios (96.0 to 99.6%) and the highest cost per package in seven.
- **ALNS** has the lowest cost per package in seven scenarios, but its on-time rate falls below the baseline network's in S00, S01, S02 and S07.
- **MILP** costs less than the baseline only in S00 and S07 when scored in the engine. In the notebook's own simulator the same kind of design was 1.9% cheaper than the baseline, so the design MILP's cost model and the engine disagree. Tracing that gap is open.

![ALNS cost saving against greedy's on-time advantage, by scenario](docs/figures/alns_saving_vs_greedy_service.png)

Against greedy, ALNS is 7.2 to 18.3% cheaper per package and 2.9 to 23.4 points less punctual. No design is best on both axes, so ranking them needs a stated service requirement. In S01 the ALNS lane set is identical to the baseline network, yet the two differ in cost and on-time rate. A design is more than its lane set; trailer counts and schedules also move the outcome.

### 2. The heuristics search in small steps

![Best objective found so far by greedy and ALNS in each scenario](docs/figures/convergence.png)

- Greedy uses all 512 iterations, improves its best objective 22 to 47 times, and its last improvement comes at iteration 431 to 508. It is still improving when the budget ends.
- ALNS stops after 346 to 421 candidates and improves 1 to 14 times. In S00, S02 and S07 its last improvement is at iteration 21.
- Greedy reaches the lower objective in all eight scenarios. The objective combines cost and service, and lower is better.

![S01: lanes changed between consecutive candidates](docs/figures/S01_proposal_changes.png)

Consecutive candidates share 96 to 99% of their lanes, and only 30 to 56% of ALNS candidates are lane sets that the same run had not evaluated before. Two candidates with the same lanes can still differ in trailers or schedules, so this shows potential redundancy, not measured waste. Since every candidate costs a full simulation, this is the effort that learning-guided search would try to direct better.

### 3. The final designs agree on a core and part of the frontier

![Jaccard similarity between final lane sets, full topology and added lanes only](docs/figures/final_lane_jaccard.png)

On the full lane sets, ALNS and the MILP are the most similar (Jaccard 0.51 to 0.71), because both keep most of the 46 baseline lanes. On added lanes alone, greedy and the MILP share 0.10 to 0.37, and any pair involving ALNS shares at most 0.13. The methods agree on the baseline and differ on which new lanes to open.

![S01: lanes shared by each combination of final designs](docs/figures/S01_shared_lanes.png)

A low Jaccard index can hide a subset relation when one set is much larger than the other. In S01, 42 lanes are in all three designs, 31 of the MILP's 36 new lanes are also in the greedy design, and greedy adds 55 lanes of its own. That suggests an approximately common structure, a shared core plus a shared group of new lanes, which each method reaches to a different extent. This breakdown has only been done for S01 so far.

### 4. Stable blocks exist, but mostly in the baseline network

![Candidate stable blocks for S01 to S07](docs/figures/block_maps.png)

A stable lane is one in the final design that appears in at least 80% of the last eight logged best designs and flips at most once. Stable lanes are grouped into blocks of three to six sites, and a block qualifies if its internal on/off pattern holds over the same window. Across S01 to S07, ALNS histories give 34 blocks (30 qualify) and greedy histories give 22 (all qualify). The counts barely move when the thresholds change. These blocks are the candidates for the "hypernodes" of Learning to Segment.

| All block lanes kept in the other method's final design | Same internal on/off pattern |
|---|---|
| ![Share of source blocks fully retained](docs/figures/blocks_retained.png) | ![Share of source blocks with identical configuration](docs/figures/blocks_same_configuration.png) |

ALNS blocks survive almost everywhere: greedy keeps all lanes of 34 of 34, and the MILP keeps 30 of 34 (25 with the same configuration). Greedy blocks almost never survive: ALNS keeps 0 of 22 and the MILP 1 of 22. The ALNS blocks are made of baseline lanes that every method keeps, so this agreement does not yet show that the blocks are optimal. They may simply be parts of the network the search rarely touched. Telling those two apart is the first experiment of phase 2.

### Open data issues

These are documented in the write-up (Section 6.3) and in the audit tables. None of them changes the final costs and on-time rates above.

- `constraint_violated` is set on 98.1% of ALNS log rows and 13.4% of greedy rows. Its meaning is not settled, so logged objectives are not yet used as training labels.
- In S01 the saved ALNS objective (8.5445) differs from a lower accepted objective in its log (8.3307).
- The design MILP and the engine rank the MILP design differently (finding 1).

## What phase 2 will test

Two research questions:

- **Practical value.** Can learned fixing and learned delegation reach the same or lower cost, at the same or higher on-time rate, as MILP, greedy and ALNS, with less wall-clock time and fewer simulations?
- **Transferability.** Learning to Segment and Learning to Delegate were shown to work on vehicle routing. Do they transfer to parcel service network design, where each evaluation is a full network simulation?

| Arm | What it does |
|---|---|
| Pure methods | MILP, greedy and ALNS as in phase 1 |
| Rule-based | Skip repeated design states; random freeze or random region of the same size; fix lanes present in most logged best designs |
| Learned fixing (Learning to Segment style) | Predict stable lanes and blocks, fix them, search the rest |
| Learned delegation (Learning to Delegate style) | Predict which region gains most from re-optimization and send the ALNS there |
| Combined | Both learned strategies together |

Each arm is measured by the time and number of simulation calls needed to reach a target cost at an on-time rate no lower than the baseline's, by the best cost reached within 1, 2 and 4 hours, and on held-out scenarios. Training labels will come from re-optimizing stable blocks and random regions of the same size, each scored in the full simulator.

## Repository layout

```
.
├── README.md                     # this file
├── HC_LO_PLAN.md                 # how the capstone applies Minerva HCs and LOs
├── docs/figures/                 # figures used in this README, exported from the data viz notebooks
├── codebook/
│   ├── v1_lane_design.ipynb      # design MILP, dispatch simulator, validation (write-up Sections 3 and 5.1)
│   ├── v1_event_level_milp.ipynb # event-level MILP, the operational specification (Appendix A)
│   └── data viz/
│       ├── 01_search_history.ipynb               # performance, convergence, final lane sets (5.2 to 5.4)
│       ├── 02_stable_lanes_and_subnetworks.ipynb # search dynamics, stable lanes and blocks (5.3, 5.5)
│       ├── export/                               # rendered HTML of the two notebooks
│       └── analysis_outputs/                     # CSV tables written by notebook 02
└── Data/
    ├── pro_external.zip          # archive of the external network release
    ├── input/                    # forecast and network parameters; schema in Data/input/README.md
    │   ├── scenarios/            # eight alternate forecasts, one od_volume.csv each
    │   └── docs/OD_SCENARIOS_METHODOLOGY.md
    └── output/                   # schema in Data/output/README.md
        ├── milp output/          # MILP lane design per scenario, from v1_lane_design.ipynb
        ├── s00-s07/              # baseline, MILP, greedy, ALNS scored in the engine, with full search logs
        └── initial comparison/   # earlier MILP and ALNS demo run, not one of the scenarios
```

`Data/output/s00-s07/` holds every evaluated candidate of every search, about 66,000 files, so a full clone takes a while.

## Running the notebooks

Requirements: Python 3 with pandas, numpy, matplotlib and scipy for the data viz notebooks, plus Pyomo, HiGHS (`highspy`) and openpyxl for the two model notebooks, which set `SOLVER_NAME = "appsi_highs"`.

- Run each notebook with its own folder as the working directory.
- The model notebooks read `Data/input/`.
- The data viz notebooks read `Data/output/s00-s07/` through a relative path. To point them elsewhere, set the environment variable `NETWORK_OPT_DATA_ROOT`.

## Data reference

- Input files, column schemas, and how a scenario file replaces the root forecast: [`Data/input/README.md`](Data/input/README.md)
- Output files from the MILP runs, the scenario export, and the earlier demo run: [`Data/output/README.md`](Data/output/README.md)
- Public sources behind every parameter: [`Data/input/PUBLIC_BENCHMARKS.md`](Data/input/PUBLIC_BENCHMARKS.md)
