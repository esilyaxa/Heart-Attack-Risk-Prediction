📌Project Overview

Built and evaluated multiple supervised machine learning models to predict heart attack risk using structured clinical data. The project focused on proper handling of class imbalance, rigorous model evaluation using ROC-AUC, and systematic hyperparameter tuning.

🧠Approach

Performed stratified train–test split before any resampling to prevent data leakage.

Applied oversampling only on the training set to address class imbalance.

Evaluated models using cross-validated ROC-AUC rather than accuracy.

Compared baseline and tuned versions of:

🌲Decision Tree

🌳Random Forest

✖️XGBoost

💡LightGBM

🐈CatBoost

Hyperparameter tuning was conducted using GridSearchCV with scoring='roc_auc'.

📈Results
Before Tuning
Model	      Train Acc     Test Acc     AUC
Decision Tree	1.00	      0.55	    0.49
Random Forest	1.00	      0.64	    0.49
XGBoost	        0.91	      0.60	    0.51
LightGBM        0.83          0.62      0.51
CatBoost        0.82          0.64      0.50

Tree-based models showed severe overfitting and near-random discrimination performance (AUC ≈ 0.5).

After Tuning
Model	      Train Acc     Test Acc     AUC
Decision Tree	0.73	      0.57	    0.51
Random Forest	0.74	      0.62	    0.49
XGBoost	        0.64	      0.64	    0.63
LightGBM        0.99          0.61      0.52
CatBoost        0.64          0.64      0.51

Tuned XGBoost achieved the highest ROC-AUC (0.63) and demonstrated strong generalization with balanced train and test performance.

🎯Key Takeaways

Accuracy alone is misleading for imbalanced medical datasets.

Proper train–test separation before oversampling is critical.

Hyperparameter tuning significantly improved XGBoost performance.

Tuned XGBoost was selected as the final model based on discrimination ability and generalization.