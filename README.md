# ml-05-ensembles

## Project Description

This project focuses on learning how to combine models using ensemble methods. Ensemble models use multiple models together to improve prediction accuracy, stability, or generalization.

The original example project compares a single decision tree with ensemble models. My technical modification applies these same ideas to a new dataset and adds preprocessing and model tuning.

## Focus of the Project

This project focuses on:

- Understanding why ensembles may outperform single models
- Training and comparing classification models
- Using random forest and gradient boosting models
- Reading feature importance scores
- Applying preprocessing to numeric and categorical data
- Tuning a model with `GridSearchCV`

## Repository

Project repository:

```shell
https://github.com/Airfirm/ml-05-ensembles
```

## Example Notebook

The original example notebook is:

```text
notebooks/ml_05_case.ipynb
```

The example uses the Seaborn Penguins dataset and predicts penguin species. It compares:

- Single Decision Tree
- Random Forest
- Gradient Boosting

## Technical Modification

For my technical modification, I created a new version of the notebook that uses the **Seaborn Titanic dataset**.

Instead of predicting penguin species, my modified notebook predicts whether a Titanic passenger survived.

### New Dataset

Dataset:

```text
Seaborn Titanic dataset
```

### Target

Target column:

```text
survived
```

This is a supervised classification problem because the model uses known survival outcomes to train and evaluate predictions.

### Features

Numeric features:

- `age`
- `fare`
- `sibsp`
- `parch`

Categorical features:

- `sex`
- `class`
- `embark_town`
- `alone`

## New Skills Applied

This project applies new technical skills beyond the original example.

### Preprocessing Pipeline

The modified notebook uses a preprocessing pipeline to clean and prepare the data before modeling.

Numeric features are handled with:

- Median imputation

Categorical features are handled with:

- Most frequent value imputation
- One-hot encoding

### ColumnTransformer

The notebook uses `ColumnTransformer` to apply different preprocessing steps to numeric and categorical columns.

### GridSearchCV

The notebook adds `GridSearchCV` to tune the random forest model and test different hyperparameter combinations.

## Models Compared

The modified project compares:

- Single Decision Tree
- Random Forest
- Gradient Boosting
- Tuned Random Forest

The decision tree provides a baseline. The ensemble models are compared against that baseline to see whether the extra complexity is useful.

## Metrics

The project evaluates models using:

- Accuracy
- Precision
- Recall
- F1 score

The F1 score is useful because it balances precision and recall.

## Findings and Visuals

After running the notebook, the project creates charts that summarize the results.

### Model Comparison

![Model Comparison](./docs/images/model_comparison_titanic_femi.png)

This chart compares model performance across the tested classifiers.

### Confusion Matrix

![Confusion Matrix](./docs/images/confusion_matrix_titanic_femi.png)

This visual shows how well the best model predicted survival and non-survival.

### Feature Importance

![Feature Importance](./docs/images/feature_importance_titanic_femi.png)

This chart shows which features were most important to the ensemble model.

## Project Results

The project results include:

- A cleaned modeling dataset
- A comparison of multiple classification models
- A tuned random forest model
- Classification metrics
- Model comparison chart
- Confusion matrix
- Feature importance chart

The results appear in:

- The modified notebook
- The notebook output cells
- The project documentation
- The `docs/images/` folder

## Commands Used

### Clone the Repository

```shell
git clone https://github.com/Airfirm/ml-05-ensembles
cd ml-05-ensembles
code .
```

### Set Up the Environment

```shell
uv self update
uv python pin 3.14
uv lock --upgrade
uv sync --extra dev --extra docs --upgrade
```

### Run the Example Module

```shell
uv run python -m mlstudio.app_case
```

### Run Checks

```shell
uv run ruff format .
uv run ruff check . --fix
uv run python -m pyright
uv run python -m pytest
uv run python -m zensical build
```

### Save Progress to GitHub

```shell
git add -A
git commit -m "update module 5 ensemble project"
git push -u origin main
```

## Project Documentation

Additional documentation is in:

```text
docs/index.md
```

## What I Learned

This project helped me understand how ensemble models can improve classification work. I learned how to compare a single decision tree with random forest and gradient boosting models.

I also learned how preprocessing pipelines make a project more professional. Using a pipeline helped keep the data preparation and model training steps organized.

## Challenges

The most challenging part was setting up the preprocessing for both numeric and categorical columns.
I had to make sure missing values were handled and categorical features were encoded before fitting the models.

Another challenge was fixing code and type-checking issues in the notebook. Working through those issues helped me better understand the project structure.

## Conclusion

This Module 5 project shows how ensemble methods can be applied to a classification problem.
The technical modification expands the original example by using a new dataset, adding preprocessing, comparing multiple models, and tuning a random forest model.
