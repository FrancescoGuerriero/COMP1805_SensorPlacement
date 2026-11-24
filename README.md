
## E22 — Pre-deployment risk-aware placement (new)

The new pre-disruption experiment combines nominal and lower-tail coverage across
**six training scenarios**, then scores fixed placements on **eight held-out
simulated disruptions** per topology. It compares risk-aware GA, BPSO and random
search against nominal and cost-matched controls, with exact oracle bounds.
**Its risk-aware methods do not consistently beat cost-matched nominal search.**

Run `python scripts/run_e22_evidence_check.py`; see `E22_START_HERE.md` and
`docs/E22_Predeployment_Risk_Methodology.md`. Original E01–E21 experiments are retained.

# COMP1805 — Evolutionary Cybersecurity Sensor & Defensive-Control Placement

**Canonical project** — stages **E01–E21**, including GA/BPSO baselines, parameter tuning, independent-seed confirmation, IDS-flow and emulated-overlay validation, multi-objective Pareto optimisation, and connectivity-aware cascading network failure experiments.

This project is separate from COMP1818 EvoNIDS. It optimises **sensor placement on graphs**, not network-traffic classification or feature selection.

## E10 — Final evidence audit (no new optimisation runs)

This stage checks the existing E07–E09 result files for internal consistency, independent-seed bookkeeping, exact reference bounds, and reproducibility. It produces **preparation aids**, not the assessed report or final analysis.

```bash
python -m pytest -q
python scripts/run_e10_evidence_audit.py
```

Inspect `results/E10_evidence_audit/` and `docs/E10_Evidence_Audit_and_Report_Plan.md`. Current validation includes 25 passed checks and 4 explicitly documented modelling/interpretation cautions. These are not a substitute for your own discussion or verified citations.

## E09 — previously unused seeds and one-sensor failure

Confirmation runs reuse the exact E07/E08 topology and simulated routes, but use
**different seeds** (81805–81834). This checks stochastic repeatability rather
than generalisation to a new network or attack dataset. Configurations are fixed
before running E09: GA `crossover_rate=0.95` vs the GA reference (`0.80`);
BPSO reference on AARNet/GÉANT, with a 40-particle BPSO challenger on GARR.

The failure scenario removes one selected sensor without replacement or
reoptimisation. For a placement of `k` sensors, the **worst-case one-failure
coverage** is the minimum coverage among all `k` removals. It is measured
*after* the ordinary coverage-optimisation run and does not enter GA/BPSO fitness.

```bash
python -m pytest -q
python scripts/run_e09_seed_robustness.py --runs 30 --evaluations 100
```

Outputs: `results/E09_seed_robustness/{runs,summary,paired_bootstrap,failure_events,deterministic_references}.csv`, `manifest.json` and three comparative figures. Method and interpretation guide: `docs/E09_Seed_Confirmation_and_Robustness_Guide.md`.

## Dataset and limitations

- Network connectivity: **Internet Topology Zoo**; historical **Abilene** (`2005_02`).
- The supplied derived JSON has **11 nodes and 14 undirected links**.
- Entry points, protected targets, possible attack paths and path weights are **simulated assumptions**, not attack-event observations.
- Weighted coverage describes how much hypothetical attack-path weight intersects at least one sensor. It is **not** measured IDS detection accuracy.
- Dataset provenance and permitted reuse: see `ATTRIBUTION.md`.
- Original repository: https://github.com/mroughan/InternetTopologyZoo
- Knight, S. *et al.* (2011), *The Internet Topology Zoo*, IEEE JSAC. https://doi.org/10.1109/JSAC.2011.111002

## Setup with Windows 11, VS Code and Git Bash

Open the project root in VS Code (the folder containing this README, `requirements.txt` and `scripts/`). Then in Git Bash:

```bash
py -3 -m venv .venv
source .venv/Scripts/activate
python -m pip install -r requirements.txt
python -m pytest -q
python scripts/run_e01.py
python scripts/run_baselines.py
python scripts/run_bpso.py
python scripts/run_e05_budget_sweep.py
python scripts/run_ga.py
python scripts/run_e06_budget_sweep.py
```

