# Demo public-derived parameter summary

Parameters loaded by `ontrac-api/demo_network/model_inputs`. Every operational
assumption summarized below is either a published third-party observation or a
transparent calculation from one. Customer data and the old demo constants are
not used for these parameters.

## Trailer cost

All 46 demo lanes have blank
`scheduled_cost`, `adhoc_cost`, and `cancel_cost` in `lane_matrix.csv`. The
engine therefore prices each trailer from a new public-derived
`linehaul_rates.csv` card:

```
scheduled $ = 2.42 × loaded miles
adhoc     $ = 3.50 × loaded miles
cancel    $ = 225 flat
```

A 100-mile scheduled trailer is $242. Linehaul per package is that trailer
dollar amount divided by the packages on the trailer. Public-derived touch
cost is separate: $0.18 per sort touch and $0.06 per cross-dock. There is no
small / carton / non-conveyable split.

Derivation:

- Scheduled: DAT's September 2025 national dry-van contract average,
  **$2.42/mi including fuel**, based on RateView invoice data. DAT states this
  benchmark covers hauls of 250 miles or more, so applying it to shorter demo
  lanes is an explicit extrapolation.
- Adhoc: midpoint (**$3.50/mi**) of the published **$3.00–$4.00/mi** solo
  53-foot dry-van expedited range.
- Cancel: midpoint (**$225**) of the published **$150–$300** standard dry-van
  Truck Ordered Not Used (TONU) range.

Sources:

