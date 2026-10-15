# Live demonstration guide - Precision Irrigation PSO (SWM-17)

Short academic presentation (about 6 minutes plus questions). Presenter: Haneen Magdy. Everything shown comes from the existing notebook `Precision_Irrigation_PSO.ipynb`; no full experiment rerun is needed during the presentation.

> This repository is a presentation snapshot. Supporting `results/` and `figures/`
> files referenced below are available only in the full local project; the notebook
> retains its cached outputs for viewing.

> **What this project is, and is not.** It is an optimization study on a **synthetic** 12-zone instance (seed 4617) with a **modeled** irrigation system. It does **not** control irrigation hardware and uses **no** field-sensor data. Say this early.

## 0. Before the presentation (5 minutes, once)

1. Open the project folder in VS Code and open `Precision_Irrigation_PSO.ipynb`. The stored, verified outputs are the **cached** results (they were produced by one full clean execution and match `results/*.csv` and `figures/*.png`).
2. **Do not save the notebook after the live part** (saving would overwrite the verified outputs with your live session). If VS Code marks the file as modified, use *File > Revert File*.
3. Optional dry run of the live part (Section 3 below): about 1 minute.

## 1. Which outputs are cached and which are newly generated

| What you show | Where it comes from | Status |
|---|---|---|
| Tables and figures in Sections 11-17 (30 seeds, sensitivity, stress test, research question) | Stored notebook outputs, `results/*.csv`, `figures/*.png` | **Cached** (verified; 6 to 25 min of computing) |
| Instance, constraint tests, decoder test, one PSO run per variant (cells of Sections 5-8) | Run live | **Newly generated** (seconds) |
| The 30-seed comparison snippet in Section 3 below | Run live (10 to 30 s) and compared with the cached CSV | **Newly generated**, shown next to **cached** values |
| Reference optimum and dual lower bound (Section 9 cell) | Cached output; can be rerun live (about 1 minute) | Cached by default |

Always say aloud which one you are showing.

## 2. Presentation script

**Beginning (about 1.5 minutes): problem and model**

- "A farm has 12 crop zones. For each zone we choose how much water to pump and for how long: **24 continuous decision variables** (`w_i` in m^3 and `t_i` in hours). The cost is **water + crop stress + pumping energy**, all in USD, so the three terms can be added without tuning weights."
- "Constraints: total water budget, pump capacity, minimum soil moisture and per-zone limits (the workbook list), plus an infiltration limit and an operating window that I added to keep the physics consistent." Point to Section 6 of the notebook (equations) and the constraint table.
- "The workbook gives the structure but not the equations or data. They are **my modeling assumptions**, and the zones are **synthetic**, generated from the assigned seed 4617."
- Mandatory stress test: "available water reduced by 25%". Research question: "does higher inertia help maintain exploration under severe water scarcity?"

**Middle (about 3.5 minutes): method, feasibility, results**

1. *How PSO searches* (30 s). "Each particle is a candidate irrigation plan. It keeps its own best plan and knows the swarm's best. Velocity = inertia (keep going) + cognitive pull (own best) + social pull (swarm best). High inertia keeps the swarm spread out (exploration); low inertia makes it settle early (exploitation)."
2. *Penalty-only versus penalty + repair* (45 s). "Penalty-only PSO adds a large cost for violating constraints. Penalty + repair first passes each particle through a deterministic decoder that fixes minimum volumes, budget, flow and operating window, so every plan evaluated is feasible. The decoder does not call the objective, so budgets stay equal (30,000 evaluations per run)." Show Section 8 text and the decoder test output (20,000 random particles, all feasible).
3. *How feasibility is checked* (20 s). "Two separate implementations: a vectorised evaluator used by the optimizers, and a loop-based checker in natural units that audits every final plan. A run without a feasible plan is reported as infeasible, never hidden." Show the constraint-test table (Section 7) and the independent feasibility check table (Section 14).
4. *Baselines and why* (30 s). "Random search (unguided), random search with the same decoder (isolates the value of the swarm from the value of the decoder), and a greedy heuristic (fixes minimum volumes then fills zones by stress benefit per m^3, one evaluation). The reference optimum comes from convex programming and is certified by a dual lower bound."
5. *Main result* (60 s, cached). Show the Section 11 table and the convergence figure (Section 12). "Repaired PSO is feasible in 30/30 runs and about 1.6% above the optimum at the median; random search with the same decoder is 27% above; plain random search never found a feasible plan; penalty-only PSO is feasible in 21/30."
6. *Stress test* (30 s, cached). Section 15: "A 25% water cut raises the optimal cost by about 54%, almost all through crop stress; PSO stays reliable (30/30 feasible, median gap about 0.5%)."
7. *Research question* (45 s, cached). Section 16 figures (diversity by inertia, gap by inertia). "Higher inertia does keep the swarm exploring, but the extra exploration does not give better final plans: 0.9 equals 0.7, 1.1 is worse. Scarcity mainly reduces the cost of too much inertia."

