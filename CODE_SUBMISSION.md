# COMP1805 SensorPlacement — Code and Evidence Submission

**Module:** COMP-1805-M01-2026-27 Natural Computing  
**Project:** Evolutionary Cybersecurity Sensor & Defensive-Control Placement  
**Scope:** E01–E25 code, automated tests, sourced topologies, reproducible recorded simulation evidence and audit scripts.

## Reproduce the code submission

On Windows with Git Bash (Python 3.12 or 3.13):

```bash
py -3 -m venv .venv
source .venv/Scripts/activate
python -m pip install -r requirements.txt
python -m pytest -q
python scripts/run_e23_evidence_check.py
python scripts/run_e24_evidence_check.py
python scripts/run_e25_evidence_check.py
```

### Latest recorded local validation (30 November 2026)

The code-and-evidence ZIP extracted into a separate directory was validated by the project author using a newly created virtual environment:

| Check | Reported result |
| --- | --- |
| Automated tests | **171 passed** in 52.05 s |
| E23 evidence audit | **PASS**, 360 runs, 216,000 scenario-coverage evaluations |
| E24 evidence audit | **PASS**, 405 runs, 243,000 scenario-coverage evaluations |
| E25 evidence audit | **PASS**, 225 runs, 135,000 scenario-coverage evaluations |
| Required ZIP entries | README.md, requirements.txt, src/, scripts/, tests/, data/topologies/, results/ present |

These are **user-recorded local results**, not an independently passing GitHub Actions workflow. The first GitHub Actions job failed before running any test steps. An archive-level integrity check (`python -m zipfile -t <archive.zip>`) was not included in the supplied test output.

## GitHub repository versus full local submission archive

This GitHub repository includes source, tests, small topology JSON files, reproducible simulation results and methodology documentation. The **full local submission archive** created on 30 November 2026 contains further large local data (the builder reported 556 files and about 1.1 GiB uncompressed, yielding approximately 458 MiB in ZIP form). That ZIP resides on the author's own Windows computer; it is **not uploaded to this repository**.

Original CIC-IDS2017 files are **excluded from Git by `.gitignore`**. Obtain them independently from the [Canadian Institute for Cybersecurity](https://www.unb.ca/cic/datasets/ids-2017.html), respecting dataset terms. Some empirical E12–E17 procedures depend on those originals; the committed E23–E25 simulation evidence audits do not require the large CSVs.

To publish the full ZIP on GitHub, use a **GitHub Release asset** rather than committing a 458 MiB blob (GitHub's ordinary file limit is smaller). Confirm the dataset redistribution conditions before attaching the bundled CSVs; otherwise release a version without those raw datasets and document their official download source.

## Separate assessed submissions

The **report**, **Moodle wiki activities** and **video** are submitted separately. No final report, wiki or video is a prerequisite for this code/evidence package's tests.

## Scientific interpretation boundaries

Historical Internet Topology Zoo connectivity underlies some topologies, but assumed security roles, paths, weights and disruptions are simulated. Local TCP-overlay observations and offline flow-level IDS classification do **not** establish physical deployment efficacy on a real provider network. See `ATTRIBUTION.md` and `docs/` for evidence provenance and methodological caveats.