When the virtual environment is already active and the dependencies are installed, run only the experiment commands you need.

To rerun all current stages on a new checkout, use `bash setup.sh`.

## Directory structure

```text
COMP1805_SensorPlacement/
├── data/topologies/Abilene_derived.json
├── src/sensorplacement/
│   ├── topology.py
│   ├── scenario.py
│   ├── visualization.py
│   ├── baselines.py                  # E02–E04
│   ├── bpso.py                       # E05
│   └── ga.py                         # E06
├── scripts/
│   ├── run_e01.py
│   ├── run_baselines.py
│   ├── run_bpso.py
│   ├── run_e05_budget_sweep.py
│   ├── run_ga.py                     # E06
│   └── run_e06_budget_sweep.py
├── tests/
│   ├── test_e01.py
│   ├── test_baselines.py
│   ├── test_bpso.py
│   └── test_ga.py
├── docs/E02-E04_Experiment_Guide.md
├── docs/E05_BPSO_Experiment_Guide.md
├── docs/E06_Genetic_Algorithm_Experiment_Guide.md
├── results/
│   ├── E01/
│   ├── E02_random/
│   ├── E03_degree/
│   ├── E04_greedy/
│   ├── E05_bpso/
│   ├── E06_ga/
│   └── comparison/
├── setup.sh
└── requirements.txt
```

## E01 — Source graph and simulated scenario

```bash
python scripts/run_e01.py
```

Produces a topology diagram, sampled path table and scenario metadata. Read the simulated-versus-real data distinction in the output JSON.

## E02–E04 — Baseline experiments

```bash
python scripts/run_baselines.py --random-runs 30 --seed 1805
```

- **E02:** one-draw uniform random sensor placement (30 seeded repetitions); and 30 best-of-N random-search runs with exactly the same *objective evaluation count* as greedy.
- **E03:** original-topology degree-centrality heuristic, deterministic.
- **E04:** greedy maximum marginal-weighted-coverage heuristic, deterministic.
- **Exact oracle:** small benchmark only, enumerates 21 possible two-sensor configurations and verifies the maximum.

Important: `coverage` is monotone and based on nonnegative hypothetical path weights. Although the model's constraint is `at most k`, these baselines allocate **exactly k** sensors for comparability.

### Outputs to inspect

- `results/E02_random/random_single_runs.csv` — 30 individual random placements.
- `results/E02_random/random_search_equal_budget.csv` — 30 best-of-N random search runs.
- `results/E03_degree/placement.json` — selected sensors and coverage.
- `results/E04_greedy/placement.json` — selected sensors, coverage and evaluation count.
- `results/E04_greedy/greedy_trace.csv` — each greedy addition and its marginal benefit.
- `results/comparison/baseline_comparison.csv` — summary table.
- `results/comparison/baseline_comparison.png` — distribution/comparison plot.
- `results/comparison/greedy_placement.png` — map of the selected sensors.
- `results/comparison/exact_optimum_small_graph.json` — small-instance upper bound.
- `results/comparison/experiment_manifest.json` — topology hash, assumptions, seeds and experimental settings.

The baseline runner supports `--topology`, `--entries`, `--targets`, `--budget`, `--max-paths-per-pair`, `--random-runs`, `--seed` and `--output-root` options.

### Common issue: nested extraction

**This updated ZIP uses flat project-relative paths** (no extra enclosing folder). Extract it directly **into your existing `COMP1805_SensorPlacement` folder**. If you create a second folder with that same name inside it, the scripts and requirements file appear to be missing from the terminal's working directory.

## E05 — Binary Particle Swarm Optimisation (implemented)

```bash
python scripts/run_bpso.py --runs 30 --swarm-size 20 --evaluations 400 --seed 1805
python scripts/run_e05_budget_sweep.py --runs 30 --swarm-size 8 --evaluation-budgets 8 13 20 40 100 400
```