**What to say if the greedy baseline matches or beats PSO (it does here, in the normal scenario)**

- "On this instance the greedy rule is **better than the median PSO run** in the normal scenario (1.17% versus 1.58% above the optimum; only 11 of 30 PSO runs beat it) and about equal under scarcity (16 of 30 runs beat it). I am reporting that as it is."
- "The instance is convex and a rule that knows the stress benefit per cubic metre is nearly optimal. PSO uses no such knowledge, finds the exact optimum in its best runs and handles a changed budget with unchanged code, but it costs 30,000 evaluations against one. PSO's added value here is generality, not a better typical result."
- "It could matter more for non-convex variants (discrete pump schedules, non-convex energy curves), which I did not test."

**Conclusion (about 30 seconds)**

- "Penalty + repair PSO is reliable and close to the certified optimum; plain penalty PSO fails by collapsing with a zone stuck at zero water; the greedy heuristic is competitive; and higher inertia maintains exploration but not quality. All findings are for one synthetic instance."

## 3. Running the notebook and the live part

### 3a. Full clean-kernel execution (not needed during the talk; 6 to 25 minutes depending on the CPU)

From a terminal in the project folder:

```
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=-1 Precision_Irrigation_PSO.ipynb
```

(In VS Code: *Restart* the kernel, then *Run All*.) This regenerates all figures and CSV files; the numbers are deterministic (seeds 4617 and 1000-1029).

### 3b. Fast live part (about 1 minute; measured preparation 3 s + 34 s for the snippet): restart the kernel and run only these cells, in order

Identify each cell by its section heading in the Markdown cell above it and the first line of code:

| Order | Section | First line of the code cell | Show |
|---|---|---|---|
| 1 | 1 | `import math` | (imports) |
| 2 | 2 | `WORKBOOK_PATH = Path("..") / ...` | Workbook row of Haneen Magdy: SWM-17, PSO, seed 4617 |
| 3 | 5 | `# ---- fixed modeling constants ...` | (instance generator) |
| 4 | 5 | `zone_table = pd.DataFrame({` | The 12-zone table (synthetic) |
| 5 | 5 | `def validate_instance(inst):` | Instance checks |
| 6 | 6 | `def flow_cap(inst):` | (objective and checker definitions) |
| 7 | 6 | `# Dimensional-consistency check ...` | Units check of the energy term |
| 8 | 7 | `def reference_plan(inst):` | Constraint tests: each broken constraint is caught |
| 9 | 8 | `def swarm_diversity(U):` | (PSO and baselines definitions) |
| 10 | 8 | `rng_dec = np.random.default_rng(11)` | Decoder makes 20,000/20,000 plans feasible; one run per PSO variant |
| 11 | 9 | `def reference_solution(inst, ...` | (reference and dual-bound definitions) |
| 12 | 10 | `N_RUNS = 30` | (run seeds 1000-1029) |

Then add **one new cell at the end** and run it (this is the **newly generated** 30-seed comparison, shown against the **cached** CSV):

