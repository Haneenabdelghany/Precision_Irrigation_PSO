# Precision Irrigation Allocation Across Crop Zones (PSO) - SWM-17

Swarm Intelligence mini-project for Haneen Magdy (project SWM-17, Particle Swarm Optimization, instance seed 4617).
The primary deliverable is the executed notebook `Precision_Irrigation_PSO.ipynb`.

> This private repository is a presentation snapshot: it contains the executed notebook,
> this README, `LIVE_DEMO.md`, and the PDF report only. The workbook, dependency list,
> source scripts, tests, figures, and result CSVs mentioned below remain in the local
> project and are not included here. Reproducing the experiment requires those files.

## Deliverables

| Path | Purpose |
|---|---|
| `Precision_Irrigation_PSO.ipynb` | **Primary deliverable.** Assignment verification, model, PSO, baselines, 30-seed experiments, sensitivity, stress test, research question, audit |
| `Precision_Irrigation_PSO_Report.pdf` | 4-6 page technical report (numbers read from `results/*.csv`) |
| `Precision_Irrigation_PSO_Report.docx` | Editable version of the same report (page count of the .docx is not verified; the PDF is the reference) |
| `LIVE_DEMO.md` | Live-demonstration guide: presentation script, which cells to run, cached versus newly generated outputs |
| `report/build_report.py` | Rebuilds the report (PDF and DOCX) from `results/*.csv` and the notebook's definition cells |
| `requirements.txt` | Python dependencies |
| `tests/` | Automated tests (model, constraints, reproducibility, independent re-checks of the result files, report) |
| `figures/`, `results/` | 16 figures (PNG) and the tables (CSV) written by the notebook |

The original workbook `../Swarm_Intelligence_48_Student_Mini_Projects (1).xlsx` is only read (never modified) in Section 2 of the notebook.

## Setup

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Python 3.10 or newer is required (the stored outputs were produced with Python 3.11.9, numpy 2.4.6, scipy 1.17.1, pandas 3.0.6, matplotlib 3.11.2).

## Run the notebook

Open the notebook in VS Code or Jupyter, select a Python 3 kernel and run all cells from the top, or from a terminal in this folder:

```
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=-1 Precision_Irrigation_PSO.ipynb
```

The `--ExecutePreprocessor.timeout=-1` option is required: single cells run for more than a minute and the default limit is 30 s. A full run takes 6 to 25 minutes depending on the CPU and its load (measured: 6, 11 and 25 minutes). All randomness is seeded (instance seed 4617, run seeds 1000 to 1029), so a re-run reproduces the stored numbers. Figures and tables are regenerated into `figures/` and `results/`.

If the notebook is open in VS Code, close it without saving (or revert it) before and after the command line run; saving an older in-memory copy over the executed file removes the stored outputs.

## Tests

```
python -m pytest tests -q
```

The tests need the executed notebook, `results/` and `figures/`. They execute the notebook's definition cells, recompute the summary statistics from the per-run CSV files, re-derive the instance, objective, constraints, reference optimum and a dual lower bound with independent code, reproduce stored runs from their seeds, and check the report and demo guide. A skipped test is not a pass: the expected result is `0 skipped`.

## Report

```
python report/build_report.py
```

writes `Precision_Irrigation_PSO_Report.pdf` and `.docx` (run it after the notebook; it prints the PDF page count).

## Scope and honest limitations

- The workbook specifies the structure (12 zones, 24 variables, objective terms, constraints, stress test) but not the physical equations or data. All equations and the synthetic zone data are documented modeling assumptions (notebook Sections 4 to 6). The model does not control real irrigation hardware or use field-sensor data.
- PSO is implemented in two constraint-handling variants (static penalty; penalty plus a feasibility-restoring decoder) and compared with random search, random search with the decoder and a greedy heuristic. On this instance the greedy heuristic is competitive with PSO (see Section 11 and the report). A convex-programming reference optimum, certified by a Lagrangian-dual lower bound, is used to measure optimality gaps.
- Results are for one synthetic instance and are not evidence of performance on real farms.
