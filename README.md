# Modeling Braking Disturbance and Merging Events In Response to Variable Driver Aggression Levels

This repository contains the microscopic traffic simulation and interactive HTML5 visualizer used to evaluate freeway merge cut-off disturbances across **0% (Human Baseline)**, **50% CAV**, and **100% CAV** penetration rates under three communication modes (**Ideal V2V**, **Degraded V2V**, and **ACC-Only**).

All 525 simulation runs are **fully deterministic** via fixed per-case random seeds (`np.random.default_rng`), ensuring exact reproduction of all figures and tables in the report.

---

## 1. Prerequisites & Environment Setup

Requires **Python 3.9+** and **JupyterLab** (or Jupyter Notebook / Google Colab).

```bash
# Clone the repository
git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
cd <your-repo-name>

# Create and activate a virtual environment
python3 -m venv .venv
source .venv/bin/activate        # macOS / Linux
# .venv\Scripts\activate         # Windows PowerShell

# Install required packages
pip install numpy pandas jupyterlab ipython
```

---

## 2. Running the Simulation

Launch the notebook in JupyterLab:

```bash
jupyter lab simulation.ipynb
```

Run all cells (**Run → Run All Cells**). The notebook executes all **525 runs** (75 baseline + 450 CAV runs) and renders the 4-tab interactive visualizer directly in the cell output.

---

## 3. Reproducing Tables

* **Table 1 (Calibrated Driver Behavior Parameters):** Defined in `LEVEL_PARAMS` (Section 1 of the notebook) for Levels 1–5 (free-flow speed $u_f$, initial braking $b_{\text{init}}$, cut-off gap, and time-gap distributions).
* **Table 2 (Weibull Response Braking Deceleration):** Defined in Section 1 (`WEIBULL_LOC = 2.72`, `WEIBULL_SCALE = 2.18`, `WEIBULL_SHAPE = 2.50`).
* **Aggregate Statistical Summary Table (35 Scenarios):** Open **Tab 2 (`2. Statistical Summary & Charts`)** in the interactive output.
* **Full 525-Case Results Table:** Open **Tab 3 (`3. Cases Explorer Table`)** and filter by Penetration, Comms Mode, or Aggression Level.

To export the generated tables to CSV, run the following in a new cell at the bottom of the notebook:

```python
pd.DataFrame(level_summary).to_csv("table_aggregate_summary.csv", index=False)
df_all.to_csv("table_all_525_cases.csv", index=False)
```

---

## 4. Reproducing Figures

All charts render on HiDPI canvases (`2x` export scale) with built-in PNG download buttons:

* **Summary Comparison Charts (`summary_charts.png`):**
  1. Open **Tab 2 (`2. Statistical Summary & Charts`)**.
  2. Click **Download Charts** to save the 3-panel comparison (Mean Crash Level, Delay per Vehicle, and Collision Probability across Levels 1–5).
* **Time-Space ($x$-$t$) & Speed-Time ($v$-$t$) Trajectories (`trajectories_xt_vt.png`):**
  1. Open **Tab 4 (`4. Trajectories (x-t & v-t)`)**.
  2. Select the desired **Compare Level** (`Level 1`–`Level 5`) and **Right Panel Scenario** (e.g., `100% CAV — Ideal V2V`, `Degraded V2V`, `ACC-Only`, or `50% CAV` variants).
  3. Click **Download Trajectories**.
* **Merge & Cut-Off Visualizations:**
  1. Open **Tab 1 (`1. Live Case Animator`)**.
  2. Select **Penetration**, **Comms**, **Level**, and **Case**, then use **Jump to Cut-Off** or the **Time** slider to inspect specific timestamps.

---

## 5. Experiment Matrix & Determinism

| Configuration | Penetration | Communication Modes | Levels | Runs / Level | Total Runs |
| :--- | :---: | :--- | :---: | :---: | :---: |
| **Human Baseline** | 0% | `baseline` | 1–5 | 15 | 75 |
| **Mixed CAV** | 50% | `ideal`, `degraded`, `acc_only` | 1–5 | 15 | 225 |
| **Full CAV** | 100% | `ideal`, `degraded`, `acc_only` | 1–5 | 15 | 225 |
| **Total** | | | | | **525** |

* **Seed Formula:** `seed = pct_int * 100000 + mode_offset * 30000 + level * 10000 + case_id`
* **Frame Recording:** Animation and trajectory frames are recorded for `Case_ID == 0` at 0.5 s intervals (`DT = 0.25 s`, `step % 2 == 0`).
