# Evolutionary and Swarm Optimisation for Cybersecurity Sensor Placement

## Complete experimental research dossier: E01–E25

**COMP1805 Natural Computing · Academic year 2026–27 · Evidence snapshot 19 November 2026**  
**Status:** Working technical evidence dossier; **not a ready-to-submit assessed report**. Student interpretation and final coursework text must be independently written and verified. 

### Executive summary

This research examines whether nature-inspired optimisation can select a small set of locations from which monitoring devices would observe a high fraction of **hypothetical attack routes** on historical communications-network graphs. It compares binary particle swarm optimisation (BPSO), genetic algorithms (GA), random search, degree ranking, greedy construction, exhaustive enumeration and later NSGA-II. The project then studies parameter sensitivity, independent random seeds, redundancy, cost, link failures, graph partitions, worst-case objectives and uncertainty over failure probabilities. Real graph structure is distinct from modelled threat behaviour: the Internet Topology Zoo records historical nodes and links, but neither real attack routes nor deployed IDS sensors. The CIC-IDS2017 experiment independently tests a flow classifier, and a localhost overlay tests software routing receipts; neither proves that sensor placement detects attacks on a real provider network.

The strongest affirmative result is **E19**: at 400 candidate evaluations, NSGA-II recovered 98.91% of the exact three-objective Pareto hypervolume on GÉANT and 95.59% on GARR, compared with 67.17% and 60.97% for random search. **E20–E21** show that safeguarded re-optimisation improves monitoring of surviving paths but cannot restore disconnected entry–target demand. Equally important negative findings occur in **E22–E25**: risk-aware, minimax and distributionally robust objectives do **not** consistently outperform cost-matched nominal GA on held-out disruption scenarios. On three new E25 networks, robust GA tied nominal GA on NSFNET but trailed it by 5.53 and 4.49 percentage points on CANARIE and JANET Backbone, respectively, in worst-case held-out coverage. These results argue for transparent objectives, fair computational budgets and honest external validation rather than universal claims about evolutionary superiority.

## 1. Research problem, goals and literature

The decision problem is to place a small number of monitoring sensors at eligible internal network nodes. With a network graph $G=(V,E)$, a sensor set $S\subseteq V$ and a fixed budget $|S|=k$, every simulated route is marked *covered* if at least one selected node lies along it. Each entry–target pair receives equal total weight, while shorter candidate paths receive more weight within a pair. This is a **weighted set-coverage optimisation** and not a direct measure of the classifier's accuracy.

Knight et al. (2011) introduced the Internet Topology Zoo as a collection of operator-published network diagrams suitable for studying graph structure. The project uses this source carefully: graph connectivity and source snapshots are recorded, but the assignment of entry points, defended assets, routes, failure scenarios and sensor locations is a hypothesis. GA, associated with the evolutionary-computation tradition of Holland (1975), uses recombination and mutation to search discrete placements. BPSO adapts Kennedy and Eberhart's (1995) swarm search to a binary selection mask. Deb et al. (2002) proposed NSGA-II for maintaining non-dominated trade-offs when a single objective is insufficient. CIC-IDS2017, described by Sharafaldin, Lashkari and Ghorbani (2018), provides labelled network-flow data for an **independent classification diagnostic**.

The key research questions are: **RQ1**, can GA and BPSO outperform random/greedy baselines under controlled budgets? **RQ2**, are results robust to parameter choice and seed? **RQ3**, do multi-objective placements provide a meaningful coverage–resilience–cost trade-off? **RQ4**, does re-optimising after a disruption improve the original weighted demand monitored? **RQ5**, can a risk-aware or distributionally robust method outperform simpler alternatives on genuinely new simulated scenarios and unseen historical topologies?

## 2. Mathematical model and implementation

A candidate placement is a length-$F$ binary vector $x\in\{0,1\}^{F}$ over eligible internal nodes, where $\sum_i x_i=k$. For candidate attack paths $P$ with non-negative weights $w_p$, the weighted coverage is:

