# Road Accident Severity Prediction

**Machine learning classification of traffic accident severity based on weather conditions, road type, speed limit and other factors**

A machine learning project that predicts how severe a traffic accident is likely to be, using contextual information such as weather, road type, speed limit, lighting and more. The goal is to understand which factors contribute most to severe accidents and to compare several classification models.

> This is a university course project. The models are built for educational purposes.

## Project description

**Task:** supervised multi-class **classification**.

**Goal:** given the circumstances of an accident (weather conditions, road type, speed limit, time of day, etc.), predict its **severity** category.

**Dataset:** [Road Accidents Dataset (Kaggle, by Atharv Soundankar)](https://www.kaggle.com/datasets/atharvasoundankar/road-accidents-dataset)

**Main steps:**

1. Exploratory data analysis (EDA)
2. Data cleaning and preprocessing (missing values, encoding, scaling)
3. Handling class imbalance (if present)
4. Model training and comparison (e.g. Logistic Regression, Random Forest, Gradient Boosting)
5. Evaluation (accuracy, precision, recall, F1-score, confusion matrix)
6. Feature importance and interpretation

## Tech stack (add as we go on)

| Part          | Technology                                              |
| ------------- | ------------------------------------------------------- |
| Language      | Python 3.10+                                            |
| Environment   | Jupyter Notebook / JupyterLab (or Anaconda)             |
| Data          | pandas, NumPy                                           |
| ML            | scikit-learn                                            |
| Tooling       | Git, conda                                       |

## Prerequisites

- [Git](https://git-scm.com/downloads)
- **Python 3.10 or newer**. If you don't have it, install it from:
  - [Python for Windows](https://www.python.org/downloads/windows/)
  - [Python for macOS](https://www.python.org/downloads/macos/)
- **Jupyter**: either via pip (see setup below) or through Anaconda. If you prefer Anaconda (it ships with Python and Jupyter), download it here:
  - [Anaconda Distribution (Windows & macOS)](https://www.anaconda.com/download)
  - Lighter alternative: [Miniconda](https://www.anaconda.com/docs/getting-started/miniconda/install)
  - More info: [Installing Jupyter](https://jupyter.org/install)
- [VS Code](https://code.visualstudio.com/) (optional, recommended) with the Python and Jupyter extensions
- A free [Kaggle](https://www.kaggle.com/) account (to download the dataset)

> **Windows:** during Python installation, tick **"Add python.exe to PATH"**.

Check your installation:

```bash
python --version      # Windows
python3 --version     # macOS
```

## First-time setup

### 1. Clone

```bash
git clone git@github.com:tijanak/machine-learning.git
cd machine-learning
```

### 2. Create a virtual environment

Skip this step if you use Anaconda (see the conda option below).

**Windows (PowerShell):**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Conda option (Anaconda / Miniconda):**

```bash
conda create -n road-accidents python=3.11
conda activate road-accidents
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

If you don't have a `requirements.txt` yet, a minimal one looks like this:

```text
pandas
numpy
scikit-learn
matplotlib
seaborn
jupyterlab
```

### 4. Download the dataset

1. Open the [dataset page on Kaggle](https://www.kaggle.com/datasets/atharvasoundankar/road-accidents-dataset) and click **Download**.
2. Unzip the file and place the CSV in the `data/raw/` folder:

```text
data/
└── raw/
    └──road_accident_data.csv
```

> The `data/` folder is not tracked by Git (see `.gitignore`), so every team member downloads the dataset locally.

## Running the project

Start JupyterLab from the project root (with the environment activated):

```bash
jupyter lab
```

Or classic Notebook:

```bash
jupyter notebook
```

## Project structure (add as we go on, think about organisation)

```text
.
├── data/
│   ├── raw/              # original dataset (not tracked)
│   └── processed/        # cleaned data (not tracked)
├── notebooks/            # Jupyter notebooks
├── src/                  # reusable Python code (optional)
├── models/               # saved trained models
├── requirements.txt
└── README.md
```

## Git Workflow & Branch Rules

To keep `main` stable, please follow these rules when contributing:

1. **No Direct Pushes to `main`:** All work must go through a Pull Request.
2. **Create a Feature Branch:** Always branch from `main` for your task (e.g., `git checkout -b feature/eda`).
3. **Open a Pull Request (PR):** Once your task is ready, push your branch and open a PR targeting `main`.
4. **Approval Required:** Every PR must be reviewed and approved by another team member before merging.
5. **Clear Notebook Outputs:** Before committing, clear large outputs (*Kernel → Restart & Clear Outputs*) to keep diffs small.

## Troubleshooting

- **`python` is not recognized** (Windows): Python is not on PATH. Reinstall it and tick *"Add python.exe to PATH"*.
- **`externally-managed-environment`** (macOS / Linux): don't install packages globally. Use a virtual environment (step 2).
- **`jupyter` command not found**: make sure the environment is activated and `pip install jupyterlab` finished successfully.
- **Notebook uses the wrong kernel**: in Jupyter choose *Kernel → Change Kernel* and select your project environment. To register it:
  ```bash
  python -m ipykernel install --user --name road-accidents
  ```
- **`FileNotFoundError` when loading the CSV**: check that the dataset is in `data/raw/` and the filename matches the one in the notebook.
- **PowerShell blocks activating the venv** (Windows): run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once, then try again.

## Team

| Member      | Role    |
| ----------- | ------- |
| Tijana Kvaić| TBD     |
| Maša Đelić  | TBD     |