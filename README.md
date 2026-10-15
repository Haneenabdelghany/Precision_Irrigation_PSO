# Precision Irrigation with Particle Swarm Optimization

This is a Swarm Intelligence mini-project (SWM-17). It studies how to share a limited amount of irrigation water between **12 crop zones**. The goal is to find a plan that costs as little as possible while following the water and pump limits.

**Important:** This is a computer simulation using made-up, reproducible farm data. It does not use real sensors or control a real irrigation system.

## The idea, step by step

1. **Describe the farm.** Each of the 12 zones has its own starting soil moisture, water needs, and limits. The example data is generated with a fixed random seed (4617), so it can be generated again.
2. **Choose an irrigation plan.** For every zone, the program chooses how much water to pump and how long to irrigate. That makes 24 numbers to choose in total.
3. **Measure the cost.** A plan has three costs, all measured in US dollars: the water used, crop stress caused by too little water, and pumping energy. A lower total is better.
4. **Check the rules.** A valid plan must stay within the total water budget, pump and flow limits, zone limits, soil-moisture limits, and the available irrigation time. A cheap plan is not useful if it breaks these rules.
5. **Search with PSO.** Particle Swarm Optimization (PSO) tries many candidate plans, called *particles*. Each particle learns from its own best plan and the best plan found by the whole group (the *swarm*).
6. **Compare two ways to handle invalid plans.** One version adds a large penalty to plans that break the rules. The other version also *repairs* candidate plans so that the plans it evaluates are valid.
7. **Compare with other methods.** The notebook also tries random search, random search with repair, and a simple greedy rule. It calculates a reference best value to show how close each method gets.
8. **Test reliability.** Each method is run with 30 different random seeds. The project also changes PSO settings, cuts the water budget by 25%, and asks whether more swarm exploration gives better answers.

## What did the project find?

- PSO **with repair** found a valid plan in all 30 runs in both the normal and reduced-water cases. In the normal case, its middle result was about **1.6% above the reference best cost**; under the 25% water cut, it was about **0.5% above**.
- The water cut raised the reference best cost from about **$1,065 to $1,638**, mainly because crops experienced more water stress.
- The greedy rule was **slightly better than the middle PSO run** in the normal case. PSO is not claimed to win every comparison.
- More exploration kept the swarm spread out for longer, but did **not** always lead to a better final plan.

These findings describe this **one simulated farm**, not real-world farm performance. For the full methods and results, read the [PDF report](./Precision_Irrigation_PSO_Report.pdf).

## How to explore the project

1. Open [the notebook](./Precision_Irrigation_PSO.ipynb) in VS Code or Jupyter.
2. Read it from top to bottom. Its sections explain the farm data, the cost and rules, PSO, the comparisons, the graphs, and the final conclusions.
3. Look at the saved outputs first; you **do not need to run the notebook** to see the results. On cost graphs, lower is better. On feasibility results, a valid plan is one that follows every rule.
4. If you are presenting the work, follow the [live demo guide](./LIVE_DEMO.md). It explains which results are saved and which short examples can be run live.

## Files and running it yourself

The **private GitHub repository is a presentation snapshot**: it contains only the notebook, this README, the PDF report, and the live demo guide. The complete local project also has `requirements.txt`, `results/`, `figures/`, tests, report-building code, and the assignment workbook in the parent folder. **The GitHub snapshot alone is not enough to reproduce the experiment.**

If you have the **complete local project**, use Python 3.10 or newer. In a terminal in this folder on Windows:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m pytest tests -q
```

To regenerate all notebook results, run the notebook from its first cell in VS Code or Jupyter. A full run can take **6 to 25 minutes**. From a terminal, the equivalent command is:

```powershell
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=-1 Precision_Irrigation_PSO.ipynb
```

Close any open editor copy of the notebook before using that command, so an older open copy cannot overwrite the new outputs. Running the notebook writes graphs to `figures/` and tables to `results/`. To rebuild the PDF report after a full run, use `python report/build_report.py`.

The original assignment lists the project structure, but it does not supply real farm measurements or all the equations. Those are documented modeling choices in the notebook. Do not use the simulated plan to make real irrigation decisions.
