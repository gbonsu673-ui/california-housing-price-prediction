# California Median Housing Price Prediction

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gbonsu673-ui/california-housing-price-prediction/blob/main/end_to_end_machine_learning.ipynb)

This introductory project follows the California housing example from
[Hands-on Machine Learning with Scikit-Learn and PyTorch](https://github.com/ageron/handson-ml3),
an O'Reilly book by Aurelien Geron. It presents the end-to-end machine learning
process as a guided example: retrieve and inspect the data, create a reliable
test set, explore relationships, and build reusable preprocessing pipelines.

## Notebook

The complete implementation is in
[`end_to_end_machine_learning.ipynb`](end_to_end_machine_learning.ipynb).

The notebook currently covers:

1. **Environment checks** - Python 3.10+ and Scikit-Learn 1.6.1+
2. **Data acquisition** - downloads and extracts the housing data as needed
3. **Initial data inspection** - data types, missing values, ranges, and histograms
4. **Test-set isolation** - random and hash-based stable splits
5. **Stratified sampling** - creates income categories and preserves income proportions
6. **Exploratory analysis** - geographical plots, population and price maps, correlations,
   and scatter matrices
7. **Feature engineering** - ratios for rooms per household, bedrooms per room,
   and population per household
8. **Missing-value handling** - `SimpleImputer` and median, mean, frequent, and constant strategies
9. **Categorical encoding** - `OrdinalEncoder` and `OneHotEncoder`
10. **Feature scaling** - `MinMaxScaler` and `StandardScaler`
11. **Custom transformers** - reusable Scikit-Learn-compatible transformations
12. **Preprocessing pipelines** - `Pipeline`, `make_pipeline`, `ColumnTransformer`,
    and `make_column_transformer`

Model selection, model training, hyperparameter tuning, test-set evaluation,
and deployment are not yet implemented in this notebook.

## Dataset

The project uses the [California Housing Prices dataset](https://github.com/ageron/data),
which is derived from the 1990 California census and is available from the
[StatLib repository](https://lib.stat.cmu.edu/datasets/).

- 20,640 districts
- 10 attributes, including `longitude`, `latitude`, `housing_median_age`,
  `total_rooms`, `total_bedrooms`, `population`, `households`,
  `median_income`, `median_house_value`, and `ocean_proximity`
- The target variable is `median_house_value`
- `total_bedrooms` contains 207 missing values
- The data is downloaded from
  `https://github.com/ageron/data/raw/main/housing.tgz`

<img width="200" height="300" alt="California housing dataset preview" src="https://github.com/user-attachments/assets/de0dba6a-d8a5-4f07-b075-1cf86ecab1b5" />

## Requirements

- Python 3.10 or newer
- Scikit-Learn 1.6.1 or newer
- pandas
- NumPy
- Matplotlib
- packaging

For a local environment, install the core packages with:

```bash
python -m pip install pandas numpy matplotlib scikit-learn packaging
```

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/gbonsu673-ui/california-housing-price-prediction.git
   cd california-housing-price-prediction
   ```

2. Install Jupyter and the requirements:

   ```bash
   python -m pip install jupyter pandas numpy matplotlib scikit-learn packaging
   ```

3. Start Jupyter:

   ```bash
   jupyter notebook
   ```

4. Open `end_to_end_machine_learning.ipynb` and run the cells in order.

The notebook creates a `datasets/` directory and downloads
`housing.tgz` automatically on first run. Colab users can open the notebook
directly using the badge at the top of this README.

## Project Structure

```text
california-housing-price-prediction/
├── end_to_end_machine_learning.ipynb
└── README.md
```