$$C(S)=\sum_{p\in P}w_p\,\mathbf 1[p\cap S\ne\varnothing],\qquad \sum_{p\in P}w_p=1.$$

The fixed $k$ constrains capital expenditure by *sensor count only*; no price quotation or operational deployment cost is known. Greedy repeatedly adds the node with the largest marginal coverage improvement; exhaustive search examines every feasible combination for tractable instances. GA and BPSO optimise the same coverage score under matched numbers of **candidate fitness evaluations**. Later multi-scenario methods count the more realistic primitive cost: evaluating 100 candidates against six disruptions uses **600 per-scenario coverage calculations**, while a nominal cost-matched control can evaluate 600 candidate placements once each.

E09 studies loss of coverage when a chosen sensor fails. E19 treats nominal coverage, worst surviving single-sensor coverage and sensor count as three separate objectives, measuring non-dominated solution quality against an exhaustive Pareto front. E20 changes physical links and assumed routes; a safeguarded reconfiguration only adopts a new placement if it exceeds the unchanged placement under the new scenario. E21 retains **disconnected original entry–target demand as zero-covered**, a critical denominator choice: otherwise eliminating difficult routes could spuriously increase the apparent coverage percentage.

The later robust objectives use a finite family of plausible—but simulated—failure cases. E22 mixes mean and lower-quartile coverage. E23 tests minimax placement and different assumed probabilities. E24 uses a probability ambiguity set $\mathcal U_\rho(p_0)$ around a nominal distribution $p_0$:

$$\max_{S:|S|=k}\;\min_{q\in\mathcal U_\rho(p_0)}\sum_{j=1}^{m}q_jC_j(S),\quad\mathcal U_\rho(p_0)=\{q\ge0,\sum_jq_j=1,\|q-p_0\|_1\le\rho\}.$$

The uncertainty radius is an **analyst-selected sensitivity parameter**, not a statistical confidence region learned from real outages. E25 transfers the same **procedure**, not sensor coordinates, to three completely different historical graphs and an independently generated train/test split of simulated failures and demand-mix changes.

## 3. Experimental platform and traceability

The project uses Python, NetworkX, NumPy, scikit-learn, Matplotlib and pytest, with scripts, frozen source graphs and CSV/JSON manifests. Scripts record fixed seeds, selected nodes, optimisation-evaluation counts, source hashes, result hashes and exact oracles where feasible. Repeat experiments report mean, sample standard deviation and, for selected paired comparisons, exploratory 95% bootstrap intervals. Passing tests establishes program consistency, **not** validity of the threat model. E25's complete code base passed **163 automated tests**, and its independent evidence checker reconstructed the objective and event records.

The project preserves one working source tree. Historical graph extracts cover AARNet (19 nodes, 24 links), GÉANT 2012 (40, 61), GARR 2012 (61, 75), and E25-only NSFNET (13, 15), CANARIE (32, 40) and JANET Backbone (29, 45). The last three upstream GML Git blob SHAs are preserved in `data/topologies/*_derived.json` and were checked against the public archive. CANARIE retains some external peering nodes and a historically marked planned link: that is a source-data modelling limitation, not evidence of operational availability.

![E25 new historical graph extracts](figures/e25_new_topologies.png){width=6.2in}

## 4. Experiment register — all E01–E25 stages