- Every particle is an **exactly-k binary vector** representing eligible monitoring locations.
- A bounded real velocity is updated with inertia, cognitive and social terms; a sigmoid converts velocity to bit-selection probability.
- After each sigmoid sample, the chromosome is repaired to exactly `k` using priority scores, before fitness evaluation.
- Fitness is the **existing** weighted simulated attack-path coverage; no classifier or UNSW-NB15 data are used.
- Objective evaluations are counted exactly, **including the initial population and repeated candidates**.
- The 30-run comparison uses both BPSO and best-of-400 random search, with 400 fitness evaluations per run.
- Greedy uses **13** evaluations and exhaustive verification needs **21** configurations; these are **not** equal-budget comparisons with E05.
- The Abilene feasible space has only **21** two-sensor placements. With 400 evaluations both BPSO and random search reach the 70.3772% exact optimum in all 30 runs. This **does not establish BPSO superiority**.
- Budget-sweep experiments at 8–100 evaluations reveal differences that are hidden when both algorithms saturate the tiny search space.

E05 output is in `results/E05_bpso/`: `runs.csv`, `convergence_all_runs.csv`, `summary.json`, three figures, budget-sweep CSVs and a budget-sweep plot.

The source, equations, interpretation boundaries and independent-study questions are described in `docs/E05_BPSO_Experiment_Guide.md`.

## E06 — Genetic Algorithm (implemented)

```bash
python scripts/run_ga.py --runs 30 --population-size 20 --swarm-size 20 --evaluations 400
python scripts/run_e06_budget_sweep.py --runs 30 --population-size 8 --swarm-size 8
```

E06 uses tournament selection, uniform crossover, bit-flip mutation, elitism and exactly-k repair. It compares GA/BPSO/random at identical 400-call budgets, plus a smaller-budget sweep. All 30 runs of all three methods reach the small Abilene optimum at 400 evaluations; this is **not evidence of GA superiority**. Details and interpretation questions: `docs/E06_Genetic_Algorithm_Experiment_Guide.md`.

## Next stages

1. Add suitable medium and large Internet Topology Zoo topologies. Explicitly identify simulated entries/targets, path selection and graph connectivity.
3. Compare population size, inertia, cognitive/social parameters and sensor count on those larger graphs, then test robustness to disabled sensors.

## Coursework integrity

This is an educational reference/scaffold. The coursework brief permits AI for learning and preparation support only. Inspect and adapt the code, independently reproduce the measurements, and write your own assessed calculations, interpretation and report. A successful test suite does not itself establish scholarly or production security validity.

## E07 — Larger sourced topologies (implemented)

Adds Internet Topology Zoo AARNet (19 nodes, 24 edges), GÉANT 2012 (40 nodes, 61 edges) and GARR 2012 (61 nodes, 75 unique simple-graph edges). Simulated security roles and paths are separate from real graph connectivity. See `docs/E07_Larger_Topology_Experiment_Guide.md` for provenance, pilot-to-primary design changes, reproducibility instructions, and analysis questions.

```bash
python scripts/run_e07_larger_topologies.py --runs 30 --evaluations 100
python scripts/run_e07_larger_topologies.py --runs 30 --evaluations 40 --output-root results/E07_budget40
python scripts/run_e07_larger_topologies.py --runs 30 --evaluations 400 --output-root results/E07_budget400
python scripts/summarize_e07_budgets.py
```

**Interpretation safeguard:** On these scenarios a deterministic greedy method reaches the exact optimum; evolutionary search is therefore evaluated for equal-budget coverage and consistency rather than assumed superiority. Report sample standard deviations and avoid inferring detection rates from simulated route coverage.


## E07 — Larger-network experimental comparisons

Historical AARNet, GÉANT 2012 and GARR 2012 topologies are in `data/topologies/`.
Run `python scripts/run_e07_larger_topologies.py --runs 30 --evaluations 100` and consult `docs/E07_Larger_Topology_Experiment_Guide.md`.

## E08 — GA/BPSO parameter sensitivity (implemented)

```bash
python -m pytest -q
python scripts/run_e08_parameter_sensitivity.py --runs 30 --evaluations 100
```

