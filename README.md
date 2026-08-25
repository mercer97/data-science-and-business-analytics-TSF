# Data Science & Business Analytics — The Sparks Foundation

Internship project by **Abhishek Rao** for The Sparks Foundation (TSF) GRIP — Data Science & Business Analytics.

## Project structure

```
├── data/
│   ├── student_scores.csv      # Task 1 dataset
│   └── SampleSuperstore.csv    # Task 3 dataset
├── tasks/
│   ├── task1_supervised_ml.ipynb
│   ├── task2_unsupervised_ml.ipynb
│   └── task3_eda_retail.ipynb
├── artifacts/                  # Charts exported by notebooks
├── requirements.txt
└── README.md
```

## Tasks

| Task | Title | Summary |
|------|--------|---------|
| 1 | Prediction using Supervised ML | Linear regression to predict student scores from study hours; answer for **9.25 hrs/day** |
| 2 | Prediction using Unsupervised ML | K-Means on Iris; find optimum clusters (Elbow + silhouette) |
| 3 | Exploratory Data Analysis — Retail | EDA on Sample Superstore to find weak areas hurting profit |

## Setup

```bash
python3 -m pip install -r requirements.txt
```

## Run

Open the notebooks under `tasks/` in Jupyter:

```bash
jupyter notebook tasks/
```

Or run a notebook non-interactively:

```bash
cd tasks
python3 -m jupyter nbconvert --to notebook --execute task1_supervised_ml.ipynb --inplace
```

## Datasets

- **Task 1:** `data/student_scores.csv` (source: http://bit.ly/w-data)
- **Task 2:** Iris dataset via `sklearn.datasets.load_iris`
- **Task 3:** `data/SampleSuperstore.csv` (TSF Sample Superstore)

## Tech stack

Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, Jupyter
