# LaTeX draft notes

**This PDF is a working editorial study draft, not an authorised assessed report.** The coursework uses an 1,800-word (including references) LaTeX submission, with student-authored substantive discussion and a 100–150 word **factual** AI reflection before references.

The provided draft compiles to an approximately **1,690-word searchable PDF** (word count from extracted PDF text, which may count symbols/figure labels differently). The student should rewrite and amend as needed to hit their exact target within the official template. The original coursework template was available only as a PDF, so this two-column `.tex` is a close-format demonstration, not the original template source.

To compile on a TeX installation:

```bash
cd report/latex
pdflatex -interaction=nonstopmode -halt-on-error COMP1805_Report_Working_Draft.tex
pdflatex -interaction=nonstopmode -halt-on-error COMP1805_Report_Working_Draft.tex
```

The bibliography is embedded in the `.tex` for environments without `bibtex`; `references.bib` is supplied for adapting to the lecturer's original bibliography style. Image paths are relative to the canonical project root. Do not move the `.tex` away from `report/latex` without changing `../../results/...` image references.

Replace the student identifiers and AI-reflection prompt with accurate personal content. Verify every claim against CSVs and the run logs; do not treat a synthetic path-coverage score as real IDS recall.
