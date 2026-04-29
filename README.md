# Iris EDA Project

This project contains a simple exploratory data analysis (EDA) of the classic Iris dataset using `pandas`, `seaborn`, and `matplotlib`. The main work lives in the notebook [iris-eda.ipynb](/c:/iris-eda-project/iris-eda.ipynb), and the source dataset is stored at [IRIS/IRIS.csv](/c:/iris-eda-project/IRIS/IRIS.csv).

## Project Overview

The notebook walks through a basic EDA workflow:

1. Import analysis and plotting libraries.
2. Load the Iris dataset from the local `IRIS` folder.
3. Inspect the dataset structure with `head()`, `shape`, `columns`, `info()`, and `describe()`.
4. Check for missing values.
5. Visualize feature relationships and distributions using:
   - Scatter plot
   - Histograms
   - Boxplot
   - Pairplot
   - Correlation heatmap
6. Summarize the main observations.

## Dataset

The dataset contains `150` rows and `5` columns:

- `sepal_length`
- `sepal_width`
- `petal_length`
- `petal_width`
- `species`

There are three classes in the dataset:

- `Iris-setosa`
- `Iris-versicolor`
- `Iris-virginica`

Each species appears `50` times, and the notebook indicates there are no missing values.

## Key Insights

The current analysis highlights a few clear patterns:

- `Iris-setosa` is visually easy to separate from the other species.
- Petal-based features are more discriminative than sepal-based features.
- `Iris-versicolor` and `Iris-virginica` show some overlap in feature space.

## Files

- [iris-eda.ipynb](/c:/iris-eda-project/iris-eda.ipynb): main exploratory analysis notebook
- [IRIS/IRIS.csv](/c:/iris-eda-project/IRIS/IRIS.csv): input dataset

## Requirements

Install the Python packages used in the notebook:

```bash
pip install pandas seaborn matplotlib notebook
```

## How to Run

1. Open the project folder.
2. Start Jupyter Notebook or JupyterLab.
3. Open `iris-eda.ipynb`.
4. Run the cells from top to bottom.

Example:

```bash
jupyter notebook
```

## Improvements Made

The notebook was lightly cleaned up to make it easier to understand:

- Added explanatory comments to the analysis cells.
- Replaced the absolute CSV path with a relative path so the notebook is portable across machines.
- Reworded the final conclusions in clearer English.

## Possible Next Steps

- Add markdown explanations between plots to interpret each visualization.
- Standardize plot styling for a cleaner presentation.
- Save charts to an `outputs/` folder.
- Add a small requirements file for easier setup.