```python
import time
t0 = time.time()
fresh = {m: [METHODS[m](instance_normal, s, budget=BUDGET, **PSO_DEFAULT) for s in RUN_SEEDS] for m in (PSO_P, PSO_PR)}
greedy = run_greedy(instance_normal)
cached = pd.read_csv("results/main_comparison_normal.csv").set_index("Method")
for m, res in fresh.items():
    ok = [r["J"] for r in res if r["feasible"]]
    print(f"{m:24s} FRESH: {len(ok)}/30 feasible, median J = {np.median(ok):.2f} | CACHED: {cached.loc[m, 'Feasible runs']}, median J = {cached.loc[m, 'Median J']:.2f}")
print(f"Greedy FRESH J = {greedy['J']:.2f} | CACHED = {cached.loc['Greedy heuristic (deterministic)', 'Median J']:.2f}")
print(f"{2 * N_RUNS} runs of {BUDGET:,} evaluations took {time.time() - t0:.1f} s")
```

**Expected output** (identical to the cached values, which demonstrates reproducibility): PSO (penalty): 21/30 feasible, median 1320.32; PSO (penalty + repair): 30/30 feasible, median 1081.55; greedy 1077.15. Runtime of roughly 10 to 30 seconds (measured: 33 s while another job was using the CPU).

Optional (adds about 1 minute): run the Section 9 cell `reference = {}` to show the reference optimum (1064.73 USD normal) next to its dual lower bound.

### 3c. Where to point in the cached outputs

| Message | Section / cell | What to point at |
|---|---|---|
| Fair comparison, feasibility and variability | Section 11, table cell (`def main_comparison`) | Feasible runs, median, std, best, worst, gap; PSO (penalty) is 21/30 feasible |
| Greedy competitiveness | Section 11, table after the rank test | "Runs better than greedy": 11 of 30 (normal) |
| Convergence | Section 12, first figure | Repaired PSO reaches about 5% gap within roughly 750 evaluations; penalty-only starts infeasible |
| Final plan | Section 14, six-panel figure | Active constraints at 100%; moisture above the minimum in every zone |
| Search behavior | Section 14, last figure | Swarm contracts, global-best jumps, diversity falls as J falls |
| Stress test | Section 15, allocation comparison figure | Water withdrawn from low-benefit zones; stress share rises from 37% to 70% |
| Research question | Section 16, diversity and gap figures and statistics table | Diversity grows with inertia; gap does not improve beyond 0.7 to 0.9 |
| Failure modes | Section 17, tables | Penalty-only stagnation (zone stuck at zero water), premature convergence, penalty-weight ablation |
| Audit | Section 20 | Every status is computed; "Checks failed: none" |

## 4. Limitations to state, and possible future work

- One synthetic instance and modeling assumptions (stress curve, friction law, prices); not field data; no hardware or sensor integration.
- Conclusions on inertia are for global-best PSO with constant inertia, absorbing walls and velocity clamping; p-values are descriptive and uncorrected.
- The decoder variant was introduced after a pilot on separate seeds (500-509).
- Future work: several instances or real field data; non-convex extensions (discrete pump schedules, rainfall and multi-day soil dynamics); other topologies and inertia schedules; comparison with a convex solver embedded as a baseline; a formal multiple-testing analysis.

## 5. Likely questions

- *Why does the penalty-only PSO fail?* Once a coordinate sits on its wall and the swarm has collapsed, no particle can leave it; in the infeasible runs a zone that needs water stays at zero (Section 17).
- *Is the reference optimum really optimal?* The model is convex, SLSQP converged from all starts, and an independent Lagrangian-dual lower bound equals the primal value to four decimals (Section 9; also re-derived with fresh code in `tests/test_results_consistency.py`).
- *Was the budget fair?* Every stochastic method uses 30,000 evaluations per run (reported in the tables); the decoder uses no evaluations; the greedy rule uses one and is reported as such.
- *Why trust the numbers?* All figures and tables come from one clean execution; `python -m pytest tests -q` recomputes the statistics from the per-run CSV files and reproduces stored runs from their seeds.
