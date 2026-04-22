# Hyperparameter-Tuning-Nested-Cross-Validation
##Overview 
this project implements systematic hyperparameter tuning and nested cross validation to evaluate model performance more reliably.

The goal is to:

Optimize a Random Forest model using GridSearchCV
Visualize performance across hyperparameters
Compare biased vs. unbiased performance estimates using Nested Cross-Validation
Analyze selection bias across different model families

How to Run
  1-Install requirements
**pip install pandas numpy scikit-learn matplotlib seaborn**
2-Open the notebooks


## part 1 analysis 
The network search results show that **max_depth** has the greatest impact on the F1 metric. Performance improves with increasing depth starting from shallow values, but stabilizes at approximately 5, indicating a clear optimal point.

Increasing the number of estimators beyond 100 does not significantly improve performance, suggesting a diminishing yield.

The model does not show strong signs of over-allocation, as deeper trees do not improve performance. Medium complexity is optimal.

If I want to expand the network, I will explore parameters such as `min_samples_leaf` or `max_features`

## part 2 analysis 

The random forest model exhibits very little variance (0.0015), indicating stable and reliable performance.

The decision tree, on the other hand, shows greater instability, which is expected given that it is a high-variance model.

This means that GridSearchCV's results are more reliable for random forests than for decision trees.

This supports the principle that data used for adjustment should not be used for evaluation. Cross-validation provides a more accurate estimate, similar to a discrete test set.