# AI-Tasks: Machine Learning Learning Log

Weekly assignments from my machine-learning course, from the first questions about what ML is to training classification and regression models. Each folder is one lesson.

> Sun'iy intellekt kursi bo'yicha haftalik vazifalar: ML asoslaridan model o'qitishgacha.

## What this repo shows

- Exploring real datasets with **pandas**
- Handling missing values (mean, median, mode, fixed value, dropping rows)
- Encoding categorical data (**Label Encoding**, **One-Hot Encoding**)
- Feature scaling (**StandardScaler**, **MinMaxScaler**, **RobustScaler**)
- Training **Logistic Regression** and **Linear Regression** models and evaluating them (accuracy, classification report, R², MSE)

## Lessons

| # | Topic | Dataset(s) |
|---|---|---|
| 1 | What machine learning is, where it is used | - |
| 2 | Data types, choosing features for a prediction problem | - |
| 3 | First look at datasets, `if` exercises | House prices, healthcare, employees |
| 4 | Filling missing values with mean, mode, median or a fixed value | Employees, healthcare |
| 5 | One-hot and label encoding | Air quality |
| 6 | Mid-course exam: supervised ML theory + Python + ML coding | Water potability |
| 7 | Loop exercises, 5 ways to handle missing values, encoding | Water potability, employees |
| 8 | Cleaning, encoding and scaling (3 scalers) | House prices, air quality |
| 9 | Preprocessing practice, nested `if` and list comprehension exercises | Chicken meat freshness, college placement |
| 10 | First model training: train/test split, Logistic Regression | Wine quality |
| 11 | Train, predict and evaluate: Logistic and Linear Regression | `classification_df.csv`, wine quality |
| Extra | yfinance tutorial notebook: stock data and candlestick charts (`colab/`) | Yahoo Finance |

## Results from lesson 11

| Model | Target | Test result |
|---|---|---|
| Logistic Regression | contest `rank-type` (8 classes, 6 of them in the test set) | accuracy 0.62 |
| Linear Regression | wine `pH` | R² 0.73, MSE 0.008 (scaled features) |

## Structure

```
TASKS/              # one folder per lesson: notebook and/or written answers (in Uzbek)
Model Building/     # placeholder files for upcoming exercises
colab/              # extra notebooks made in Google Colab
```

## How to run

```bash
pip install pandas scikit-learn jupyter
jupyter notebook
```

The notebooks read CSV files from their own folder, so put the file next to the notebook before running it:

- **In this repo** (`TASKS/3-Task/`): `house_prices_dataset reg.csv`, `healthcare_dataset.csv`, `Employers_data reg.csv`. Lessons 4, 7 and 8 use some of them too.
- **Not in this repo:** `air_quality_dataset.csv`, `water_potability.csv`, `chicken_meat_freshness.csv`, `CollegePlacement.csv`, `WineQT.csv`, `classification_df.csv`.

`TASKS/3-Task/data_tanishuv.ipynb` loads the house prices file from a Windows path; change it to the file name. For the `colab/` notebook, also run `pip install yfinance mplfinance pandas_datareader`.

## Next project

The skills from this log are used in a full end-to-end project: [Food Health Score Prediction](https://github.com/hamidjonashuraliev/AI-Projects), which compares 7 regression models on 40,000 USDA food products.

## Author

**Khamidjon Ashuraliev** - [GitHub](https://github.com/hamidjonashuraliev) · [Telegram](https://t.me/John_dev_2070)
