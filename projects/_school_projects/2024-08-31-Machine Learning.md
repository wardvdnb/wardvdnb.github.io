---
layout: post
title: Machine Learning - Regression task
subtitle: Predicting gokart rentals using ML
thumbnail-img: /assets/img/ML_MAE.png
tags: [Python, Pytorch, Scikit-learn, Neural Networks, Regression, Machine Learning, Kaggle]
comments: true
---

The project of the course *Machine Learning* was a regression task for predicting gokart rentals based on variables like date, hour, temperature, wind, humidity, etc. To make things more interesting, a kaggle competition was set up with everyone in the class competing for the highest score on the leaderboard.

### Implementation:

I went about this projected in a structured manner, everything was implemented in a python notebook, which was divided into the following sections:

1. Data Exploration
2. Preprocessing
3. Model selection and tuning
4. Results
5. Analysis

No GPU was used, all models were trained using sklearn. In the early stages, SGDRegressor was used, before moving on to Support Vector Machine, Random Forest and eventually XGBoost, which had a substantially better performance than the other algorithms. Then an attempt was made at training a neural network but it proved quite difficult and time-consuming to find a good set of parameter values. After that a final model was trained using KNN, but performance was also suboptimal. The analysis contains all Mean Absolute Errors found during the cross-validation of those models, with a more in-depth analysis of the XGBoost and Neural Network performances.

#### Data Exploration

For data exploration, I made various observations:
- different scales across the features, with a mixture of categorical and numerical data
- some outliers were present, we can rescale using a robustscaler
- confirmed that samples were taken every hour
- took note of holidays, non-functioning days
- looked at the correlation of variables, where for example dew point temperature and temperature served a similar purpose for our task
- observed the nonlinear nature of our data

![Variable Correlations](/assets/img/ML_correlations.png)
*Correlations of all variables*

#### Preprocessing

For preprocessing the following concerns were adressed:
- Dealing with null-values
- Feature extraction
- Feature selection
- Handling categorical data in our regression model
- Normalizing the data
- Dealing with outliers
- Make a distinction between data for tree-based models and non tree-based models, this is because some models like KNN might interpret labels in numerical form as distances, resulting in suboptimal performance.

#### Model selection and tuning

The models I considered were the following:
- XGBRegressor
- Support Vector Machiee
- ElasticNet
- RandomForest
- SGDRegressor
- KNN
- NN

For tuning I used gridsearch cross validation, and for feature selection I used sklearn's *SelectKBest* with "f_regression" which selects the k best features according to the correlation between that feature and the target variable (treating it as a linear regression problem). During the GridSearch it was usually found that the maximum amount of features was most optimal. 

#### Results and analysis

I consider the cross validation scores (5 fold) of all the finetuned models, then make a differentiation between tree-based dataset and nontree-based dataset in order to confirm that they are helpful to the appropriate models.

![MAE scores](/assets/img/ML_MAE.png)
*MAE Scores of all models*

I suspected the tree-based models such as RandomForest and XGBRegressor would perform better on my tree-based training set. When looking at the graph this confirms our feature encoding approach did its job in this regard. We also notice that Random Forest, Neural Network and XGB are the best performing models, prompting me to move forward with NN and XGB for a more in-depth analysis.

Actual vs Predicted             |  Learning curves
:-------------------------:|:-------------------------:
![ML predictions](/assets/img/ML_predictions.png)  |  ![ML Learning Curves](/assets/img/ML_learning_curves.png)

Finally, we observe plots such as the ones above: actual vs. predicted, residual plots and learning curves. I observed that an increase in sample size might result in diminishing returns for both models. Rather than adding more data, they might benefit more from further hyperparameter tuning (especially the neural network) or feature engineering.

Thanks for reading!
