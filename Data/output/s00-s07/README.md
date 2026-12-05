# S00–S07 export

One folder per scenario. Inside each:

- baseline/ — the studio experiment (S00 public demographic baseline through S07 cross region fulfillment). results/ is that run. headline.json is cost and on-time.
- milp/ — lane design that was simulated, plus that experiment's final results.
  - lane_design/physical_lanes.csv — base network plus connected lanes, minus offline lanes
  - lane_design/connected_lanes.csv, offline_lanes.csv
  - lane_design/solver/ — the MILP solver files (v1_lane_design_routes.csv, full_network_lane_plan.csv, meta.json, ablation.csv)
- greedy/ — latest completed greedy search. 512 evaluations plus the search baseline (iter_000). iterations.csv is one row per evaluation. final/ is the accepted best.
- alns/ — latest completed ALNS search. The cap was 512. These runs finished earlier, when the search completed. Counts are in run.json.

Shared files for greedy and alns:
- iterations.csv — objective, cost, on-time, trailers, lane counts
- evaluations.jsonl — the same rows plus the full lane-design diff
- iterations/iter_NNN/lane_design/ — od_paths.csv, lane_overrides.csv, physical_lanes.csv
- iterations/iter_NNN/results/ — engine_summary.json, network_summary.json, lane_summary.parquet, path_summary.parquet
- final/ — the accepted best design and its results

A few ALNS evaluations reused an iteration number, so the later sim overwrote the folder. The earlier one is kept as iter_NNN__1 with its diff and scorecard. evaluations.jsonl has every evaluation.

index.csv compares the final cost and on-time rate across baseline, MILP, greedy, and ALNS.
