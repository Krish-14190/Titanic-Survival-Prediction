# Titanic Survival Prediction – Decision Tree Classifier

## Project Overview
This project uses Machine Learning to predict whether a Titanic passenger survived or not using a Decision Tree Classifier.

The model uses passenger gender, class, age, and fare to make predictions.

## Objective
To understand the basic supervised machine learning pipeline, including data preparation, train-test splitting, model training, and evaluation.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Dataset
- Source: Seaborn Titanic Dataset
- Original Records: 891
- Records After Removing Missing Values: 714
- Features: Gender, Passenger Class, Age, Fare
- Target: Survival (0 = Did Not Survive, 1 = Survived)

## Model Details
- Algorithm: Decision Tree Classifier
- Maximum Depth: 4
- Random State: 42
- Training Data: 571 records
- Testing Data: 143 records
- Train-Test Split: 80:20

## Model Performance

| Metric | Result |
|---|---:|
| Baseline Accuracy | 59.4% |
| Decision Tree Accuracy | 79.7% |

### Confusion Matrix

| | Predicted Not Survived | Predicted Survived |
|---|---:|---:|
| Actual Not Survived | 72 | 13 |
| Actual Survived | 16 | 42 |

## Feature Importance

| Feature | Importance |
|---|---:|
| Gender | 54.51% |
| Passenger Class | 23.50% |
| Age | 13.76% |
| Fare | 8.24% |

Gender was the most influential feature in the model's predictions.

## Overfitting Analysis
Different Decision Tree depths (1 to 12) were tested by comparing training and testing accuracy.

The analysis helps understand how deeper trees can fit training data more closely but may perform poorly on unseen data.

## Key Learnings
- Data cleaning and preprocessing
- Handling missing values
- Encoding categorical features
- Train-test splitting
- Training a Decision Tree Classifier
- Evaluating accuracy and confusion matrix
- Comparing model performance with a baseline
- Understanding overfitting and feature importance

## Limitations
- Missing age values were removed, reducing the dataset from 891 to 714 records.
- Only four input features were used.
- The model is trained on a relatively small dataset.
- Results may vary with different train-test splits.
- Feature importance indicates the model's reliance on features, not causation.

## Conclusion
The Decision Tree Classifier achieved 79.7% test accuracy, outperforming the baseline accuracy of 59.4%.

This project provided practical experience with a supervised machine learning classification pipeline using Scikit-learn.