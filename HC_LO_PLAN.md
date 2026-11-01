# HC and LO Plan

**Capstone:** Optimizing Parcel Network Design Under Changing Demand: A Comparative Study of MILP, ALNS, and Neural Network Approaches
**Author:** Huihan (Echo) Huang
**Last updated:** November 2026 (Project Brief)

This document tracks how I apply HCs and LOs in my capstone. Each entry separates what I have actually done from what I plan to do, and I update it at every assignment so the two stay distinct.

Since the previous version, the project has changed direction. I dropped contingency analysis as a focus, because it conflicts with the cost objective I care about: cost minimization pushes volume toward whichever sort center is cheapest, while contingency planning requires spreading volume in case a site goes offline. The capstone is now an exploratory comparison of a mixed integer linear program (MILP), an adaptive large neighborhood search (ALNS), and several uses of a neural network on cost minimizing lane design. Entries that relied on the earlier contingency work have been rewritten around the current work. Where that earlier work still counts as evidence for an HC, I say so, but I no longer treat it as central.

**Status key.** *Applied* means there is clear evidence in the repository or the write-up. *Partial* means there is some evidence but the main application is still ahead. *Planned* means the HC or LO has not been applied yet.

## Summary

| HC / LO | Type | Status | Main evidence or plan |
|---|---|---|---|
| #descriptivestats | HC | Partial | Design scorecards; lane level distributions planned |
| #distributions | HC | Partial | Package cube bins, injection profile; scenario shape comparison planned |
| #probability | HC | Partial | Observed shares in simulation feedback; lane selection probability planned |
| #breakitdown | HC | Applied | Research question split into separately testable pieces |
| #gapanalysis | HC | Partial | Design and simulation gap closed; literature gap planned |
| #variables | HC | Applied | Design and operations boundary |
| #testability | HC | Applied | Corridor validation; falsifiable stable core hypothesis |
| #dataviz | HC | Planned | Lane maps, stability heatmap, cost and runtime plots |
| #modeling | HC | Applied | Public derived V1 model with tagged assumptions |
| #constraints | HC | Applied | Loophole repairs C8h, C14k, C18b, C3c; cost and contingency conflict |
| #algorithms | HC | Applied | Column generation, event simulator, fixed point feedback |
| #optimization | HC | Applied | Lexicographic objective, certified gap; method comparison planned |
| #complexcausality | HC | Partial | On time rate trade off; MILP and ALNS divergence planned |
| #networks | HC | Partial | Candidate lane structure; stable core analysis planned |
| #systemdynamics | HC | Partial | Rollover and design feedback loops |
| #CS156MLExplanation | Major LO | Planned | Explaining each neural network role |
| #CS156MLCode | Major LO | Planned | Reproducible training and evaluation pipeline |
| #CS166EmpiricalAnalysis | Major LO | Applied | Validation, ablation, mechanism analysis |
| #CS166Modeling | Major LO | Applied | Event level MILP, design MILP, simulator |
| #CS110CodeReadability | Major LO | Partial | README and schemas; refactoring planned |
| #qualitydeliverables | Capstone LO | Applied | Research format write-up and documented repository |
| #navigation | Capstone LO | Applied | Three result driven changes of direction |
| #outcomeanalysis | Capstone LO | Applied | Success defined as a well supported comparison |
| #curation | Capstone LO | Partial | Repository structure for inputs and scenario outputs |

Totals: 15 HCs, 5 major LOs, and the 4 Capstone LOs.

## HCs

### #descriptivestats
**Status:** Partial

**Done so far.** The scorecard I report for every design (packages delivered by the hard stop, on time rate, trailers, open lanes, total cost, dock dwell) is a set of summary statistics, and choosing them showed me how easily a network total hides where change actually happens. On the baseline routes, a single lane from the Harrisburg sort center to the New York New Jersey sort center carries 29,426 packages a day, so an average over lanes says little about a typical lane.

**Planned.** When I compare MILP and ALNS across the eight scenarios, I will report lane level quantities (fill, packages per lane, cost per package) as distributions with medians and spreads, and check whether a few heavy lanes drive any difference in total cost before I report that difference.

### #distributions
**Status:** Partial

