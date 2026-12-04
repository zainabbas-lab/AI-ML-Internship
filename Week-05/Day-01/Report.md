# Week 5 Day 1 – Multi-Model Hyperparameter Optimization Challenge

## 1. Objective
The objective of this project was to compare different machine learning models and hyperparameter optimization techniques to improve model performance.

## 2. Dataset
- Dataset: California Housing Dataset
- Total Records: 20,640
- Number of Features: 8
- Target: Median House Value

## 3. Baseline Models
The following models were trained:
- Ridge Regression
- Support Vector Regression (SVR)
- Random Forest Regressor
- Gradient Boosting Regressor

## 4. Hyperparameter Optimization
Three optimization techniques were explored:
- Grid Search
- Random Search
- Bayesian Optimization

Gradient Boosting achieved the best tuning RMSE of approximately 0.4646 using Bayesian Optimization.

## 5. Model Comparison
Different optimization methods were compared using RMSE, execution time, and improvement over baseline performance.

Gradient Boosting showed the strongest overall improvement.

## 6. Efficiency Analysis
Tuning efficiency was calculated using RMSE improvement divided by tuning time. Gradient Boosting with Grid Search achieved the highest tuning efficiency in this experiment.

## 7. Meta-Learning
Dataset characteristics were extracted, including dataset size, number of features, mean, and standard deviation.

A Random Forest classifier was trained to predict the best algorithm. It correctly predicted all five training samples, but more samples are needed to test its generalization.

## 8. Ensemble Learning
Ridge, Random Forest, and Gradient Boosting were combined using Voting Regressor.

- Ensemble RMSE: 0.5349
- Ensemble R² Score: 0.7817
- Best Individual Model: Gradient Boosting

## 9. Final Conclusion
This project provided practical experience with hyperparameter optimization, model evaluation, meta-learning, and ensemble methods.

Gradient Boosting achieved the best overall results in the experiments. The project also showed that combining multiple models does not always improve performance.
