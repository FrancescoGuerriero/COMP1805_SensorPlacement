# E11 — Video demonstration storyboard (target 4:15, not a narration script)

The brief requires a **3–5-minute video**. This is a planning checklist. Use your own explanations; do not read AI-authored report prose.

| Time | Show on screen | Explain in your own words | Evidence |
|---|---|---|---|
| 00:00–00:35 | Project title + graph | What allocation problem is solved; difference between real links and simulated attack paths | `results/E01/topology.png` |
| 00:35–01:20 | Code: scenario and BPSO/GA functions | Binary representation, fixed budget, objective evaluation, constraint repair | `src/sensorplacement/{scenario,bpso,ga}.py` |
| 01:20–02:05 | Baseline and E07 table | Why random, greedy, exact oracle and equal-budget GA/BPSO are needed | `results/E07_larger_topologies/summary.csv` |
| 02:05–02:45 | Graph of GA/BPSO budget or sensitivity | What changed with evaluations or with one parameter, and what cannot be concluded | `results/E07_budget_comparison/Geant2012_budget_sensitivity.png` / E08 figure |
| 02:45–03:35 | Sensor-failure trade-off | Compare nominal versus robustness objectives and note post-hoc failure measurement | `results/E09_seed_robustness/coverage_robustness_tradeoff.png` |
| 03:35–04:15 | Terminal tests + brief limits | Reproducibility evidence; topologies historic, attack model simulated, 3 scenarios only | `python -m pytest -q` and E10 audit |

## Recording checklist

- Record from the actual VS Code project in Git Bash; avoid displaying passwords, tokens, home-directory usernames or unrelated coursework.
- Run tests before recording. If a test fails, do not cut it out and falsely claim it passed.
- Keep all visual text readable and avoid overly small code screenshots.
- State units: percent weighted simulated-path coverage, percentage points, and fitness evaluations.
- Do not describe performance as real-world intrusion-detection accuracy.
- Export to the format specified on Moodle, review sound, and verify playback and actual duration.
- Check submission method and file limits on Moodle.
