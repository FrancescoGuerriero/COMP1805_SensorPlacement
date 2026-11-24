# E11 — Verified evidence table (data selection; NOT interpretation)

All values below were transcribed programmatically from the retained CSV files. They are simulated weighted-path coverage, **not** IDS accuracy. The reader must verify the source CSV and its experimental protocol.

## E07 nominal coverage — 100 calls / stochastic run, n=30

| Topology | Nodes / edges | Eligible, k | Paths | Feasible subsets | GA mean ± SD | BPSO mean ± SD | Random mean ± SD | Greedy | Exact | Greedy evaluations |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Aarnet | 19 / 24 | 13, 3 | 64 | 286 | 88.19% ± 1.99 pp | 88.54% ± 1.90 pp | 87.86% ± 2.23 pp | 89.17% | 89.17% | 36 |
| Geant2012 | 40 / 61 | 34, 2 | 72 | 561 | 81.19% ± 8.84 pp | 80.97% ± 7.96 pp | 74.87% ± 8.89 pp | 88.43% | 88.43% | 67 |
| Garr201201 | 61 / 75 | 55, 2 | 72 | 1485 | 88.08% ± 6.69 pp | 86.65% ± 6.59 pp | 82.63% ± 6.28 pp | 93.45% | 93.45% | 109 |

Source: `results/E07_larger_topologies/summary.csv` and `manifest.json`. Greedy and exact enumeration **do not share the 100-call budget**, and exact costs equal feasible subset counts.

## E09 independent seed confirmation (81805–81834)

| Topology | Configuration | Mean normal coverage | SD (pp) | Mean worst failure coverage | SD worst failure (pp) | Calls per run |
|---|---|---:|---:|---:|---:|---:|
| Aarnet | GA_reference | 88.14% | 1.82 | 69.35% | 4.10 | 100 |
| Aarnet | GA_crossover095 | 88.26% | 1.80 | 70.02% | 3.67 | 100 |
| Aarnet | BPSO_reference | 87.92% | 2.07 | 69.56% | 3.81 | 100 |
| Aarnet | random_search | 87.19% | 2.59 | 68.53% | 4.01 | 100 |
| Geant2012 | GA_reference | 82.52% | 7.43 | 37.96% | 4.39 | 100 |
| Geant2012 | GA_crossover095 | 82.71% | 6.76 | 37.67% | 4.54 | 100 |
| Geant2012 | BPSO_reference | 80.93% | 10.47 | 38.30% | 4.06 | 100 |
| Geant2012 | random_search | 75.30% | 11.22 | 30.51% | 12.48 | 100 |
| Garr201201 | GA_reference | 88.97% | 5.18 | 37.70% | 7.29 | 100 |
| Garr201201 | GA_crossover095 | 87.05% | 6.28 | 40.77% | 5.06 | 100 |
| Garr201201 | BPSO_reference | 87.15% | 7.68 | 38.90% | 6.91 | 100 |
| Garr201201 | random_search | 80.72% | 4.80 | 22.44% | 19.59 | 100 |

Source: `results/E09_seed_robustness/summary.csv`. The failure metric removes one deployed sensor without replacement and is **post hoc**, not the GA/BPSO fitness.

## GARR nominal versus robustness exact references

| Reference | Normal coverage | Worst-case coverage after one failure | Sensors |
|---|---:|---:|---|
| exact_nominal | 93.45% | 36.71% | 49;55 |
| exact_robustness | 84.35% | 49.55% | 10;55 |

Source: `results/E09_seed_robustness/deterministic_references.csv`. The two exact reference solutions maximise **different objectives**. That distinction must be explained by the student.

## Suggested calculation prompts

- Verify absolute changes in **percentage points**, not percent relative changes.
- For each experiment, ask whether the effect exceeds typical run-to-run variability and whether the comparison is paired.
- Explain why 100 fitness calls do not make run time identical across methods.
- State that only three network topologies and one scenario per topology were examined.
