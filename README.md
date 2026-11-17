# COMP1805 — Cybersecurity Sensor & Defensive-Control Placement

**Current development stage: E01 (dataset selection, reproducible graph/scenario generation, validation and diagram).**

The old COMP1805 NIDS feature-selection implementation has been superseded. This is a separate project from COMP1818 EvoNIDS.

## Dataset

- **Internet Topology Zoo**, specifically the historical **Abilene** backbone topology (`2005_02`).
- 11 nodes, 14 undirected links, with real city labels and geographic coordinates.
- `data/topologies/Abilene_derived.json` is a compact documented *adaptation* from the original GraphML topology (not a measured attack dataset).
- The simulated entry nodes, high-value targets, potential paths and path weights are NOT present in the dataset and are NOT observed attacks.
- Original: https://github.com/mroughan/InternetTopologyZoo
- Dataset archive: https://doi.org/10.25909/30153949
- Underlying paper: Knight, S., Nguyen, H.X., Falkner, N., Bowden, R. and Roughan, M. (2011) 'The Internet Topology Zoo', *IEEE Journal on Selected Areas in Communications*, 29(9), pp. 1765–1775. https://doi.org/10.1109/JSAC.2011.111002
- Data repository licence: **CC BY 4.0**. Attribution and transformations documented in `ATTRIBUTION.md`.

## Project structure

```text
COMP1805_SensorPlacement/
  data/topologies/Abilene_derived.json
  src/sensorplacement/{topology,scenario,visualization}.py
  scripts/run_e01.py
  tests/test_e01.py
  results/E01/{scenario.json,paths.csv,topology.png}
  requirements.txt
  ATTRIBUTION.md
```

## Setup (Windows / PowerShell)

```powershell
cd COMP1805_SensorPlacement
py -3 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pytest -q
python scripts/run_e01.py
```

## Setup (Linux / macOS)

```bash
cd COMP1805_SensorPlacement
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pytest -q
python scripts/run_e01.py
```

### Example configurable scenario

```bash
python scripts/run_e01.py --entries "Seattle,New York" --targets "Atlanta,Houston" --budget 2 --max-paths-per-pair 6 --example-sensors "Denver,Kansas City"
```

### External GraphML/GML networks

You can use other graphs from the Topology Zoo. Provide `--topology data/topologies/example.graphml` and real node ID/label sets via `--entries` and `--targets`. For an imported graph with no label, use its node IDs. `--example-sensors` must also be updated. The script requires a connected graph; analyse disconnected components separately and state the decision in your methodology.

## Current scope / future experiments

E01 contains **no evolutionary algorithm** and does **not** claim a measured detection rate. It validates the dataset and demonstrates one hypothetical sensor configuration. Later E02–E06 will add random, degree-based, greedy, BPSO and GA comparisons with equal fitness evaluation budgets and repeated random seeds. Graph size and sensor budgets will be varied after the core formulations are validated.

### Objective for later experiments

Maximise `coverage(S) = sum(weight_p for paths intersecting S)` subject to `S ⊆ eligible_nodes` and `|S| ≤ sensor_budget`. Path weights sum to 1. Entrypoints and protected assets are excluded from placement to avoid trivial solutions. E01 includes a tested coverage evaluator.

### Academic integrity

This is a learning and experiment-preparation scaffold. The assessment permits AI only for preparation/support. Understand and adapt the code, independently run and verify experiments, and write your own assessed analysis, interpretation and report.