Includes all six predeclared parameter experiments (E08-A–E08-F), reproducible seed schedules, fixed function-evaluation budgets, comparison against the exact small instance optimum, and outputs under `results/E08_parameter_sensitivity/`. See `docs/E08_Parameter_Sensitivity_Experiment_Guide.md` for the full matrix and caveats.

**Exploratory analysis only:** parameter effects tested on these same topology scenarios and seeds cannot independently establish generalisation.


## E11 — Final report, wiki and video planning (no assessed prose)

E11 does not add optimisation results. It provides preparation-only worksheets for the 1,800-word LaTeX report, a source-linked numerical evidence table, a six-paper reading-verification matrix, a weekly-wiki evidence bank, a 4:15 video storyboard, and a submission checklist.

**Do not submit the worksheets as assessed writing.** The final analysis, arguments, literature synthesis, reflection, calculations and exposition must be student-authored under the brief's generative-AI restriction.

```bash
python -m pytest -q
python scripts/run_e10_evidence_audit.py
python scripts/run_e11_submission_preflight.py
```

After personally preparing the PDF and video, inspect with optional flags:

```bash
python scripts/run_e11_submission_preflight.py --report-pdf path/to/your_report.pdf --video path/to/your_video.mp4
```

The optional PDF inspection uses `pypdf`. If needed: `python -m pip install pypdf`. The script cannot validate scientific correctness, Moodle submissions or actual wiki content, and a PDF word count from extracted text is only an approximation.

## E12 — optional empirical labelled-flow IDS validation

**The existing Topology Zoo sensor-placement experiments are still simulated**; they measure path observability, not measured IDS sensitivity. E12 adds a separate supplementary validation using the **original CIC-IDS2017 labelled flow CSV files** (Monday benign training, Tuesday held-out attack evaluation). This does **not** validate sensor locations on the Topology Zoo graphs.