- [DAT September 2025 dry-van rates](https://www.dat.com/company/news-events/news-releases/dat-spot-rates-rose-despite-softer-september-volumes)
- [Public 53-foot dry-van expedited range](https://otrucking.com/resources/guides/expedited-freight-explained/)
- [Public TONU range](https://www.atsinc.com/blog/truck-order-not-used-tonu-charge-explained)

These are national market planning benchmarks, not quotes for the fictional
lanes. The formulas have no fixed scheduled/adhoc fee because the DAT and
expedited benchmarks are all-in per-mile rates. `lane_defaults.csv` still
holds legacy mileage bands, but the current engine does not price from them.

## Transit promise

The demo uses a static **2 / 3 / 4 calendar-day** OD promise:

| Baseline path | Promise |
|---|---:|
| 1 hop | 2 days |
| 2–3 hops | 3 days |
| 4–5 hops | 4 days |

This is a public-bounded modeling assumption, not a copied carrier service
map or an observed parcel dataset. It is inferred as follows:

1. Public standard-ground products span one to five business days. FedEx
   Ground and UPS Ground both publish 1–5 business days, while USPS Ground
   Advantage publishes 2–5 days. UPS also states that 85% of its Ground
   packages arrive in three days or less.
2. OnTrac markets a faster 1–3 day network and 97–98%+ average on-time
   performance, but its terms explicitly say that it does not guarantee
   delivery by a specific day or time and that estimates vary by origin and
   destination. Its public time-in-transit map includes one through six days.
   Those claims bound a regional parcel network; they do not provide this
   fictional network's OD-level observations.
3. The previous static 1 / 2 / 3-day table produced only 67.7% on-time for
   the ALNS plan and 78.4% for the MILP plan. Its one-day tier represented
   45.5% of forecast volume but left only 24–33 hours after the modeled
   evening injection, versus 30.5 and 37.4 average transit hours in those
   runs. A comparison with the calibrated local network also found roughly
   1.5 more promise days at similar mileage.
4. Adding one day to every existing path tier is the smallest transparent
   correction: 1-hop 1→2, 2–3-hop 2→3, and 4–5-hop 3→4. The resulting
   volume-weighted promise is 2.62 days; 92.8% of volume remains promised
   within three days, while the mean stays about half a day faster than the
   calibrated local network at similar mileage.

Sources:

- [FedEx Ground: 1–5 business days, distance-dependent](https://www.fedex.com/en-us/shipping/ground.html)
- [UPS domestic services: Ground in 1–5 business days; 85% within three days](https://www.ups.com/us/en/support/shipping-support/shipping-services/domestic)
- [USPS Ground Advantage: expected delivery in 2–5 days](https://www.usps.com/ship/ground-advantage.htm)
- [OnTrac residential service: public transit map and reported on-time performance](https://www.ontrac.com/residential-e-commerce-delivery/)
- [OnTrac additional terms: no specific-day guarantee](https://www.ontrac.com/terms-conditions-additional/)

Carrier pages mix business-day and seven-day products. The demo counts
calendar days because its modeled pickup, sort, linehaul, and delivery flow
runs seven days; the values must not be presented as literal UPS, FedEx,
USPS, or OnTrac commitments. One-day service is intentionally not encoded in
the static table. It should only be reintroduced as a cutoff-aware premium
tier for direct short-haul ODs that demonstrate the target tail performance.
The next calibration check is a same-plan A/B run with lateness percentiles;
the static standard should reach at least 95% on-time before any lane is
tightened.

## Parameter table

| Parameter | Demo value | Source |
|---|---|---|
| Trailer water cube | 4,060 ft³ | Public. [XTRA Lease 53' swing-door van](https://cdn.xtralease.com/siteresources/docs/default-source/trailer-types/dry-van/plate_53_sr_swing.pdf?sfvrsn=e04f9bef_17) |
| Hard ceiling | 3,248 ft³ (80% of water), 8,456 packages | Public packing band, 70–85% good. ⌊3248 / 0.384080⌋ |
| Planning fill | 2,639 ft³ (65% of water) | Midpoint of the published 60–70% mixed dry-freight band. Scheduled `capacity_cube` |
| Same-slot extra trailer | 1,583.4 ft³, 4,123 packages | Public 60% utilization floor × plan cube. ⌈1583.4 / 0.384080⌉ |
| Package cube | OD-day distribution; threshold mean 0.384080 ft³ | Public. Amazon Last Mile 2021 evaluation set, 20 quantile bins |
| Package representation | One generic average-cube parcel | No small / carton / non-conveyable columns or rates |
| Scheduled trailer $ | 2.42 × miles | Public-derived. DAT dry-van contract average including fuel |
| Adhoc trailer $ | 3.50 × miles | Public-derived. Midpoint of $3–4/mi expedited 53' dry-van range |
| Cancel slot $ | $225 flat | Public-derived. Midpoint of $150–300 dry-van TONU range |
| Sort rate | Delivery station 4,000–6,000/hour; sort center 9,000–15,000/hour | Public equipment/carrier points, volume-tiered |
| Dock doors | Delivery station 12–22 total; sort center 32–68 total; 45% in / 55% out | Public FedEx facility scales; directional split is explicit modeling |
| Sort window | Sort center 06:00–22:00; delivery station 10:00–22:00 | Public day/evening tours, not overnight |
| Injection | 61% in 17:00–20:59; peak 18% at 18:00 | Public cutoff/shift schedule estimate |
| OD transit promise | 2 / 3 / 4 calendar days for 1 / 2–3 / 4–5 hops | Public-bounded assumption; carrier ground ranges plus a one-day correction to the underperforming former tiers |
| Sort touch | $0.18/package | $49.70 compensation/hour ÷ 280 packages/employee-hour |
| Cross-dock touch | $0.06/package | $10 basic pallet midpoint ÷ ~174 average-cube packages |
| Dispatch and early-departure floor | 0.60 of planning cube at every distance | Lower bound of public 60–70% mixed dry-freight utilization band |

Customer engine defaults stay 3,960 / 3,400 / 2,772 ft³. A demo run stamps
4,060 / 3,248 / 2,639 from `trailer_geometry.csv`. Networks without that file
keep the customer cubes.

## Public inputs already on the demo

Package cube bins are route-average cube from 724,890 packages in Amazon's
2021 Last Mile Routing Research Challenge. The 20-bin mean is 0.386381 ft³
and the bins span 0.288540–0.521683 ft³. Thresholds use the full pro
forecast's volume-weighted mean, 0.384080 ft³. The running demo's smaller OD
subset happens to average 0.384014 ft³; it does not redefine the documented
thresholds.

- [AWS open data](https://registry.opendata.aws/amazon-last-mile-challenges/)
- [Transportation Science](https://pubsonline.informs.org/doi/10.1287/trsc.2022.1173)

Hard fill uses the public 70–85% "good" cube-utilization band, not
3,400/3,960. Planning fill uses the midpoint of the 60–70% mixed-freight
average. Dispatch and early departures use 60%, the lower bound of
that public operating band.

- [Truck cube utilization bands](https://calculator.academy/truck-load-cube-utilization-calculator/)
- [APQC trailer/container utilization, median 81.5%](https://www.apqc.org/what-we-do/benchmarking/open-standards-benchmarking/measures/full-trailer-load-or-full-container)

## Operations sources

- Sort rates: [Equinox TD sorter, 6,000/hour](https://equinoxmhe.com/sorters/td-sorter/),
  [ICONVEY, 9,000–11,000/hour](https://www.iconveytech.com/products/sortation-conveyor/cross-belt-sorter/),
  [Körber, 11,700–13,350/hour](https://koerber-supplychain.com/fileadmin/koerbersupplychain/Homepage/Downloads_NEU/Parcel_Logistics/Koerber_VarioSort_Parcel_datasheet.pdf),
  and [FedEx regional centers, 12,000–15,000/hour](https://www.supplychaindive.com/news/FedEx-automated-sort-center-surcharge/592473/).
- Dock scale: public FedEx Ground listings at
  [13 doors](https://images4.loopnet.com/d2/vf1okk0YmGl0SvNXErCpGLAIeZq6xI432gNTScqrw0M/document.pdf),
  [97 doors](https://www.realtymogul.com/investment-opportunity/3353875), and
  [101 doors](https://www.jll.com/en-us/newsroom/jll-arranges-sale-of-fedex-ground-distribution-facility).
- Sort windows: USPS [Tour 2 is 6:00–14:30](https://news.usps.com/2018/09/14/tour-and-duty/)
  and [Tour 3 is 14:00–22:30](https://www.indeed.com/cmp/United-States-Postal-Service/faq/what-are-the-starting-times-for-the-3-shifts-in-the-processing-plant);
  combined day+evening tours, excluding overnight Tour 1, give sort centers
  06:00–22:00. Delivery stations use the published UPS
  [Day 10:30–16:30 plus Twilight 17:00–22:00](https://www.jobs-ups.com/us/en/warehouse-workers)
  envelope, hour-floored to 10:00–22:00.
- Injection: [UPS scheduled-pickup cutoff](https://www.ups.com/us/en/business-solutions/pickup-dropoff-options/ups-smart-pickup)
  plus the UPS twilight shift above. Carriers do not publish an empirical
  nationwide hourly injection histogram, so this is a disclosed schedule-based
  estimate.

## Touch-cost derivation

- Labor: [BLS transportation and warehousing total compensation](https://data.bls.gov/timeseries/CMU2014300000000D)
  was $49.70/hour in 2025 Q4.
- Sort productivity: the [USPS OIG Small Package Sorting System audit](https://www.uspsoig.gov/sites/default/files/reports/2023-01/20-052-R20.pdf)
  reports about 280 packages per employee workhour: 49.70 / 280 = $0.1775,
  rounded to $0.18.
- Cross-dock: [basic public cross-dock pricing](https://continental-tds.com/insights/posts/cross-docking-cost-guide-2026.html)
  is $5–$15/pallet; midpoint $10. A [48×40 pallet loaded to 60 inches](https://www.repackify.com/blog/standard-pallet-sizes-and-dimensions)
  is about 66.7 ft³, or ~174 demo-average packages. $10 / 174 rounds to $0.06.
