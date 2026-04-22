XGBoost is a gradient-boosting library that improves upon decision trees and regularly outperforms random forests.  

Just `import xgboost as xb`, grab your data, and convert with `dtrain = xgb.DMatrix(X, label=y)`

For params, you can read more about it, but the important ones we're using:  
max depth is how deep the decision trees can go; bigger max_depth means higher chance  for overfitting. 0 means no limit.  
tree method is what kind of gradient-boosting tree method to use; exact is super slow, approximate is much faster. thus, we are using approx  
objective is what you're testing for; regression squared is what we're doing for correlation  