Obtain the original files from the [Canadian Institute for Cybersecurity](https://www.unb.ca/cic/datasets/ids-2017.html), placing them in `data/cicids2017/` without modifying labels. Run with Git Bash:

```bash
python -m pip install -r requirements.txt
python scripts/run_e12_empirical_ids.py \
  --train-csv data/cicids2017/Monday-WorkingHours.pcap_ISCX.csv \
  --eval-csv data/cicids2017/Tuesday-WorkingHours.pcap_ISCX.csv
python scripts/run_e11_submission_preflight.py
```

The empirical-flow check changes to PASS **only when a valid, sufficiently large result and both unchanged original inputs are locally available and hashes/metric computations match**. The independent **sensor-placement validity warning remains** until a future experiment supplies real routing and sensor-alert evidence. See `docs/E12_Empirical_Validation_Protocol.md`.

## E13 — Observed topology-based TCP overlay validation (optional empirical extension)

`docs/E13_Measured_TCP_Overlay_Validation.md` documents an independent **locally
instrumented emulation**, running on Windows without administrator privileges.
It relays genuine CIC-IDS2017 **flow-feature vectors** between real localhost
TCP server processes arranged as the AARNet, GÉANT and GARR graphs, records
per-hop receipts, and applies an Isolation Forest to telemetry actually
received at the predefined sensor positions. It produces per-method visibility,
anomaly alerts, and end-to-end confusion matrices. No original attack packets
are replayed; Internet Topology Zoo contains no captured provider network flows.

Install the requirements and run `python scripts/run_e13_overlay_validation.py
--help`, then supply the Monday and Tuesday files in your existing nested
`data/cicids2017/MachineLearningCSV/MachineLearningCVE/` directory. Re-run
`python scripts/run_e11_submission_preflight.py` when the recorded E13 outputs
exist. **Only software-emulated sensor visibility may pass. Physical provider-
network placement validation remains unavailable and must not be described as
established.**

External CSVs and archives under `data/cicids2017/` are ignored by Git to avoid
accidentally committing large dataset files.

### E13 evidence and detection diagnostics (post-run correction)

`python scripts/run_e13_results_diagnostic.py` checks the actual user-generated
E13 manifest/receipt/alert records and reports end-to-end recall, precision,
F1, visibility, false-positive rates, and false-negative decomposition.
The E11 preflight denotes physical historical-provider validation as
`LIMITATION` (**not performed**, not a PASS) instead of conflating this
research boundary with a failing software check. The E12/E13 missing-evidence
unit tests use isolated temporary directories and remain valid after data runs.

## E14: Detector threshold and anomaly-score diagnostic

`python scripts/run_e14_threshold_diagnostic.py --train-csv 'data/cicids2017/MachineLearningCSV/MachineLearningCVE/Monday-WorkingHours.pcap_ISCX.csv' --eval-csv 'data/cicids2017/MachineLearningCSV/MachineLearningCVE/Tuesday-WorkingHours.pcap_ISCX.csv'`

Genuine user-supplied CSVs are needed. The output is a *descriptive* Tuesday threshold-sensitivity analysis using Monday-only benign calibration; it must **not** be called an independently validated optimised IDS threshold. See `docs/E14_E15_Diagnostic_and_Sensitivity_Guide.md`.

## E15: Extended sensor budget and route-set sensitivity

`python scripts/run_e15_scenario_stress.py --runs 15 --evaluations 100`

Precomputed reproducible results included in `results/E15_scenario_stress/` (1,215 stochastic runs; 121,500 optimiser objective evaluations). Three Topology Zoo graphs, k ∈ {1,2,4}, up to {2,6,12} paths per source–target pair. The synthetic routing-set perturbation is not physical deployment validation.

`python scripts/run_e14_e15_evidence_check.py` verifies both stages without falsely passing E14 before the genuine-data run.

## E16: Day-separated supervised IDS and measured sensor-overlay follow-up

E16 addresses the poor E12–E14 Isolation Forest attack recall with a separate,
fixed supervised Random Forest trained on Tuesday/Wednesday, calibrated on
Thursday benign data and tested on all Friday labelled flows. A matched-Friday
Isolation Forest reference avoids comparing different test days. The already
implemented E09 sensor placements are then retested using Friday feature
records actually observed by E13-style localhost TCP relays. None of this is
physical-network deployment or observed provider-network IDS traffic.

See **[E16_START_HERE.md](E16_START_HERE.md)** and
**[docs/E16_Supervised_Validation_and_Observed_Overlay.md](docs/E16_Supervised_Validation_and_Observed_Overlay.md)**.
The 8 original CIC CSVs remain external to this archive. Tests use only synthetic fixtures.

## E17 — inspect genuine E16 results (no retraining)

After completing E16 using original CIC-IDS2017 CSVs, run:

```bash
python scripts/run_e17_postrun_audit.py --class-breakdown
```

E17 verifies all E16 outputs and produces per-attack-label detection rates, Thursday/Friday distribution diagnostics, matched-Friday detector comparison, observed sensor visibility, missed-attack decomposition, and paired within-sample bootstrap intervals for the placement methods. It is **post hoc** and never treats the emulator as live network evidence. Details: `docs/E17_Postrun_Generalisation_and_Placement_Audit.md`.

## E18 — Paired exploratory uncertainty (E15 results)

E18 is a retrospective statistical synthesis of the completed E15 simulation, not another data collection or real-network experiment. It verifies 1,215 recorded E15 runs and compares GA/BPSO/random on identical recorded seeds. Greedy is included as a fixed, separately costed deterministic reference. See `E18_START_HERE.md` and `docs/E18_Paired_Uncertainty_and_Final_Evidence_Guide.md`.

```bash
python scripts/run_e18_statistical_synthesis.py
```

Generated files: `results/E18_paired_uncertainty/paired_comparisons.csv`, `two_sensor_case_studies.csv`, `paired_intervals.png`, and `manifest.json`. Run `python scripts/run_e17_postrun_audit.py --class-breakdown` on the user's local PC to obtain genuine-data E17 findings; no new E17 results are bundled here.

---

## E19 — Multi-objective Pareto sensor placement (new)

This extension combines **nominal weighted path coverage**, **worst single-sensor-failure coverage** and **number of deployed sensors** in a variable-budget (1–3) NSGA-II-style evolutionary search. The count is explicitly a hypothetical equal-unit deployment-cost proxy. It compares against equal-budget variable-count random search and an **exhaustively enumerated exact Pareto front** on AARNet, GÉANT 2012 and GARR 2012.

- `src/sensorplacement/multiobjective.py` — feasible binary multi-objective encoding, nondominated sorting, crowding, exact reference, normalized hypervolume.
- `scripts/run_e19_multiobjective_placement.py` — replicated experiments and paired bootstrap analysis.
- `scripts/run_e19_evidence_check.py` — recomputes recorded evidence and validates SHA-256 checksums.
- `docs/E19_Multiobjective_Pareto_Experiment_Guide.md` — mathematical definitions, results and critical-analysis questions.
- `results/E19_multiobjective/` — exact fronts, approximate fronts, 360 recorded runs, evaluation logs/summaries and visualisations.

Typical commands:

```bash
python scripts/run_e19_multiobjective_placement.py --runs 30 --budgets 100 400
python scripts/run_e19_evidence_check.py
```

**Limitations:** Real historical graph connectivity does not imply historical traffic measurements. Security roles, path weights and paths are simulated; equal-unit cost is not real pricing; sensor-failure behaviour excludes correlated failures or adaptive adversaries. E16 IDS flow classification and local relay measurements remain distinct experimental components.

## E20: topology-link outages and adaptive attack routes

E20 adds 24 reproducible **simulated** disruption scenarios across AARNet, GÉANT 2012 and GARR 2012: 18 non-bridge link outages (nine high-use and nine uniformly sampled) and 6 alternate-route preference scenarios. Stochastic GA, BPSO and random-search placements use 20 initial seeds and 100 objective evaluations. After each disruption they are compared as **frozen**, **freshly reoptimised with an extra 100 evaluations**, and **safeguarded** (only adopt the restart if it improves the modelled post-event coverage). Exact and greedy reference costs are tracked separately. A restart can regress; the safeguard adds one evaluation of the incumbent.

Run `python scripts/run_e20_topology_disruption.py` and `python scripts/run_e20_evidence_check.py`. Read `E20_START_HERE.md` and `docs/E20_Link_Failure_and_Adaptive_Route_Robustness.md` before interpreting results. **Network topology comes from historic Topology Zoo graphs; all security roles, disruptions, attack routes and weights are hypothetical. There is no measured security field validation.**

## E21: bridge failures, partitions and cascading link failures

E21 closes the connected-only failure gap left by E20. It evaluates 15 predeclared physical-graph cuts across AARNet, GÉANT 2012 and GARR 2012: 6 single-bridge failures, 6 minimal two-link nonbridge cut sets and 3 three-link cascades. **Disconnected original entry–target pairs count as zero coverage**; the result never renormalises demand to the surviving pairs.

- **20 seeds**, **100 evaluations per initial/post-event stochastic run**; 900 post-event runs and 108,000 total GA/BPSO/random fitness evaluations (including 180 original runs), plus 900 incumbent assessments.
- Frozen, restarted and safeguarded re-optimisation outcomes are reported separately from service reachability, whole-network fragmentation, greedy and exact optima.
- Run `python scripts/run_e21_partition_cascades.py` and `python scripts/run_e21_evidence_check.py`; see `E21_START_HERE.md` and `docs/E21_Bridge_Partition_and_Cascade_Methodology.md`.

**Strict limitation:** Historic source network connectivity is real; simulated link failures, routes, security roles and metrics are not measured ISP outages or field IDS deployments. A three-link partition that reduces reachability to 3/9 cannot be repaired merely by moving sensors.

## E22: risk-aware predeployment scenario scoring

E22 uses 6 training/8 held-out **simulated** disruption scenarios. It compares mean/lower-tail risk scoring with nominal and cost-matched GA/BPSO controls; full evidence and audit are in `results/E22_predeployment_risk/`. Run `python scripts/run_e22_evidence_check.py`; read `E22_START_HERE.md`.

## E23: minimax and hypothetical failure-weight sensitivity

E23 tests GA/BPSO **maximin (worst-case) placement** and probability-weighted objectives against random search and **cost-matched** nominal GA. It reuses E22's training/holdout event rules, but no held-out objective scores are used during placement optimisation. Assumed probabilities are only sensitivity parameters, **not observed link-failure frequencies**. The recorded 360 runs have exactly 600 raw scenario-coverage calculations each (216,000 total), plus separately counted exact references. See `E23_START_HERE.md`, `docs/E23_Minimax_and_Failure_Probability_Methodology.md` and `results/E23_minimax_probability/`.

```bash
python scripts/run_e23_minimax_probabilities.py --runs 15 --evaluations 100
python scripts/run_e23_evidence_check.py
```

**Limitations:** Original connectivity graphs are historical, while attacks, selected routes, outages, event likelihoods and IDS visibility assumptions are simulated. No physical network field validation is claimed.

## E24: distributionally robust predeployment placement

E24 extends the E23 hypothetical-probability study by optimising the *worst expected simulated coverage* over an L1/total-variation ball of plausible **assumed** six-scenario probability distributions. It tests GA at several uncertainty radii, a bridge-focused centre, BPSO, random search and nominal **cost-matched** baselines, then evaluates on eight held-out disruption scenarios. Five exact training oracles per topology validate the objective bounds. **405 stochastic runs** make **243,000 raw optimisation scenario-coverage calls**. The independent evidence checker and SciPy LP unit checks verify the results and finite-distribution inner optimisation.

```bash
python scripts/run_e24_distributionally_robust.py --runs 15 --evaluations 100
python scripts/run_e24_evidence_check.py
```

See `E24_START_HERE.md`, `docs/E24_Distributionally_Robust_Placement_Methodology.md`, and `results/E24_distributionally_robust/`. Results do not identify an optimal real-world failure distribution; they are simulated and depend on assumed event types.


## E25 external-topology generalisation and final research materials (19 November 2026)

- **E23 compatibility:** `scripts/run_e23_evidence_check.py` retains the full canonical E23 manifest recomputation, and additionally accepts the legacy `audit(output_root=...)` interface when an older E23 `failure_priors` manifest is present. Legacy structural-ledger verification is distinctly labelled and does not replace canonical E23 verification.
- **E25:** new, historically sourced NSFNET / CANARIE / JANET Backbone graphs, 6 new training scenarios + 8 different held-out scenarios per topology, five methods with 15 seeds, 225 stochastic runs and 135,000 primitive scenario evaluations. E25 source: `src/sensorplacement/ood_validation.py`, `scripts/run_e25_ood_validation.py`, `scripts/run_e25_evidence_check.py`.
- **Figures:** `results/E25_out_of_distribution/ood_generalisation.png` and `report/figures/*.png`.
- **Full long-form illustrated research dossier:** `report/COMP1805_Complete_Experimental_Research_Dossier.docx`, `.pdf` and `.md`.
- **Short LaTeX editorial draft:** `report/latex/COMP1805_Report_Working_Draft.tex`, `.pdf`, and the reference list `references.bib`. The LaTeX version compiles with `pdflatex` twice; it is not the lecturer's original .tex template because only a template PDF was available.
- **Presentation script:** `video/COMP1805_E01-E25_Four_Minute_Video_Script.md`. **Wiki example:** `wiki/COMP1805_E25_Weekly_Wiki_Entry.md`.
- **Integrity:** A clean archive extraction passed `python -m pytest -q` (163 tests), the canonical E23 audit, E24 audit and the independent E25 audit. Check your local paths, because `unzip -o` does not delete earlier untracked files.

The official module brief restricts generative AI to supporting **preparation** and requires the student's own substantive assessed work. All provided report/script/wiki text is an editorial working draft and should not be submitted unchanged; verify, explain and rewrite it independently.
