# Continuous EV Battery State-of-Health (SOH) Degradation Modeling

Exploratory data auditing, longitudinal profiling, and preprocessing pipeline for modeling **continuous electric vehicle (EV) battery State-of-Health (SOH) degradation** under real-world ambient temperature variations.

---

## Repository Structure

```text
.
├── 01_inspect.ipynb    # Capacity test profiling, schema audit, and sequential test_number validation across all 9 vehicles
├── 02_inspect.ipynb    # Inspection of field telemetry, charging logs, and trip datasets
├── .gitignore          # Excludes large raw/processed data files (.parquet, .csv, .zip)
└── README.md           # Project overview, dataset structure, and local setup instructions
```

---

## Dataset Overview

The underlying dataset consists of **41 `.parquet` files** covering **9 electric vehicles** (`Smart-1` through `Smart-6`, `iMiEV-1`, `iOn-1`, and `iOn-2`) across four operational categories:

| Category | File Count | Description |
| :--- | :---: | :--- |
| `capacity_tests` | 9 | Periodic battery capacity test campaigns conducted over each vehicle's lifetime |
| `trips` | 12 | Real-world driving telemetry logs |
| `charging` | 9 | Charging session records and electrical telemetry |
| `vehicle_or_other` | 11 | Auxiliary vehicle and operational logs |

### Key Data Audit Findings (`01_inspect.ipynb`)
* **Sequential Capacity Testing (`test_number`):** Verified across all 9 capacity test files that `test_number` (`1.0`, `2.0`, `3.0`, `4.0`) indexes **sequential capacity tests conducted on the same vehicle over time**, progressing monotonically with both `time_num` (MATLAB serial date) and `Odometer` (~56 km to ~27,392 km).
* **Environmental & Directional Coverage:** Individual test campaigns vary in ambient temperature (`Temp_Ambient`) and `test_direction` coverage—most runs log both charge/discharge directions (`[-1.0, 1.0]`), while select early or partial runs record a single direction (`[1.0]` or `[-1.0]`).

---

## Local Setup & Data Placement

Raw `.parquet` files and compressed archives are excluded from version control via `.gitignore` to keep the repository lightweight.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Shrishti1803/ev-soh-degradation-modeling.git
   cd ev-soh-degradation-modelling
   ```

2. **Install dependencies:**
   ```bash
   pip install pandas pyarrow seaborn matplotlib jupyter
   ```

3. **Place dataset files locally:**
   Store the `.parquet` dataset directory locally on your machine and update the dataset path in `01_inspect.ipynb` / `02_inspect.ipynb` (currently configured to search recursively via `Path.home().rglob("*.parquet")`).

---

## Authors & Collaboration
* Undergraduate research collaboration examining continuous, temperature-aware EV battery degradation trajectories from real-world fleet telemetry.