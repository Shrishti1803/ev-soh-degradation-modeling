# Continuous EV Battery State-of-Health (SOH) Degradation Modeling

Exploratory data auditing, longitudinal profiling, and preprocessing pipeline for modeling **continuous electric vehicle (EV) battery State-of-Health (SOH) degradation** under real-world ambient temperature variations.

---

## Repository Structure

```text
.
├── 01_inspect.ipynb                                      # Capacity test profiling, schema audit, and sequential test_number validation across all 9 vehicles
├── 02_inspect.ipynb                                      # Inspection of field telemetry, charging logs, and trip datasets
├── Preliminary Data Inspection Report EV Battery...pdf   # Dataset overview, schema breakdown, and preliminary audit findings
├── .gitignore                                            # Excludes large raw/processed data files (.parquet, .csv, .zip)
└── README.md                                             # Project overview and local setup instructions
```

---

## Local Setup & Data Placement

Raw `.parquet` files and compressed archives are excluded from version control via `.gitignore` to keep the repository lightweight.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Shrishti1803/ev-soh-degradation-modeling.git
   cd ev-soh-degradation-modeling
   ```

2. **Install dependencies:**
   ```bash
   pip install pandas pyarrow seaborn matplotlib jupyter
   ```

3. **Place dataset files locally:**
   Store the `.parquet` dataset directory locally on your machine and update the dataset path in `01_inspect.ipynb` / `02_inspect.ipynb` (currently configured to search recursively via `Path.home().rglob("*.parquet")`).

---

## Author & Research Context
* **Shrishti** ([@Shrishti1803](https://github.com/Shrishti1803)) — Undergraduate research project conducted under faculty mentorship, examining continuous, temperature-aware EV battery degradation trajectories from real-world fleet telemetry.