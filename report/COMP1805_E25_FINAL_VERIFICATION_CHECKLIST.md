# COMP1805 E25 — local handover checklist

- [ ] Extract onto the **same** `COMP1805_SensorPlacement` working tree after safeguarding local changes.
- [ ] Re-run `python -m pytest -q`. Archive clean-environment reference: **163 passed**.
- [ ] Re-run `python scripts/run_e23_evidence_check.py` and verify canonical `PASS`.
- [ ] Re-run `python scripts/run_e24_evidence_check.py` and verify canonical `PASS`.
- [ ] Re-run `python scripts/run_e25_evidence_check.py` and verify 225 runs / 135,000 scenario evaluations.
- [ ] If old untracked `test_e23_failure_priors.py` remains in the local tree, test it. The updated audit accepts `output_root` in legacy cases, but the project's distributed test suite cannot certify arbitrary untracked files on the local computer.
- [ ] Review `report/COMP1805_Complete_Experimental_Research_Dossier.pdf` against raw CSV records. It is a **study dossier**, not an assessed submission.
- [ ] Review `report/latex/COMP1805_Report_Working_Draft.pdf` and adapt the `.tex` to the **actual lecturer-provided LaTeX template** where available.
- [ ] Write an accurate first-person AI reflection (100–150 words) about actual tools and verification, before references.
- [ ] Rewrite the substantive coursework narrative independently; the official brief prohibits AI-generated assessed analysis.
- [ ] Record a 3–5 minute video using the **actual program running** on your machine.
- [ ] Rewrite/verify the E25 wiki example (~150 words), cite a primary paper and attach a genuine experiment graph.
- [ ] Keep local original CIC-IDS2017 CSVs / trained models private, not in a code archive. Do not describe the localhost overlay as live physical-network validation.
- [ ] Submit selectable-text PDFs and code as required, before the **Monday 23 November 2026, 17:00 UK** deadline.