**Done so far.** Two inputs of V1 are distributions rather than single numbers. Package cube comes from 20 quantile bins summarizing 724,890 packages in the Amazon Last Mile Routing Research Challenge, and I reduced it to a volume weighted mean only after deciding that one generic parcel is acceptable for lane design. The injection profile is a full 24 hour distribution, and its shape decides how much freight reaches each cutoff departure, which is why I kept its blocks to one hour around the 22:00 close.

**Planned.** The OD scenarios are meant to change the shape of demand, not only its scale. I will test this by comparing each scenario's OD distribution with the baseline, for example through shares by origin region and a divergence measure, so that "seven distinct stress scenarios" is a claim I can check rather than assume.

### #probability
**Status:** Partial

**Done so far.** In the simulation feedback loop, path coefficients become observed shares instead of indicators, such as the share of a cohort delivered by the hard stop. This treats the MILP's path timing as an estimate that the simulator updates, which matters when a follower remainder splits one cohort across two days.

**Planned.** A lane's selection stability is the probability that it is open among good designs, P(Y_e = 1 | good solutions), estimated across scenarios and across ALNS runs with different seeds. Where a neural network predicts whether a lane is open, I will evaluate its output as a probability and check calibration, not only accuracy, since a lane predicted open at 0.55 should be handled differently from one predicted at 0.99.

### #breakitdown
**Status:** Applied

**Done so far.** "Can a neural network optimize this network?" was too broad to answer directly, so I split it into pieces that can each succeed or fail on their own: whether the design problem can be formulated cleanly (the design MILP), whether designs can be evaluated fairly (the dispatch simulator, validated against the event level model), whether there are meaningfully different instances (eight OD forecasts), whether the two optimizers agree (MILP against ALNS), whether the network has stable structure across scenarios, and which neural network role, if any, helps. The same move split V1 itself into a design layer and an operations layer.

**Planned.** Because each remaining piece produces its own result, a negative answer for the neural network will not undermine the earlier pieces, and the comparison remains useful whatever the final piece shows.

### #gapanalysis
**Status:** Partial

**Done so far.** The most important gap I analyzed is between what the design MILP expects and what the simulator observes. Because the MILP uses aggregate approximations, it could rank two designs in the opposite order from the simulator. I listed every simplification the design layer makes, asked whether each could cause such a misranking, and added a treatment for each one. On the full network, after feedback, the MILP's expected deliveries and cost equal the simulated values exactly, which closes that gap for this data.

**Planned.** For the Background section, I will check what the learning to optimize literature already covers for network design, so that the neural network roles I test address a real gap instead of repeating existing work.

### #variables
**Status:** Applied

**Done so far.** The design and operations boundary is a #variables argument. I separated the decisions a planner makes (lane activation, cohort routing, trailers per lane day), the parameters fixed by the network (sort rates, door counts, sort windows, cost rates), and the outcomes the business rules determine (departure firing, follower trailers, sorting order, deliveries, cost). The earlier single MILP had represented determined outcomes as decision variables, which made it fragile and enormous: 251,146 variables on one corridor. Making the OD forecast the only input that changes between instances follows the same discipline.

**Planned.** I will keep this separation when comparing methods, so that ALNS and the neural network are judged on the same decision variables as the MILP.

### #testability
**Status:** Applied

**Done so far.** I framed validation of the design layer as a test that could fail. On the New York to Boston corridor, the design MILP followed by the simulator had to reproduce the event level optimum, and it did: 27,391 packages delivered by the hard stop, 92.2 percent on time, the same 34 trailers, and a total cost of $12,549.

**Planned.** The stable core hypothesis is stated so that it can be false: if the lanes chosen in good designs vary widely across scenarios and seeds, there is no stable core. Each neural network role is compared against the optimizers on stated metrics, and I treat "the neural network does not help" as a valid outcome rather than a failure of the project.

### #dataviz
**Status:** Planned

**Done so far.** My results are currently tables: the full network comparison, the ablation of design MILP configurations, and the scenario scorecards. In the earlier contingency work I paired a network diagram with a stacked bar chart so that structural change and loss decomposition were not forced into one view, and that is the habit I want to carry forward.

**Planned.** For the comparison, a map of lanes kept, added, and dropped in each scenario will show how structure changes; a lane by scenario heatmap of selection frequency will show whether a stable core exists; and a plot of cost against runtime will compare methods. I will pick each chart for the question it answers instead of using one chart type throughout.

### #modeling
**Status:** Applied

