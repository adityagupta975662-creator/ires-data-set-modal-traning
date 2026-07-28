# Iris Flower Classification 🌸

A machine learning project that classifies Iris flowers into three species 
(Setosa, Versicolor, Virginica) using a Random Forest Classifier, with full 
exploratory data analysis (EDA) beforehand.

## Dataset
- **Source:** Iris dataset (150 samples, 4 features, 3 classes)
- **Features:** sepal_length, sepal_width, petal_length, petal_width
- **Target:** species

## Project Workflow
1. **EDA** — Pairplots, correlation heatmap, and boxplots to understand 
   feature relationships and class separability before modeling.
2. **Preprocessing** — Label encoding of the target variable, train/test split.
3. **Model Training** — Random Forest Classifier (100 trees).
4. **Evaluation** — Accuracy, classification report, confusion matrix, 
   and feature importance analysis.

## Key Findings
- `petal_length` and `petal_width` are highly correlated (0.96) and are the 
  strongest predictors of species (feature importance: ~0.43 each).
- `sepal_width` has negligible importance (~0.015) — confirmed by both EDA 
  and the trained model.
- Setosa is classified with 100% accuracy. All misclassifications occur 
  between Versicolor and Virginica, which show slight overlap in petal 
  measurements.

## Results
- **Accuracy:** 90%
- Confusion matrix and feature importance graphs included in the notebook.

## Tech Stack
- Python
- pandas, numpy
- matplotlib, seaborn
- scikit-learn

## Next Steps
- Add cross-validation to check result stability.
- Test on a more complex dataset.

## Author
Aditya Gupta — B.Tech CSE (AI/ML) student, learning ML step by step.