| Stage | Research role | Primary archived evidence / status |
|:--|:--|:--|
| E01 | Establish Abilene topology, hypothetical routes, weighted fitness | Scenario JSON and path CSV |
| E02 | Uniform random-search baseline | Equal-budget candidate results |
| E03 | Degree-centrality placement baseline | Deterministic reference placement |
| E04 | Greedy and small-graph exact optimum | Greedy trace and exhaustive comparison |
| E05 | Binary particle swarm optimisation | Seeded runs, convergence and budget sweep |
| E06 | Genetic algorithm | GA runs and comparison with BPSO |
| E07 | Test larger AARNet, GÉANT, GARR graphs | 3-network coverage/budget figures and exact references |
| E08 | One-factor-at-a-time parameter sensitivity | 1,440 configuration runs and sensitivity plots |
| E09 | Seed robustness and failed-sensor resilience | 390 runs, paired bootstrap evidence, failure plots |
| E10 | Cross-experiment evidence integrity | Source, summary and result checks |
| E11 | Coursework readiness and evidence planning | Report worksheet and video/wiki planners, not new empirical testing |
| E12 | Unsupervised Isolation Forest on CIC-IDS2017 | User-run Monday/Tuesday empirical flow diagnostics |
| E13 | Localhost TCP sensor-overlay emulation | Observed relay receipts; **not** physical network measurement |
| E14 | Predeclared threshold calibration diagnostic | Six Monday-derived thresholds, 445,909 Tuesday flows |
| E15 | Sensor-count and path-cap stress experiment | 1,215 runs, 121,500 candidate evaluations |
| E16 | Supervised classifier and matched Friday baseline | User-run Friday labels, classifier metrics and emulated overlays |
| E17 | Attack-label and paired overlay audit implementation | Audit code/tests present; full private E17 outputs **not** in public ZIP |
| E18 | Paired uncertainty from archived E15 seeds | 216 exploratory comparisons across two metrics |
| E19 | Multi-objective NSGA-II / exact Pareto oracle | 360 runs, 90,000 candidate evals, 34,731 exhaustive placements |
| E20 | Non-bridge link failures, alternate routes and safe adaptation | 24 events, 1,440 post-event runs, 162,000 candidate evaluations |
| E21 | Bridge partitions, two/three-link cuts | 15 events, 900 runs, 108,000 candidate evaluations |
| E22 | Ex ante risk-aware training vs heldout failures | 420 runs, 192,000 scenario calls |
| E23 | Minimax and prior-probability sensitivity; **legacy audit fixed** | 360 runs, 216,000 scenario calls; historical audit alias preserved |
| E24 | Distributionally robust probability ambiguity | 405 runs, 243,000 scenario calls, independent LP test |
| E25 | New network topologies and unseen failures/demand profiles | **225 runs, 135,000 scenario calls, 42 events, 163 tests passed** |

This register distinguishes implementation/administration stages from measured experimental evaluations. Counts from different studies must **not** be added as if they were independent training trials on identical test conditions.

## 5. Baseline algorithm comparison (E02–E09 and E15)

At the E07 reference setting, AARNet (three sensors) produced mean simulated coverage of **88.19% GA**, **88.54% BPSO**, **87.86% random** and **89.17% greedy**. GÉANT (two sensors) produced **81.19% GA**, **80.97% BPSO**, **74.87% random** and **88.43% greedy**. GARR (two sensors) produced **88.08% GA**, **86.65% BPSO**, **82.63% random** and **93.45% greedy**. The sample variation was larger on the bigger networks and greedy often achieved the exact nominal optimum on these tractable instances. GA or BPSO should therefore not be described as categorically superior to deterministic heuristics.

![Original E07 algorithm comparison](../results/E07_larger_topologies/coverage_comparison.png){width=6.15in}

E08 demonstrates sensitivity to GA crossover/mutation and PSO learning parameters; E09 confirms that one high-performing seed is insufficient to characterise a stochastic algorithm. E15 varies the sensor budget over $k=1,2,4$ and shortest-path caps over 2, 6 and 12, with 15 independent seeds per stochastic setting. At the 12-path setting and $k=4$, GA attains **98.93%** mean nominal coverage on GÉANT, compared with **97.41%** BPSO and **89.41%** random, while greedy attains **100%**. Large sensor budgets lead to coverage saturation and reduce discrimination among methods.

![E15 path and sensor-count sensitivity](../results/E15_scenario_stress/sensitivity.png){width=6.2in}

## 6. Detector validity and the software overlay (E12–E18)

