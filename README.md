# AppliedDataScience Project: SpaceX Falcon Landing Prediction

[![Tests & Code Quality](../../actions/workflows/tests.yml/badge.svg)](../../actions/workflows/tests.yml)
[![Documentation](../../actions/workflows/docs.yml/badge.svg)](../../actions/workflows/docs.yml)
[![Python 3.11](https://img.shields.io/badge/python-3.11-blue.svg)](https://www.python.org/downloads/)
[![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)

Predicting, from information available **before launch**, whether a Falcon 9 first stage will
land successfully. The repository holds the original lab notebooks, a refactored `src/` package
with tests and CI, and a corrected, cross-validated re-evaluation of the modelling result.

## Data provenance

**All datasets in this repository are course data.** They are provided by the *IBM Applied Data
Science Capstone* course (Coursera / IBM Skills Network). They are **not** original research data
— they were not collected, curated, or owned by this project's author, and every conclusion below
is bounded by whatever the course sampled.

| Dataset | Source |
| --- | --- |
| `dataset_part_1.csv` … `dataset_part_3.csv` (90 launches, 17 inputs + `Class`) | `https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBM-DS0321EN-SkillsNetwork/datasets/` |
| SpaceX launch records | SpaceX Launch API, retrieved during the course |
| Launch-site / coastline geometry | course-provided GeoJSON and HTML tables |
| SQL exercises | course-provided SQLite database |
| Stock series (`visualizing_stock_data.ipynb`) | `yfinance` / Yahoo Finance, retrieved during the course |

---

## The prediction problem and solution

### 1. The problem

SpaceX reuses Falcon 9 first stages; most other providers expend them. Reuse is what makes a bid
near **$62M** possible against roughly **$165M+** for an expendable launch. Whether a booster
lands is therefore a direct cost question — if landing success can be predicted before launch, a
bidder can price a mission with less uncertainty.

### 2. Task definition

Binary classification: predict `Class` (1 = landed, 0 = failed) from pre-launch features.

| | |
| --- | --- |
| **Inputs (16 raw)** | `FlightNumber`, `Date`, `BoosterVersion`, `PayloadMass`, `Orbit`, `LaunchSite`, `Flights`, `GridFins`, `Reused`, `Legs`, `LandingPad`, `Block`, `ReusedCount`, `Serial`, `Longitude`, `Latitude` |
| **Target** | `Class` — 1 = successful landing |
| **Excluded** | `Outcome` — the realised landing result. It is a *perfect* function of `Class` (every `True *` row is `Class=1`, every `False *`/`None *` row is `Class=0`, zero overlap across all 90 rows) and is only known after the flight. Keeping it lets a model read the answer. The notebook asserts this before any modelling. |
| **Sample size** | **90 launches**, 60 success / 30 failure (66.7% base rate) |
| **After encoding** | 173 columns (one-hot expansion of `Date`, `Serial`, `LandingPad`, `Orbit`, `LaunchSite`, `BoosterVersion`) |

### 3. Why this is non-trivial

1. **Small *n*.** 90 rows means a 20% test split is 18 observations. One row moves accuracy by 5.6
   percentage points, so single-split scores are unstable and easy to over-read.
2. **High cardinality.** 16 inputs expand to 173 one-hot columns against 72 training rows
   (*p* ≈ 2.4·*n*), which drives most of the observed variance.
3. **Asymmetric error cost.** A *false positive* — predicting a landing that then fails — is far
   more expensive than a false negative. It is the error that loses a booster.
4. **Class imbalance.** At 60:30, a degenerate "always predicts success" classifier already scores
   **0.667 accuracy and 1.000 recall**. Recall alone therefore carries almost no information;
   precision against the 0.667 base rate is the meaningful signal.
5. **The answer is sitting in the data.** `Outcome` encodes the outcome exactly, so the first task
   of any honest analysis is to remove it — otherwise a perfect score means nothing.

### 4. Pipeline

| # | Stage | Implementation |
| --- | --- | --- |
| 1 | **Collection** | SpaceX Launch API + HTML table scraping → CSV (`notebooks/original/jupyter-labs-spacex-data-collection-api.ipynb`, `extracting_data_task.ipynb`) |
| 2 | **Wrangling** | Median imputation for numeric, mode for categorical, payload binning, one-hot encoding (`labs-jupyter-spacex-Data-wrangling.ipynb`) |
| 3 | **EDA** | SQL aggregation over SQLite; category breakdowns (`jupyter-labs-eda-sql-coursera_sqllite.ipynb`, `edadataviz.ipynb`) |
| 4 | **Geospatial** | Folium maps of launch sites against coastline, cities, railways, highways (`lab_jupyter_launch_site_location.ipynb`) |
| 5 | **Preprocessing** | `ColumnTransformer` (impute → scale for numeric, impute → one-hot for categorical) placed **inside** `GridSearchCV`, so it is refit for every inner *and* outer fold — split first, nothing fitted on held-out rows |
| 6 | **Modelling** | Five model families, each with a valid hyperparameter grid under inner 5-fold grid search |
| 7 | **Evaluation** | Outer stratified 5-fold cross-validation → `mean ± std` |
| 8 | **Reporting** | Conclusion, limitations, recommendation (`corrected_model_evaluation.ipynb`) |

### 5. Model selection rationale

Five families span genuinely different inductive biases, so agreement between them is
informative:

| Family | Model | What it tests |
| --- | --- | --- |
| Linear | Logistic Regression | whether a linear boundary suffices |
| Margin-based | SVM | whether a kernel helps at small *n* |
| Axis-aligned | Decision Tree | whether threshold splits on individual features work |
| Ensemble | Random Forest | whether variance reduction from bagging helps |
| Instance-based | KNN | whether local neighbourhood structure carries the signal |

Grid search with **cross-validation** rather than a single split, because at *n* = 90 a single
split cannot distinguish these models — the ranking below the top slot is not statistically
separable with the data available.

### 6. Evaluation strategy

- **Nested stratified 5-fold CV.** The inner loop selects hyperparameters; the outer loop
  estimates performance on folds the search never saw. This is what makes the reported number an
  estimate rather than a fit statistic.
- **F1 as the primary metric**, with precision, recall, and accuracy alongside. Accuracy is
  inflated by the 66.7% base rate; F1 balances the false-positive cost against recall.
- **All preprocessing lives inside the searched estimator.** Imputation, encoding, and scaling are
  in a `ColumnTransformer` inside the `Pipeline` that `GridSearchCV` fits, so they are refitted on
  each inner training fold and each outer training fold. Fitting them once up front — as the
  original lab notebook did — leaks held-out statistics and inflates every downstream score.
- **Two holdouts are not comparable.** The original split is unstratified (14 success / 4 failure,
  trivial baseline **0.778**); the comparison split here is stratified (12 / 6, baseline
  **0.667**). Different rows, different baselines — the notebook prints both explicitly.

---

## Results

Nested stratified 5-fold cross-validation, `mean ± std` across 5 outer folds
([`corrected_model_evaluation.ipynb`](corrected_model_evaluation.ipynb)):

| Model | Accuracy | Precision | Recall | **F1** |
| --- | --- | --- | --- | --- |
| **Random Forest** | **0.862 ± 0.041** | 0.853 ± 0.042 | **0.960 ± 0.049** | **0.902 ± 0.030** |
| SVM | 0.848 ± 0.064 | **0.857 ± 0.086** | 0.940 ± 0.049 | 0.893 ± 0.042 |
| Logistic Regression | 0.834 ± 0.089 | 0.846 ± 0.102 | 0.940 ± 0.049 | 0.886 ± 0.055 |
| KNN | 0.806 ± 0.067 | 0.829 ± 0.062 | 0.896 ± 0.070 | 0.859 ± 0.052 |
| Decision Tree | 0.693 ± 0.087 | 0.719 ± 0.070 | 0.893 ± 0.070 | 0.795 ± 0.059 |

**Best model:** Random Forest — `max_depth=10`, `min_samples_split=2`, `n_estimators=100`,
**F1 0.902 ± 0.030** (parameters from an explicit refit on all 72 training rows, not from a
single outer fold).

**Answer to the prediction question:** yes, landing success is predictable from pre-launch
features with useful but imperfect skill — but the top four models sit within ~0.04 F1 of each
other, and at *n* = 90 those gaps are inside the noise. Treat them as roughly equivalent.

**Where the original `1.000` came from:** the `Outcome` column was still in the feature matrix,
the scaler was fitted on all 90 rows before the split, and the number came from a single 18-row
holdout. Removing `Outcome` alone collapses the score — it was never a measure of difficulty.

### Limitations

1. **Recall of 1.000 does not mean "never predicts failure".** Recall is `TP / (TP + FN)`, so it
   only says no actual success was labelled a failure. On the stratified holdout Logistic
   Regression, Random Forest and KNN each produced **3 true negatives and 0 false negatives** —
   they *do* predict failure, and those predictions were correct. What it hides is that they
   classify generously: 3 of the 15 rows they called "success" were failures (false positives).
   Precision (0.800–0.857 against the 0.667 base rate) is the informative number, and for a cost
   model a false positive is the expensive error.
2. **173 features vs. 72 training rows.** *p* ≈ 2.4·*n* — the dominant source of the ±0.030 to
   ±0.089 spread across models.
3. ***n* = 90.** Confidence intervals overlap heavily; the ranking below the top slot is not
   statistically separable with this much data.
4. **Class imbalance 60:30** inflates accuracy; F1 and per-class precision are reported instead.
5. **`Date` is one-hot encoded**, producing a column per launch date — high-cardinality noise that
   a production model should encode as elapsed time or a trend feature.
6. **Course data**, as stated above — conclusions are bounded by the course's sampling of SpaceX
   launches through 2016.

### Recommendation

Do not deploy this as a cost estimator without (a) replacing one-hot `Date` with a temporal
feature, (b) reducing `Serial` / `LandingPad` dimensionality, (c) choosing a decision threshold
explicitly rather than accepting 0.5, and (d) re-evaluating on substantially more launches. The
pipeline here is the harness for that work: preprocessing is refit inside every fold, it runs top
to bottom, and it emits no warnings.

---

## How To Read This Repository

Start here if you are reviewing the project for the first time:

1. Read this README for the project objective, structure, and execution path.
2. Open [Project Guide](docs/PROJECT_GUIDE.md) for the narrative: what question is answered, which
   notebooks matter, what each module does, and how outputs should be interpreted.
3. Read [Data Science Methodology](docs/METHODOLOGY.md) for the end-to-end process from business
   understanding to evaluation.
4. Use [Lab Output Guide](docs/LAB_OUTPUT.md) to understand the expected clean notebook and graph
   output.
5. Use [Quick Start](QUICKSTART.md) to run tests or open the preserved notebooks.
6. Use [API Reference](docs/API.md) only when you need function-level details.

The original notebooks are the lab evidence. The `src/` package is the cleaned, reusable
implementation of the same workflow. [`corrected_model_evaluation.ipynb`](corrected_model_evaluation.ipynb)
is the corrected re-evaluation of the modelling result.

## Lab Outcome

- Original notebooks live in `notebooks/original/`, unmodified by this repository's own edits.
- Reusable code lives in `src/` and is covered by tests in `tests/`.
- Runtime artifacts are separated into `data/`, `models/`, `logs/`, and `notebooks/figures/`.
- CI validates tests, formatting, linting, package build, and documentation structure.

## Project Structure

```text
AppliedDataScience-project/
|-- .github/workflows/          # GitHub Actions workflows
|-- data/
|   |-- external/               # External data sources
|   |-- processed/              # Cleaned and transformed data
|   `-- raw/                    # Raw API/source data
|-- docs/                       # API, methodology, and CI/CD documentation
|-- logs/                       # Runtime logs
|-- models/                     # Trained model artifacts
|-- notebooks/
|   |-- figures/                # Saved plots and figures
|   `-- original/               # Preserved capstone notebooks
|-- src/
|   |-- config.py               # Project paths and constants
|   |-- logger.py               # Logging setup
|   |-- data/                   # Data collection and processing
|   |-- features/               # Visualization and feature engineering
|   `-- models/                 # Model training and evaluation
|-- tests/                      # Unit tests
|-- corrected_model_evaluation.ipynb   # Corrected, cross-validated evaluation
|-- .env.example                # Example environment variables
|-- pyproject.toml              # Tool configuration
|-- requirements.txt            # Runtime dependencies
|-- requirements-dev.txt        # Development dependencies
`-- setup.py                    # Package metadata
```

## Data Science Methodology

1. Business understanding: define the prediction objective as estimating Falcon 9 first-stage
   landing success.
2. Data collection: gather launch, rocket, core, payload, and site data from the SpaceX API and
   provided lab sources.
3. Data understanding: inspect records, missing values, feature distributions, launch outcomes,
   and relationships between variables.
4. Data preparation: clean missing values, encode categorical fields, create reusable features,
   and separate raw data from processed data.
5. Exploratory analysis: compare payload mass, orbit, launch site, flight number, and landing
   outcomes with professional charts.
6. Modeling: train classification models including Random Forest, Gradient Boosting, Logistic
   Regression, and SVM.
7. Evaluation: compare accuracy, precision, F1, ROC-AUC, cross-validation scores, confusion
   matrices, and feature importance.
8. Communication and reproducibility: preserve notebooks, save figures and models, document the
   workflow, and validate code through tests and CI.

See [Data Science Methodology](docs/METHODOLOGY.md) for the detailed process followed by the lab.

## Quick Start

```bash
git clone git@github.com:<your-org>/AppliedDataScience-project.git
cd AppliedDataScience-project

python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

python -m pip install --upgrade pip
pip install -r requirements.txt          # runtime
pip install -r requirements-dev.txt      # tests and linters
pytest
```

Run the reproducible sample pipeline:

```bash
python -m src.pipeline
```

Run the corrected, cross-validated evaluation (sets `warnings.simplefilter("error")`, so a clean
run is proof that no warning reached the output):

```bash
jupyter nbconvert --to notebook --execute corrected_model_evaluation.ipynb
```

Open the original notebooks:

```bash
jupyter notebook notebooks/original/
```

## Programmatic Usage

```python
from src.data import fetch_spacex_launches, save_raw_data
from src.data.processing import encode_categorical, handle_missing_values
from src.features import plot_distribution, save_figure
from src.models import ModelTrainer

launches = fetch_spacex_launches()
save_raw_data(launches, "spacex_launches.csv")

clean = handle_missing_values(launches, strategy="mean")
clean = encode_categorical(clean, ["site_name"], method="onehot")

trainer = ModelTrainer(model_type="random_forest")
X_train, X_test, y_train, y_test = trainer.split_data(X, y)
trainer.train(X_train, y_train)
metrics = trainer.evaluate(X_test, y_test)

fig = plot_distribution(clean, "payload_mass_kg")
save_figure(fig, "payload_distribution.png")
print(metrics)
```

## Core Modules

`src.data`

- Fetch SpaceX launch, rocket, and core data from the SpaceX REST API.
- Save and load raw CSV files under `data/raw/`.

`src.data.processing`

- Handle missing values with drop, mean, median, or forward-fill strategies.
- Remove outliers using the IQR method.
- Encode categorical variables and normalize numeric features.

`src.features`

- Create presentation-ready distribution, correlation, scatter, categorical, and model-performance
  plots.
- Create ranked feature-importance plots for model interpretation.
- Save high-resolution generated figures under `notebooks/figures/`.

`src.features.engineering`

- Create datetime features.
- Create interaction and polynomial features.
- Select features using mutual information, correlation, or variance.

`src.models`

- Train Random Forest, Gradient Boosting, Logistic Regression, and SVM classifiers.
- Split data, run cross-validation, tune hyperparameters, evaluate metrics, and save models.

## Development Workflow

```bash
pip install -r requirements-dev.txt
pytest
black --check src tests
flake8 src tests
mypy src --ignore-missing-imports
```

Format code before committing:

```bash
black src tests
```

## Reproducibility

- Default random seed: `42`
- Default test split: `0.2`
- Default cross-validation folds: `5`
- Runtime data, logs, figures, and model binaries are not committed.
- Pipeline-generated report artifacts are written under `reports/` and ignored by Git.
- Empty artifact directories are tracked with `.gitkeep` so examples work after a fresh clone.

Copy `.env.example` to `.env` if you need local overrides:

```bash
cp .env.example .env
```

## What Is Coursework and What Is Not

- **Coursework record.** The notebooks under `notebooks/original/`, the datasets, and the lab
  structure come from the IBM Applied Data Science Capstone. This project does not claim the lab
  content or the course datasets as original work.
- **Additions in this repository.** The `src/` package, its tests and CI, the documentation under
  `docs/`, and [`corrected_model_evaluation.ipynb`](corrected_model_evaluation.ipynb).

The corrected evaluation exists because the original lab notebook:

1. **kept `Outcome` as a feature** — a perfect function of `Class`, so a model could read the
   answer it was being asked to predict;
2. fitted its scaler on all 90 rows **before** splitting, leaking held-out statistics;
3. reported `1.000` accuracy from a single unstratified 18-row holdout (14 success / 4 failure,
   where an all-success guess already scores 0.778);
4. contained hyperparameter combinations scikit-learn rejects, and printed
   `Best model parameters: N/A` for the model it declared the winner.

The corrected notebook re-runs the same question with `Outcome` excluded and asserted against,
all preprocessing refitted inside each CV fold, valid grids, and nested cross-validated
estimation.

## Documentation

- [Project Guide](docs/PROJECT_GUIDE.md)
- [Improvement Plan](docs/IMPROVEMENT_PLAN.md)
- [Executive Summary](docs/EXECUTIVE_SUMMARY.md)
- [Data Dictionary](docs/DATA_DICTIONARY.md)
- [Model Report](docs/MODEL_REPORT.md)
- [Lab Output Guide](docs/LAB_OUTPUT.md)
- [Quick Start](QUICKSTART.md)
- [Data Science Methodology](docs/METHODOLOGY.md)
- [API Reference](docs/API.md)
- [CI/CD Guide](docs/CICD.md)
- [CI/CD Setup](docs/CICD_SETUP.md)
- [Contributing](CONTRIBUTING.md)
- [Refactoring Summary](REFACTORING_COMPLETE.md)
- [Detailed Refactoring Notes](PROJECT_REFACTORING.md)

## Disclaimer

This is a learning project for data science methodology and model evaluation. The datasets are
course-provided as described under [Data provenance](#data-provenance); SpaceX data is used as a
public learning dataset. This project is not affiliated with SpaceX or IBM.

**License scope.** [LICENSE](LICENSE) is MIT and applies only to files authored for this project
(`corrected_model_evaluation.ipynb`, `README.md`, `LICENSE`, `.gitignore`, `requirements.txt`,
and the `src/`, `tests/`, `docs/` and configuration files). The notebooks under
`notebooks/original/`, the datasets, and the lab structure remain the course materials of the
IBM Applied Data Science Capstone and are **not** relicensed by this repository — they are
reproduced here as coursework record only. See the LICENSE file for the full terms.

## References

- [SpaceX API Documentation](https://docs.spacexdata.com/)
- [Pandas Documentation](https://pandas.pydata.org/)
- [Scikit-learn Documentation](https://scikit-learn.org/)
- [Matplotlib Documentation](https://matplotlib.org/)
- [Cookiecutter Data Science](https://cookiecutter-data-science.drivendata.org/)
