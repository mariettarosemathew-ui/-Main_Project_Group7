# Beijing Air Quality & PM2.5 Forecasting

A three-member Data Science project predicting PM2.5 concentration **one hour and three hours ahead** using historical hourly measurements from 12 Beijing stations.

Marietta Rose Mathew, Jesvin John and Anaz Muhammad contributed equally to this project.

## Completed work
Data understanding → preprocessing → EDA → model comparison → Random Forest fine-tuning → final held-out test evaluation.
Website development is pending (see `app/README.md`).

## Folder structure

```text
PM25_Forecasting_Project/
├── notebooks/
│   ├── 01_Data_Understanding.ipynb
│   ├── 02_Data_Preprocessing.ipynb
│   ├── 03_EDA.ipynb
│   ├── 04_Predictive_Modelling.ipynb
│   └── 05_Fine_Tuning_and_Final_Evaluation.ipynb
├── data/
│   ├── raw/
│   │   └── beijing_air_quality_combined1.csv
│   └── processed/
│       └── beijing_preprocessed_revised_1h_3h.csv
├── models/
│   └── pm25_random_forest_models.joblib
├── results/
│   ├── model_comparison_validation.csv
│   ├── fine_tuning_validation.csv
│   ├── selected_settings.csv
│   └── final_test_results.csv
├── app/
│   └── README.md
├── .vscode/
│   └── extensions.json
├── .gitignore
├── .gitattributes
├── requirements.txt
└── README.md
```

Each data, model and results folder also contains a short README. The ZIP includes the exact data and fitted models; see the Git section for what is committed.

## 1. Open in VS Code (Windows)
1. Extract the ZIP. Open the **PM25_Forecasting_Project** folder using VS Code's File → Open Folder.
2. Install Python 3.12 and Git if needed. Install the recommended Python and Jupyter VS Code extensions.
3. Open Terminal → New Terminal and use PowerShell to create the team's local environment:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

You do not need to activate the environment to run these commands. On macOS/Linux, use `python3.12 -m venv .venv` and `./.venv/bin/python -m pip install -r requirements.txt`.

4. Open a notebook. In the upper-right kernel selector choose the Python environment in `.venv`.
5. Run notebooks 01 through 05 in order using **Run All**. The notebooks resolve paths from the project root or from its notebooks folder. Since the ZIP already includes the processed CSV and model, you may open any notebook without regenerating files first. Training can take several minutes.

## 2. Notebook responsibilities

| Notebook | Purpose |
| --- | --- |
| 01 | Inspect original data, columns and missing values |
| 02 | Clean data, create correct time lags and 1h/3h targets |
| 03 | EDA using historical training data |
| 04 | Compare persistence, Linear Regression, Random Forest, XGBoost |
| 05 | Tune Random Forest using validation and evaluate selected models on the held-out test period |

Training exclusively uses older observations. The chronological cutoffs are 2015-12-18 16:00 and 2016-07-24 20:00. Past-only filling, training-only median imputation and target exclusion from X prevent the specific leakage risks discussed in the project.

## 3. Actual final test results
Two independent Random Forest models (60 trees, max depth 14, min samples per leaf 5, max features 0.5) were selected using validation MAE.

| Forecast | MAE (µg/m³) | RMSE (µg/m³) | R² | Persistence MAE (µg/m³) |
| --- | ---: | ---: | ---: | ---: |
| 1 hour | 9.926 | 19.626 | 0.9553 | 10.724 |
| 3 hours | 21.319 | 39.546 | 0.8188 | 22.845 |

Tuning yielded modest validation MAE improvements (about 0.14% and 0.16%). R² measures explained variation, not classification accuracy. The final test results were not used to select hyperparameters. No live deployment has been validated.

## 4. Suggested three-member collaboration plan
Agree on actual roles with your group before assigning responsibility.

| Member | Suggested responsibility | Suggested branch |
| --- | --- | --- |
| Marietta Rose Mathew | Data understanding and preprocessing | `data-marietta` |
| Jesvin John | EDA and comparative modelling | `modelling-jesvin` |
| Anaz Muhammad | Fine-tuning, evaluation and website integration | `deployment-anaz` |

Everyone reviews findings and understands leakage prevention. Use Git branches and pull requests; do not manufacture commits for other members.

## 5. Collaborating on GitHub

**Other teammates:** Accept the invitation, open a terminal, and clone the repository:

```bash
git clone https://github.com/mariettarosemathew-ui/-Main_Project_Group7.git
cd ./-Main_Project_Group7
git switch -c modelling-jesvin
```

Use the branch corresponding to your real assignment (the name above is an example).
For a new local environment, repeat the setup steps. Each member must copy the raw CSV from the shared ZIP into `data/raw/`; run notebook 02 to regenerate processed data, and 05 if a new trained model is needed. Alternatively copy the already prepared processed CSV and model from the ZIP.

**As you make real contributions:**

```bash
git add notebooks/03_EDA.ipynb
git commit -m "Explain seasonal and hourly EDA patterns"
git push -u origin modelling-jesvin
```

Adjust path, message and branch for your actual change. Create a pull request on GitHub, have another team member review it, then merge to main. Pull the latest main before starting a new task. Avoid editing the same notebook at the same time.

## 6. Data attribution and project limitations

The provided merged dataset is based on Chen, S. (2017), *Beijing Multi-Site Air Quality* [Dataset], UCI Machine Learning Repository, https://doi.org/10.24432/C5RK5G. Source dataset page: https://archive.ics.uci.edu/dataset/501/beijing+multi-site+air+quality+data. UCI lists CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The merged CSV combines the original station data; our processed CSV adds datetime, lags and future targets and handles missing measurements.

Large raw/processed data and model files are included in the ZIP for convenience but deliberately ignored by Git. Copy from the team's ZIP for exact reproducibility. If obtaining the original 12 station CSVs from UCI instead, combine them with pandas `concat` (do not merge on row number), save as the expected raw filename and verify the dataset has 420,768 rows, 18 columns and 12 stations.

Dataset covers March 2013–February 2017 in Beijing. The project is a historical academic demonstration; real-time use requires current station measurements and independent validation. See `app/README.md` for the next step.