A covered hypothetical path is not automatically a detected attack. E12–E14 evaluated Isolation Forest trained/calibrated on Monday data and tested on Tuesday **CIC-IDS2017** flows. With Monday's 5% benign-FPR target, the Tuesday recall was **0.73%**, Tuesday false-positive rate **6.31%**, and F1 **0.49%**, despite Tuesday ROC AUC **0.7069**. More permissive thresholds raised recall but also produced high false-alarm rates; selecting the most favourable threshold after reading Tuesday scores would invalidate an independent-test claim.

E16 trained Random Forest using Tuesday/Wednesday labelled flows, calibrated on Thursday benign flows, and tested on Friday. On the **703,245-flow Friday dataset**, Random Forest achieved **46.29% recall**, **91.18% precision**, **61.40% F1**, **3.12% FPR**, and **0.9160 ROC AUC**. On the *same Friday flows*, an Isolation Forest reference achieved **28.21% recall**, **39.85% F1**, **9.33% FPR**, and **0.6626 ROC AUC**. Thursday Random Forest recall was only **12.36%**, demonstrating significant day/attack-family sensitivity. This comparison varies both classifier family and training-data regime; it cannot isolate algorithm identity as the sole cause. Genuine CIC CSVs and the trained model are local to the student and were not embedded in the distributable archive.

![User-run Friday detector comparison](figures/e16_matched_friday.png){width=5.9in}

E13/E16 localhost-overlay records distinguish attacks that never traverse a selected emulated sensor from attacks observed but missed by the classifier. For example, E16 GÉANT GA recorded **68 of 100 attack flows visible** and **31 true positives**; BPSO recorded 58 visible/26 true positives; random recorded 46 visible/21 true positives; greedy recorded 68 visible/31 true positives. These are software-path relay measurements under synthetic traffic assignment. E17's per-label audit requires its private output to make granular attack-family claims, so no such claims are fabricated here.

## 7. Multi-objective optimisation and adaptive recovery (E19–E21)

E19 extends fixed-$k$ coverage to a Pareto problem over nominal coverage, worst surviving one-sensor-failure coverage and number of sensors (one to three). At 400 candidate evaluations, NSGA-II recovers **98.91%** of exact Pareto hypervolume on GÉANT and **95.59%** on GARR; random search recovers **67.17%** and **60.97%**, respectively. On GARR, one two-sensor solution attains **94.49% nominal / 40.28% post-failure** coverage, while another attains **86.98% nominal / 51.32% post-failure** coverage. The different preferences are not a coding defect: a Pareto front makes the trade-off explicit. Hypervolume here measures simulated objective-space quality, not operational breach prevention.

![E19 Pareto hypervolume comparison](../results/E19_multiobjective/pareto_hypervolume.png){width=6.2in}

E20 models non-bridge link outages and alternate assumed attack routes. Under six simulated link-failure events per topology, the GA's mean post-event coverage on GÉANT increases from **82.98% frozen** to **88.89% safeguarded**. A fresh restart may do worse than the existing placement, so a decision rule retains the latter unless the new score improves. E21 extends this to bridge and cascading failures, preserving the original-demand denominator. Under GÉANT two-link cuts, mean reachable original demand was **66.67%**, frozen monitored demand **57.74%** and safeguarded monitored demand **61.42%**. Relocating sensors cannot recover unreachable traffic. The proposed safeguard assumes the changed topology and routes can be evaluated correctly; an actual deployment would have movement costs and information delays.

![E20 adaptive recovery](../results/E20_topology_disruption/adaptive_recovery.png){width=6.2in}

![E21 partition-aware coverage](../results/E21_partition_cascades/partition_recovery.png){width=6.2in}

## 8. Risk, minimax and distributional objectives (E22–E24)

E22 optimises a 65:35 combination of mean and lower-tail simulated coverage on six development scenarios, then checks eight held-out scenarios. GARR's heldout risk-adjusted score is **66.28% risk-aware GA**, **65.43% same-candidate-budget nominal GA**, but **68.41% cost-matched nominal GA**. Risk-aware search is therefore not unconditionally advantageous once each six-scenario candidate is compared against six nominal candidates.