**Done so far.** V1 is a deliberately simplified model of a parcel network, and I have tried to be explicit about which simplifications matter. Every market and facility parameter is public derived, with a source and a derivation. Every interpretation the business rules leave open is tagged Assumed, and every unresolved choice is tagged Pending and collected in one section. I also documented what the model leaves out, such as night shift sorting and container level cross docking, and in which direction that biases results (it overstates sorting cost).

**Planned.** When I report comparative conclusions, I will state which of them depend on these simplifications and which do not.

### #constraints
**Status:** Applied

**Done so far.** Inspecting solutions of the event level MILP showed that a constraint stated incompletely becomes a loophole the optimizer exploits. Four repairs followed: C8h stops a lane day from being skipped to defer freight, C14k stops a cutoff departure from firing without a trailer, C18b stops freight from being held unsorted to time an overflow, and C3c makes the link between routed freight and open lanes explicit. Constraints also explain why I dropped contingency analysis: the cost objective concentrates volume at the cheapest sort center, while contingency requirements demand spare capacity elsewhere, so the two cannot both be primary.

**Planned.** Before comparing results, I will check that ALNS designs satisfy the same operating constraints as the MILP designs, so that any cost difference is not an artifact of looser rules.

### #algorithms
**Status:** Applied

**Done so far.** Several algorithms carry the design layer. Column generation prices paths from a pool of 10,044 using the duals of the relaxation and adds the most negative reduced cost paths until none price out. The dispatch simulator is an event processing algorithm on a 15 minute grid. The feedback loop is a fixed point iteration with an explicit stopping rule, because it can cycle. Testing exposed a real algorithmic weakness: naive column generation produced a design five percent more expensive than simply offering the eight shortest paths, and the strong linking inequality D3s fixed it.

**Planned.** I will describe the ALNS destroy and repair operators, and the inference procedure of each neural network role, at the same level of detail.

### #optimization
**Status:** Applied

**Done so far.** I defined precisely what is minimized and in what order. Stage 1 minimizes packages at risk, Stage 2 minimizes calibrated cost, and an optional service stage makes the price of on time delivery explicit: 88.6 percent on time at 13.8 percent above baseline cost. On one service date, the V1 design delivers 5,485 more packages than the baseline at 1.9 percent lower cost, with a certified gap of 0.44 percent over the path pool.

**Planned.** I will compare MILP, ALNS, and the neural network approaches on solution quality and runtime together, since a slightly worse design found much faster may be the better tool when many scenarios must be solved.

### #complexcausality
**Status:** Partial

**Done so far.** The V1 design delivers more packages than the baseline yet has a lower on time rate (77.0 against 79.8 percent). That outcome has more than one cause: Stage 1 rewards delivery by the hard stop rather than by the promise, and the design opens more lanes with different timing. Separating these causes required a controlled change, adding the service stage, rather than reading the result off the totals.

**Planned.** The early comparison showed MILP and ALNS reaching similar cost with different networks, ALNS favoring consolidation and high trailer fill and MILP favoring direct connections. Candidate causes include different objectives, different search spaces, and different evaluators. I will vary these one at a time instead of attributing the difference to the algorithm alone.

### #networks
**Status:** Partial

**Done so far.** The candidate lane set is built from network structure: direct lanes for high volume OD pairs, sort center to sort center lanes up to 450 miles, and lanes from each delivery station's two nearest sort centers. The V1 design opens 69 lanes against the baseline's 46, which shows a trade between consolidation and direct connectivity.

**Planned.** The stable core hypothesis is a networks question: whether a backbone of lanes persists in good designs across scenarios while a frontier changes. I will relate each lane's stability to its structural position, for example whether it joins two sort centers or feeds a delivery station, to see whether stability is explained by where a lane sits.

### #systemdynamics
**Status:** Partial

**Done so far.** Two feedback loops shape the results. Within operations, a remainder below the follower threshold rolls to the next day, so one day's loading changes the next day's dock. Between the layers, the simulator's observations update the MILP's coefficients, which change the design, which changes the observations; I treat this as a fixed point search that can cycle and stop it when a design repeats or after three rounds.

**Planned.** My earlier plan to study cascading failures was dropped with contingency analysis. Instead, I plan to examine whether rollover accumulates over a multiday horizon under peak scenarios such as the holiday ecommerce peak (S01).

## Major LOs

### #CS156MLExplanation
**Status:** Planned

