League-of-Legends-Predictive-Baron-Model

A project that attempts to predict the number of total Barons a team will secure based on team-level stats.

## Introduction

## Data Cleaning

## Univariate Analysis

<iframe
  src="univariate analyses/player_iqr.html"
  width="1000"
  height="300"
  frameborder="0"
  style="display: block; margin: 0 auto;"
></iframe>

<iframe
  src="univariate analyses/player_univariate.html"
  width="1000"
  height="600"
  frameborder="0"
  style="display: block; margin: 0 auto;"
></iframe>

<iframe
  src="univariate analyses/team_iqr.html"
  width="1000"
  height="300"
  frameborder="0"
  style="display: block; margin: 0 auto;"
></iframe>

<iframe
  src="univariate analyses/team_univariate.html"
  width="1000"
  height="600"
  frameborder="0"
  style="display: block; margin: 0 auto;"
></iframe>

## Bivariate Analysis

## Interesting Aggregates

## NMAR Analysis

## Missingness Dependency

## Hypothesis Testing

## Problem Identification

Prediction Problem: How many Barons will a team score based on certain features/information found before 25 minutes? These features are defined in team_predictors as: ['killsat20','deathsat20','goldat20','golddiffat20','csat20','assistsat20','firsttothreetowers','firstmidtower','xpdiffat20','firsttower','xpat20','heralds']

## Baseline Prediction Model

## Final Model

#### Feature Engineering

Kills/deaths/assists provide useful information that we can lose if we only look at one at a time. For instance, kills alone do not determine whether a team is leading, we need to know the number of deaths in order to determine whether a team with high kills is in the lead, or whether the game is particularly bloody. Additionally, number of assists help us gauge how much a team is roaming and how often group fights vs. solokills are occurring. Thus, we need to engineer new features that allow us to analyze ratios between kills, deaths, and assists to ensure that when XGBoost chooses a split, it is choosing a split on kill/death balance and fight participation instead of approximating these values from raw counts. However, it is important to note that botlane is a duo lane, and can contribute to number of assists without indicating roaming/group play. Thus assists are not a pure measure of team-coordinated play.

2 engineered features:
- $\text{kdaat20} = (\text{killsat20} + \text{assistsat20}) / (\text{deathsat20} + 1)$
- $\text{assistsperkillat20} = \text{assistsat20} / (\text{killsat20} + 1)$

We don't need to worry about correlation between other predictors because XGBoost and other tree models choose splits greedily. However, it will choose correlated features arbitrarily, and will result in problems with interpretation rather than model performance. Currently, I am more concerned with prediction accuracy rather than interpretability, and won't drop the correlted features. A lot of features that are correlated are related to economy and number of kills (golddiffat20, goldat20, killsat20, xpdiffat20, assistsat20). Althought golddiffat20 and goldat20 are highly correlated, they indicate two different metrics, particularly golddiffat20 indicates how much stronger a team is, while goldat20 indicates the actual strength the team is at. This difference is important, because Baron can only be contested if the team has enough items, which requires a certain amoutn of gold and xp in the first place to be strong enough to take Baron without wasting game time. Thus, the correlated features will be kept as is.



#### Testing Hyperparameters with GridCV

I decided to choose learning_rate, max_depth, and subsample as the parameters GridSearchCV will optimize. I also enabled early stopping in order to allow the model to stop once error no longer improves significantly, which will find the most efficient number of boosting rounds to complete. Number of trees/boosting rounds, learning rate, and max depth are the standard 3 hyperparameters to manipulate when trying to balance overfitting/variance and underfitting/bias. Because my data is somewhat noisy based on the arbitrary predictors, I selected a high ceiling for the number of boosting rounds (n_estimators) and balanced it with a low learning rate options (< 0.1) and max depth options (2,3,4). I also chose to test subsample as a hyperparameter to also reduce the chance of overfitting to too much data and to see if the model can produce consistent accurate results with faster training.

I decided to hard code early stopping rounds to 50 because I reasoned that although our number of barons is somewhat noisy, it doesn't necessitate early stopping of much higher, and the options I selected for learning rate and max depth should account for the noise in the dataset.

Based on the three runs of GridSearchCV, using only the engineered features produces the best model by a very slight margin. The best run of the 'engineered_only' model beats the best 'raw-and-engineered' model by about $0.03$% in its CV RMSE $R^2$, which is not a large improvement, but is better nonetheless. The 'engineered_only' model also beat the 'raw_only' model by about $0.04$% in its CV RMSE.

## Fairness Analysis

To conduct fairness analysis, we will be comparing a team's side. We choose side because in-game, Baron pit (where baron spawns) sits on red side (the upper left corner of the map) with an open entrance towards blue side (the bottom left corner of the map) This allows for blue side to go to Baron more directly because the pit is walled off from red side, who have to walk around the wall to get to Baron. However, this wall also can benefit red side in niche cases, as the wall blocks vision on the red side, giving them the opportunity to make a sneaky play by sweeping in and stealing the kill credit of Baron.

Group X: Blue Side

Group Y: Red Side
