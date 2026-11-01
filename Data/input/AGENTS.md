# Pro / pro_external synchronization

`pro/` is the editable source schema. `../pro_external/` and
`~/Minerva stuff/Echo-capstone/Data/input/` are external-schema mirrors.

- Never change only one side. A change that starts in `pro/` must be rebuilt
  into every external mirror. A change requested against `pro_external/` must
  first be translated to the corresponding `pro/` source, then regenerated.
- Run `python3 ../build_pro_external.py` after every shared network-input or
  provenance change. The builder updates the sibling external release and the
  known Echo-capstone mirror when it exists.
- Shared generated files are facilities/sites, forecast/OD volume, sort rates,
  injection profile, OD routes, transit promises, trailer geometry, rates,
  handling policy, `PUBLIC_BENCHMARKS.md`, and this instruction.
- External-only scenario forecasts and their `docs/` have no internal
  counterpart; preserve them. The two external `README.md` files intentionally
  differ because the capstone copy documents scenarios.
- If the change affects the API demo's calibrated subset, update
  `ontrac-api/demo_network/model_inputs/` and its vendored provenance too.
- A local demo run uses this pro network, not the engine's built-in customer
  defaults (water cube 3960, plan cube 2772, hard ceiling 3400, sort touch
  40 cents). The run must apply `trailer_geometry.csv` (water 4060, plan cube
  2639, hard cube 3248), `policy_overrides.csv` (sort touch 18 cents,
  crossdock 6 cents, dispatch fill 0.60), and package cube 0.384 ft³.
  `transit_promise.csv` must contain every pair in `transit_matrix.xlsx`
  (external `lane_transit.xlsx`): 238 OD pairs at 2, 3, or 4 days. Do not
  start a demo from a promise table that drops pairs.
- Keep public observations, inference steps, caveats, and source links together
  in `PUBLIC_BENCHMARKS.md`. Do not label an inferred value as observed.
- Before finishing, compare all shared mirror files byte-for-byte and run the
  smallest relevant bundle/data validation.
