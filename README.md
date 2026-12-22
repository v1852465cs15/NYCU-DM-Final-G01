# NYCU Data Mining Final Project — Team G01

**Do Customer Transactions Improve Daily Stock Shortlists?**

Integrated report: `FinalProject_G01_report.pdf`. ACL editable source and figures: `FinalProject_G01_ACL_source.zip`. Supplied materials are preserved in `partA.zip`, `partB.zip`, `original_data.zip` and `PartC_original.pdf`.

## Data and attribution
FAR-Trans, Sanz-Cruzado Puig, Droukas and McCreadie (2024), University of Glasgow, https://researchdata.gla.ac.uk/1658/ , DOI 10.5525/gla.researchdata.1658, CC BY 4.0. These are anonymized public research data. Original archives are preserved; derived feature tables, target definitions and cohort selection are documented in the report. Source papers are cited in the report rather than redistributed here.

## Reproduce supplied Part B experiments
Create a project directory with this layout (move extracted folders if archive nesting differs):

```
project/
  partA/partA/final_project/   # train_data.csv, validation_data.csv, test_data.csv, stock_data.csv
  partA/original_data/original_data/  # asset_information.csv, close_prices.csv, transactions.csv
  partB/src/                 # config.py, data.py, run_all.py, ...
  partB/outputs/             # supplied tables, predictions, figures, models
```

Use Python 3.10+ in a fresh environment. `partB/requirements.txt` records versions; its `python>=3.10` line specifies the interpreter and must be omitted when passing package requirements to pip. Install numpy 2.4.3, pandas 2.2.3, scikit-learn 1.6.1, scipy 1.15.2, lightgbm 4.6.0, matplotlib 3.9.3 with a compatible interpreter. The historical version combination is preserved as supplied and was not newly installation-tested for this report.

From `project/partB/src`, run `python run_all.py` to reproduce supplied training and tables. This also evaluates test variants; use a fresh untouched period for future design claims. Archive source is preserved, not silently rewritten. Saved models/pickles are not necessary for reading results and were not loaded during report integration.

## Build and audit the report
Extract `FinalProject_G01_ACL_source.zip`, then run:

```
xelatex -jobname=FinalProject_G01_report main.tex
bibtex FinalProject_G01_report
xelatex -jobname=FinalProject_G01_report main.tex
xelatex -jobname=FinalProject_G01_report main.tex
```

Requires MiKTeX/TeX Live, XeLaTeX, Times New Roman and Microsoft JhengHei (or replace those font names with installed equivalents). Official supplied `acl.sty` uses preprint mode; margins/body size are preserved. The source bundle includes `audit_additions.json` with training-only Spearman associations and the three largest saved test errors, plus the earlier metric-verification artifacts. Audit scripts refer to the authoring workspace; adjust input paths if rerunning elsewhere.

## Evidence limits
The integration checks source data counts and saved prediction metrics. It does not newly retrain models, rerun permutation/SHAP experiments, or validate a profitable portfolio. Part C interval figures are reproduced from the supplied PDF, with their stated uncertainty and limitations. The three largest absolute probability errors were independently extracted and differ from the original economically severe examples; both are distinguished in the report. Six body pages maximum; references excluded. Presentation slides are a separate required submission and are not rebuilt in this change.

## Contributions of Each Member
- 515559007 馮昱祥: Abstract, Data Compilation, Table 1; integration.
- 314551160 林暉庭: Sections 1–3, Section 4; data processing.
- 315561001 黃少鋒: Section 5, Figure 1; model.
- 315561002 莊誌強: Section 6; evaluation.
- 315554053 邱育宏: Sections 7.1, 8.1, Tables 2, 4; comparisons.
- 315551146 吳宥駒: Section 7.2, Table 3; ablations.
- 315554001 杜洺鋒: Sections 8.2–9, Tables 5–7; case analysis.

AI usage. ChatGPT/Codex assisted code, drafting, numerical checks and ACL formatting.
