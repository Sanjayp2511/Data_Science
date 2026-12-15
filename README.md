# Data Science

Practice notebooks from my BCA data science coursework and six end-to-end projects, in Python.
Each project follows the same path: explore the data, clean it, engineer features, compare
models, then check the result.

## Projects

Every project has its own README next to the notebook with the data, the steps and the result.

| Project | Task | Result | Notebook |
| --- | --- | --- | --- |
| Titanic survival prediction | Binary classification | Random Forest, 83.24% accuracy | [Titanic_Project.ipynb](Projects/Titanic_Project.ipynb) |
| Flight passenger forecasting | Regression | Random Forest, R² 0.95 | [Flights_Project.ipynb](Projects/Flights_Project.ipynb) |
| Iris species classification | Multi-class classification | 7 models compared, best 100% | [Iris_project.ipynb](Projects/Iris_project.ipynb) |
| Penguin species classification | Multi-class classification | 3 species from body measurements | [Penguin_Project.ipynb](Projects/Penguin_Project.ipynb) |
| Tip amount prediction | Regression | Linear Regression, R² 0.48 | [Tips_Project.ipynb](Projects/Tips_Project.ipynb) |
| Mall customer segmentation | Clustering | K-Means, 5 customer segments | [Clustering_Project.ipynb](Projects/Clustering_Project.ipynb) |

The Titanic project also has a small Streamlit app ([`Projects/app.py`](Projects/app.py)) that
loads the saved model (`Projects/titanic_model.pkl`) and scores a passenger from form inputs.

**Live demo:** https://titanic-survival-app-d0i1.onrender.com - the Streamlit app is deployed on Render, so the first load may take up to a minute.

## Practice notebooks

| Notebook | Covers |
| --- | --- |
| [basics.ipynb](basics.ipynb) | Python syntax, operators, control flow |
| [data_structures.ipynb](data_structures.ipynb) | Lists, dictionaries, sets, tuples |
| [pandas.ipynb](pandas.ipynb) | DataFrames, filtering, groupby, joins |
| [matplotlib.ipynb](matplotlib.ipynb) | Line, bar, scatter and subplot charts |
| [python libraries.ipynb](python%20libraries.ipynb) | NumPy arrays, broadcasting, a tour of common libraries |
| [OOPS/Own_Modules.ipynb](OOPS/Own_Modules.ipynb) | Classes, inheritance, writing your own module |

The CSV and XLSX files at the repository root (`insurance_data`, `items`, `mtcars`) are the small
datasets those notebooks read.

## Running a notebook

```bash
git clone https://github.com/Sanjayp2511/Data_Science.git
cd Data_Science
pip install pandas numpy matplotlib seaborn scikit-learn xgboost scipy streamlit
jupyter notebook
```

Open any notebook and run all cells. The Streamlit app runs with `streamlit run Projects/app.py`
from the repository root.