E23 contrasts maximin objective with several hypothetical distributions. On AARNet, minimax GA raises heldout minimum coverage from **20.79%** for uniform-weighted GA to **23.60%**, while reducing uniform-average coverage; on GÉANT and GARR the cost-matched nominal GA can perform better even on the heldout minimum. E24 allows the assumed probabilities to vary inside an $L_1$ ball. On AARNet, robust radius 1 improves the heldout minimum by **1.10 percentage points** over radius 0 but loses **7.32 points** of average coverage. Increased conservatism is an exchange, not a free accuracy gain. It would be inappropriate to present these toy probability weights as historical service-outage frequency estimates.

![E24 uncertainty-radius sensitivity](../results/E24_distributionally_robust/distributional_sensitivity.png){width=6.2in}

The project includes an E23 compatibility fix because `unzip -o` overwrites matching files but leaves older untracked files intact. A legacy E23 `audit(output_root=...)` test had failed with a `TypeError` against the canonical E23 auditor. The corrected entry point recognises the legacy manifest and enforces its sample counts, per-scenario budget ledger, uniqueness and optional hashes, **without reclassifying it as the canonical full audit**. The canonical recomputation remains unchanged. The combined E25 suite passes 163 tests, rather than deleting older tests to mask the problem.

## 9. E25 — external-topology and unseen-disruption validation

E25 uses **NSFNET (13 nodes/15 links), CANARIE (32/40) and JANET Backbone (29/45)**, distinct from all E22–E24 networks. Each has three hypothetical entry and three target nodes, with two eligible sensors. Per network, a seeded generator produces **six development conditions** (nominal, four link failures and one traffic-demand shift) and **eight different holdout conditions** (six further single/multiple-link failures and two unseen demand shifts). Failure sets that do not alter the path-weight distribution are replaced using a deterministic candidate list, without consulting optimiser results. Fixed choices and upstream source SHAs are in the manifest. The CANARIE endpoint set was selected for spread during exploratory design; the exercise is therefore a protocol stress test, not a blinded new-provider study.

Fifteen independent seeds were used for each of five methods: GA uniform expected coverage (radius 0), GA radius 1 distributional robustness, BPSO radius 1, random radius 1, and **cost-matched nominal GA**. This yields **225 runs** and **135,000 primitive training scenario-coverage calls**. Exact training searches cover **21 NSFNET, 325 CANARIE, and 253 JANET** candidate placements. Heldout scenarios contribute no optimiser fitness calls. Paired bootstrap intervals use 1,000 replicates per comparison; with only 15 seeds and multiple comparisons, they are exploratory.

| New network | Robust GA minimum | Robust GA mean | Cost-matched nominal GA minimum | Cost-matched nominal GA mean |
|:--|--:|--:|--:|--:|
| NSFNET | 55.79% | 84.83% | 55.79% | 84.83% |
| CANARIE | 68.32% | 75.30% | **73.86%** | **79.52%** |
| JANET Backbone | 62.18% | 92.16% | **66.67%** | **95.83%** |

![E25 held-out generalisation](../results/E25_out_of_distribution/ood_generalisation.png){width=6.2in}

On NSFNET the optimiser regimes converge to identical reported coverage. On CANARIE robust GA trails nominal GA by **5.53 percentage points**, with exploratory paired bootstrap interval **−8.77 to −2.92**. On JANET it trails by **4.49 points** (interval **−7.62 to −1.68**). Neither interval should be interpreted as a population-wide inference about real network failures. The new-topology experiment strengthens the critical conclusion: *the robust objective's advantage is conditional and may disappear or reverse when the evaluation changes.*

![E25 paired uncertainty against cost-matched nominal GA](figures/e25_paired_differences.png){width=6.0in}

## 10. Threats to validity and future research

**Construct validity.** Historical operator graphs lack current routing protocols, encrypted telemetry, packet-loss models, threat intelligence, actual hardware pricing and measured attack-source populations. The scenario weights and failure probabilities are assumptions. Externally named peering nodes and planned historic links need curation before any operational use.

