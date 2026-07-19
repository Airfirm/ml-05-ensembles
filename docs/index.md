# Module 5 Project: Ensemble Models

## Project Overview

This project focuses on **ensemble machine learning models**. The goal is to compare a single model with ensemble models to decide whether combining models improves prediction performance.

The original example project used the Seaborn Penguins dataset to classify penguin species.
For my technical modification, I applied the same Module 5 ensemble ideas to a new classification problem using the **Seaborn Titanic dataset**.

## Technical Modification

For my technical modification, I changed the project from predicting penguin species to predicting whether a Titanic passenger survived.

This modification applies a new dataset, a new target variable, and a new preprocessing workflow. The project now uses both numeric and categorical features and compares multiple classification models.

## Dataset

The custom project uses the built-in Seaborn Titanic dataset.

### Target

The target variable is:

- `survived`

This is a classification problem because the model predicts a category:

- `0` = did not survive
- `1` = survived

### Features

The project uses both numeric and categorical input features.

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

This project applies several new skills beyond the original example.

### Preprocessing Pipeline

I used a preprocessing pipeline so the model can handle both numeric and categorical features.
Numeric values are filled with a median value, while categorical values are filled with the most frequent value and converted using one-hot encoding.

### ColumnTransformer

I used `ColumnTransformer` to apply different preprocessing steps to different types of columns. This is useful because numeric and categorical data need different preparation before modeling.

### GridSearchCV

I added `GridSearchCV` to tune the random forest model. This allows the project to test different hyperparameter settings and identify a stronger model configuration.

## Models Compared

The project compares the following models:

- Single Decision Tree
- Random Forest
- Gradient Boosting
- Tuned Random Forest using GridSearchCV

The single decision tree is used as a baseline. The random forest and gradient boosting models are ensemble models. The tuned random forest applies hyperparameter tuning to improve the model.

## Evaluation Metrics

The project evaluates the models using classification metrics:

- Accuracy
- Precision
- Recall
- F1 score

The F1 score is especially useful because it balances precision and recall.

## Results and Insights

The project produces a model comparison table to show how each model performed. The purpose is to decide whether an ensemble model performs better than a single decision tree.

The project also creates visuals to support the analysis:

- Model comparison chart
- Confusion matrix
- Feature importance chart

These results help show which model performed best and which features were most important for predicting survival.

## Visuals

The following figures should be saved in the `docs/images/` folder after running the notebook.

![Model Comparison](./images/model_comparison_titanic_femi.png)

![Confusion Matrix](./images/confusion_matrix_titanic_femi.png)

![Feature Importance](./images/feature_importance_titanic_femi.png)

## What I Learned

This project helped me understand why ensemble models can be useful.
A single decision tree can be easy to understand, but it may not always generalize well.
Ensemble models combine multiple trees or models to improve stability and performance.

I also learned that preprocessing is important when working with real datasets. The Titanic dataset has both numeric and categorical data, so using a pipeline made the workflow cleaner and more professional.

## Challenges

One challenge was getting the preprocessing pipeline set up correctly. Numeric and categorical columns need different steps, so I had to make sure the `ColumnTransformer` matched the correct feature lists.

Another challenge was keeping the notebook organized so the results, visuals, and explanation all matched the technical modification.

## Conclusion

This project demonstrates how ensemble models can be used for classification.
By changing the dataset to Titanic survival, adding preprocessing, and tuning a random forest model, I was able to apply Module 5 skills to a new machine learning problem.
