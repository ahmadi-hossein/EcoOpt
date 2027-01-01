# EcoOpt: Global Energy Sustainability Analysis and Optimization

## Please cite this project

If you use this project in your work, please cite it. It is released under the MIT licence in the LICENSE file.

```bibtex
@misc{ahmadi2024ecoopt,
  author = {Ahmadi, Hossein},
  title = {EcoOpt: Global Energy Sustainability Analysis and Optimization},
  year = {2024},
  howpublished = {\url{https://github.com/ahmadi-hossein/EcoOpt}},
  note = {MIT licence}
}
```

EcoOpt explores global sustainable energy data and asks a plain question. How much of a country GDP growth can energy indicators explain. The answer in this notebook is not much, about a quarter at best, and that is the point. The word optimisation in the title is larger than the work. No energy system is optimised here.

## Data

The notebook uses the Kaggle dataset Global Data on Sustainable Energy, yearly indicators for countries from 2000 to 2020, tracking progress toward Sustainable Development Goal 7. Columns include access to electricity, access to clean fuels for cooking, renewable energy share, electricity from fossil fuels, nuclear and renewables, primary energy consumption per capita, energy intensity, carbon dioxide emissions, GDP growth, GDP per capita, population density and land area. The Tracking SDG7 report series from the IEA, IRENA, the World Bank, WHO and UNSD is the reference source for what these indicators mean.

## Diagrams

![Data in view](diagrams/diagram-1.svg)

![Notebook path](diagrams/diagram-2.svg)

![Reading the score](diagrams/diagram-3.svg)

## How the notebook is organised, and why

1. A Plotly choropleth map with a year slider opens the notebook. Watching one indicator move across countries and years is a good first look at panel data, and it exposes missing countries quickly.
2. Exploratory analysis and correlation checks follow. With many correlated energy indicators, looking at pairwise relations before modelling helps a reader judge whether a model result is plausible.
3. For modelling, country is one hot encoded, missing values are filled with 0, and GDP growth is predicted from the remaining columns with a random 80 and 20 split, seed 42. Filling with 0 is simple but creates false values, since missing access to electricity is not the same as zero access.
4. Several regressors are compared, then XGBoost is tuned with grid search, and cross validation is reported. A RandomForest variant and a GaussianNB split of above and below average growth are also tried.

## Results recorded in the notebook

| Model | R squared | MSE | MAE |
| - | - | - | - |
| XGBoost, tuned | 0.28 | not reported | 2.24 |
| XGBoost, default | 0.26 | 17.44 | 2.23 |
| ExtraTrees | 0.25 | 17.64 | 2.05 |
| KNeighbors | 0.16 | 19.65 | 2.55 |
| Linear regression | 0.11 | 20.88 | 2.77 |
| Decision tree | -0.30 | 30.47 | 2.86 |

Cross validation gives the same ordering, with XGBoost lowest at MSE 33.30, then KNeighbors 45.50, linear regression 47.29 and decision tree 72.97. The RandomForest variant records R squared 0.18. Energy indicators alone explain only about a quarter of the variance in GDP growth. GDP growth is driven by far more than energy, so this is a baseline, not a forecasting model.

## Limitations

The random split mixes years and countries, so the same country appears in training and test data in different years, and the one hot country columns let a model memorise country habits. That inflates scores relative to predicting a new country or a future year. GDP per capita from the same year is among the features, which is close to the target in spirit. Missing GDP growth values are filled with the overall mean before splitting, and other missing values become 0, both of which leak a little information and distort distributions. A time based split, training on earlier years and testing on later ones, and a country grouped split would be harder and more honest tests.

## Why the other models scored lower, and what was not compared

On the recorded split, the single decision tree scored worst, with negative R squared, which fits its habit of overfitting without averaging. Linear regression reached only 0.11, suggesting the relations are not well described by one flat weighted sum, or that the many one hot columns swamp it. KNeighbors sits in between, as distance methods often do in high dimensions without careful scaling. ExtraTrees and XGBoost lead because ensembles of trees handle interactions and mixed scales well, a point made for random forests by Breiman (2001) and for gradient boosting by Chen and Guestrin (2016). Tuning XGBoost bought only a small gain, from 0.26 to 0.28, and ExtraTrees actually has the lowest MAE. What was not compared: a country mean baseline, lagged features only, panel methods with country fixed effects, and any split that respects time. Those would matter more than another regressor on the same random split.

## How to run

Open ecoopt.ipynb in Jupyter or on Kaggle. It expects the dataset at /kaggle/input/global-data-on-sustainable-energy/. Locally, download Global Data on Sustainable Energy from Kaggle and point the read_csv path at it. Install libraries with pip install -r requirements.txt, Python 3.10 or newer.

## Sources

Chen, T. and Guestrin, C. (2016). XGBoost: A Scalable Tree Boosting System. Proceedings of KDD 2016, 785 to 794. Breiman, L. (2001). Random Forests. Machine Learning, 45, 5 to 32. IEA, IRENA, UNSD, World Bank and WHO. Tracking SDG7: The Energy Progress Report, annual series. Pedregosa, F. et al. (2011). Scikit-learn: Machine Learning in Python. Journal of Machine Learning Research, 12, 2825 to 2830.