**Done so far.** No model exists yet. Part of the groundwork does: every MILP run saves which lanes are kept, added, or dropped against the baseline, which can serve as labels.

**Planned.** For each neural network role, I will explain mathematically what the model predicts and why that target suits the problem, for example why predicting a lane's stability may be easier than predicting a full configuration. I will also explain with figures which features drive its predictions, so the comparison stays interpretable even if the model underperforms the optimizers.

### #CS156MLCode
**Status:** Planned

**Done so far.** This is still the LO with the least evidence, and I would rather say so than stretch a connection. The only preparation is that scenario outputs follow a consistent schema (a metadata file and a lane plan per scenario) that a training pipeline can read.

**Planned.** The bar is not a notebook that reproduces a result once. It is a pipeline for data generation, training, and evaluation, with fixed seeds and documentation, that a colleague could rerun on a different network without my help.

### #CS166EmpiricalAnalysis
**Status:** Applied

**Done so far.** Validation against the event level model, an ablation of three design MILP configurations, and a mechanism analysis on the full network all test claims against results. Removing one mechanism at a time showed that column generation matters (it lowers cost from $102,325 to $101,668) while the deadline based sorting constraint does not bind on this data. The earlier contingency work taught me the same lesson from the other side: the numbers corrected a misleading picture.

**Planned.** Compare MILP and ALNS on all eight scenarios with multiple ALNS seeds, and rerun the initial comparison, whose on time rates predate the transit promise update and cannot yet be used as results.

### #CS166Modeling
**Status:** Applied

**Done so far.** In the previous version I wrote that the MIP half of this LO was still ahead. It is now done. I built an event level MILP over a time expanded state network (constraints C1 to C20), a lane level design MILP (D1 to D7), and a dispatch simulator, and chose which formalism represents which part of the system: optimization for planner decisions, simulation for rule determined outcomes.

**Planned.** Bring the ALNS and the neural network approaches into the same modeling frame, so each is defined on the same inputs, decisions, and evaluation.

### #CS110CodeReadability
**Status:** Partial

**Done so far.** The repository README documents the folder structure, the column schema of every input and output file, and the notebooks' requirements (pandas, Pyomo, HiGHS, openpyxl). The notebooks run end to end but remain long.

**Planned.** Refactor the MILP, simulator, and evaluation logic out of the notebooks into documented modules, so that the ALNS and neural network experiments can call them directly instead of copying code.

## Capstone LOs

### #qualitydeliverables
**Status:** Applied

**Done so far.** The write-up now follows the research format, with methods, results, and a bibliography, and the full event level formulation moved to an appendix so the mathematics stays complete without crowding the main text. Every parameter is sourced, assumptions are tagged, and unfinished sections are marked as in progress rather than padded.

**Planned.** Document each new result to the same standard before it enters the write-up, rather than polishing at the end.

### #navigation
**Status:** Applied

**Done so far.** Three changes of direction were driven by real results. First, I moved from a single MILP to a design MILP plus simulator after estimating that the full network would need about 7.8 million integer variables. Second, I dropped contingency analysis after recognizing that it conflicts with the cost objective. Third, I reframed the neural network from the goal of the project to one of the objects being compared.

**Planned.** The next decision point comes after MILP and ALNS have run on all eight scenarios. If a stable core exists, the neural network roles built on it (search space reduction and guidance) take priority; if not, I will focus on direct prediction and on explaining why the structure is unstable.

### #outcomeanalysis
**Status:** Applied

**Done so far.** I defined success as a well supported comparison: every method evaluated in the same simulator, results across all eight scenarios, and conclusions qualified by the model's assumptions. A neural network that fails to beat the optimizers still counts as a result. This document is itself part of that analysis, since it marks #dataviz, #CS156MLExplanation, and #CS156MLCode as planned instead of claiming evidence I do not have.

**Planned.** Revisit each status at every assignment and move entries from Planned to Applied only when there is something in the repository or write-up to point to.

### #curation
**Status:** Partial

**Done so far.** The repository now gives curation a real test. Inputs (network parameters and one folder per OD scenario) are separated from outputs (one MILP run per scenario, S00 to S07, with an index file), and the earlier MILP and ALNS comparison is kept in its own folder and labeled as predating the transit promise update so it is not mistaken for a scenario result.

**Planned.** When ALNS and neural network results arrive, store them with the same per method, per scenario structure, so that any comparison is one join away and a reader other than me can find every result.
