# EcoOpt: Global Energy Sustainability Analysis and Optimization

EcoOpt explores global sustainable-energy data and asks a plain question: how much of a country's GDP growth can energy indicators explain? The answer, honestly, is not much - about a quarter at best - and that is the point of the notebook.

## Data

The notebook uses the Kaggle dataset "Global Data on Sustainable Energy": yearly sustainable-energy indicators for countries around the world, 2000-2020, tracking progress toward Sustainable Development Goal 7. Columns include:

- Access to electricity (% of population) and access to clean fuels for cooking
- Renewable energy share in total final energy consumption (%)
- Electricity from fossil fuels, nuclear, and renewables (TWh), and low-carbon electricity (%)
- Primary energy consumption per capita, energy intensity, and CO2 emissions (kt)
- GDP growth, GDP per capita, population density, and land area

## What the notebook does

1. Loads the data and builds an interactive world choropleth map with a year slider (Plotly), so any indicator can be watched country by country from 2000 to 2020.
2. Exploratory analysis and visualizations of the indicators over time and across countries.
3. Correlation analysis between the energy indicators and economic variables.
4. Modeling: predicts GDP growth from the energy indicators plus a one-hot encoded country, with an 80/20 train/test split (random_state=42) and missing values filled with 0.

## Results (held-out test set)

| Model | R2 | MSE | MAE |
| --- | --- | --- | --- |
| XGBoost (tuned with GridSearchCV) | 0.28 | - | 2.24 |
| XGBoost (default) | 0.26 | 17.44 | 2.23 |
| ExtraTrees | 0.25 | 17.64 | 2.05 |
| KNeighbors | 0.16 | 19.65 | 2.55 |
| Linear Regression | 0.11 | 20.88 | 2.77 |
| Decision Tree | -0.30 | 30.47 | 2.86 |

Cross-validation agrees with the ranking: XGBoost has the lowest CV MSE (33.30), ahead of KNeighbors (45.50), Linear Regression (47.29), and Decision Tree (72.97).

The honest reading: energy indicators alone explain only about a quarter of the variance in GDP growth. GDP growth is driven by far more than energy, so this is a baseline, not a forecasting model. The notebook also tries a RandomForest variant (R2 0.18) and a GaussianNB split of above/below average growth.

## How to run

Open `ecoopt.ipynb` in Jupyter or on Kaggle. It expects the dataset at `/kaggle/input/global-data-on-sustainable-energy/` (download "Global Data on Sustainable Energy" from Kaggle if you run it locally and point the read_csv path at it). Install the libraries first with `pip install -r requirements.txt` (Python 3.10 or newer).