**Internal validity.** Exact-search audits check tractable source-space optima; repeated seeds assess optimiser variation under fixed scenarios. Reusing topology-generating rules is weaker than using independently observed incidents. Early endpoint selection, fixed computational budgets and graph-specific convergence can alter the ranking. Holdout conditions were distinct within E25 but generated by the same family of simulated graph transformations, not by recorded field outages.

**Statistical validity.** A paired seed comparison reduces simulation noise but does not provide independent network samples. Bootstrap intervals are exploratory and not corrected for the large number of tested variants. Equal raw scoring calls are not equal wall-clock time or physical deployment cost.

**Security validity.** E16 shows a meaningful classifier improvement, but still misses over half of Friday attacks and performs poorly on Thursday. Coverage is at best the opportunity to inspect a flow, not a security verdict. The TCP overlay is on localhost and no claims of actual Topology Zoo network monitoring, breach prevention or live provider resiliency can be made.

Future work should use realistic sensor costs, independently sourced outage distributions, more heldout graph families, graph filtering of non-operational/peering elements, attack path uncertainty, independent validation of classifier generalisation across several days, and a physical or fully virtualised packet testbed. A substantial emphasis should be placed on *precommitted evaluation protocols* to discourage overfitting to a growing suite of synthetic scenarios.

## 11. Conclusions

The project demonstrates a broad natural-computing pipeline and more than a single seed/model comparison. GA and BPSO often improve over random search but do not reliably beat greedy nominal placement. NSGA-II is compelling when genuine trade-offs among coverage, redundancy and sensors must be retained, as verified by Pareto hypervolume. Safeguarded adaptation can improve coverage after synthetic failures but cannot compensate for disconnected demand. The empirical flow-classifier experiment demonstrates why route coverage must be separated from classification accuracy. E22–E25 show a useful negative finding: robustness objectives do not automatically generalise, and nominal optimisation can be a stronger computationally matched reference.

## 12. Student verification and submission boundary

The official coursework requires an **1800-word LaTeX report including references**, a **3–5 minute video**, code, weekly wiki entries of approximately 150 words and a 100–150 word AI reflection before references. Its AI policy allows preparation and language support but explicitly prohibits AI-generated substantive assessment content. Accordingly this document is an **evidence dossier and editorial working draft**, not an authorised submission. Any final report, discussion, video narration or wiki contribution must be reconstructed and verified as the student's own work. Before submission, run all scripts, inspect the generated plots, check sources, verify the original CIC CSV evaluation if used, review E17 local logs and document the actual AI workflow honestly.

## References (Harvard-style source list)

Deb, K., Pratap, A., Agarwal, S. and Meyarivan, T. (2002) 'A fast and elitist multiobjective genetic algorithm: NSGA-II', *IEEE Transactions on Evolutionary Computation*, 6(2), pp. 182–197. https://doi.org/10.1109/4235.996017.

Holland, J.H. (1975) *Adaptation in Natural and Artificial Systems*. Ann Arbor: University of Michigan Press.

Kennedy, J. and Eberhart, R. (1995) 'Particle swarm optimization', *Proceedings of the IEEE International Conference on Neural Networks*, Perth, Australia, pp. 1942–1948. https://doi.org/10.1109/ICNN.1995.488968.

Knight, S., Nguyen, H.X., Falkner, N., Bowden, R. and Roughan, M. (2011) 'The Internet topology zoo', *IEEE Journal on Selected Areas in Communications*, 29(9), pp. 1765–1775. https://doi.org/10.1109/JSAC.2011.111002.

Sharafaldin, I., Lashkari, A.H. and Ghorbani, A.A. (2018) 'Toward generating a new intrusion detection dataset and intrusion traffic characterization', *Proceedings of the 4th International Conference on Information Systems Security and Privacy*, pp. 108–116. https://doi.org/10.5220/0006639801080116.
