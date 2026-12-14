# FIFA World Cup Match Outcome Prediction

An educational machine learning project that explores historical FIFA
World Cup match data and builds classification models to predict the
outcome from the **home team's perspective**:

-   `Win`
-   `Draw`
-   `Loss`

The notebook compares four classification algorithms and evaluates their
performance on later matches using a chronological train-test split.

## Project workflow

1.  Load and inspect the dataset.
2.  Explore missing values and the distribution of match outcomes.
3.  Clean duplicate rows, convert selected columns to numeric values,
    and standardize target labels.
4.  Keep one record per match from the home-team perspective
    (`home_team == 1`).
5.  Select pre-match features and define the target variable.
6.  Sort matches by date and use the earliest 80% for training and the
    latest 20% for testing.
7.  Build preprocessing pipelines:
    -   Numeric features: median imputation and standard scaling.
    -   Categorical features: most-frequent imputation and one-hot
        encoding.
8.  Train and compare four classification models.
9.  Evaluate predictions and inspect confusion matrices and Random
    Forest feature importance.

## Models

-   Logistic Regression
-   Decision Tree
-   K-Nearest Neighbors (KNN)
-   Random Forest

## Evaluation

The notebook reports:

-   Accuracy
-   Macro Precision
-   Macro Recall
-   Macro F1-score
-   Classification reports
-   Confusion matrices

It also compares model scores and visualizes the top 20 Random Forest
feature importances.

## Dataset

The notebook expects a CSV file named:

`fifa_world_cup.csv`

Place this file in the **same folder** as `worldcup_fixed.ipynb` before
running the notebook.

The CSV must contain the columns used by the notebook, including
`outcome`, `home_team`, `match_date`, team names, and the selected
pre-match feature columns. If your dataset uses different column names
or a different schema, update the notebook accordingly.

> The dataset itself is not included in this repository unless you add
> it separately and have permission to redistribute it.

## Requirements

Install the required Python packages:

``` bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## Run the project

1.  Clone or download this repository.
2.  Put `fifa_world_cup.csv` next to the notebook.
3.  Open `worldcup_fixed.ipynb` in Jupyter Notebook or JupyterLab.
4.  Run the notebook cells from top to bottom.

## Important notes and limitations

-   This is an educational experiment on historical match data, not a
    reliable system for predicting real future match results.
-   A chronological split is used so that older matches are used for
    training and newer matches for testing.
-   Imputation, scaling, and one-hot encoding are fitted inside each
    model pipeline using the training data.
-   The validity of the results depends on how the pre-match features
    were originally constructed. Features such as prior form, prior
    goals, and head-to-head statistics must use **only information
    available before each match**. If they include information from the
    match being predicted or from later matches, data leakage may still
    occur.
-   Model scores should be interpreted only after running the notebook
    with the intended dataset and checking the class distribution and
    date ranges.

## Author

Add your name and GitHub profile here.
