# How to Use the Site

This documentation is to describe how to use [NNNBA](https://nnnba.herokuapp.com/). There are 2 main views: [Players](https://github.com/joeyism/nnnba_website/wiki#players) and [Models](https://github.com/joeyism/nnnba_website/wiki#models). Players describe player and their stats, while Models describe each player's calculated value based on the models, along with the details of what each model values.

* [Players](https://github.com/joeyism/nnnba_website/wiki#players)
   * [Player View](https://github.com/joeyism/nnnba_website/wiki#player-view)
   * [Player View: Model Selected](https://github.com/joeyism/nnnba_website/wiki#player-view-model-selected)
* [Models](https://github.com/joeyism/nnnba_website/wiki#models)
   * [Coefficients](https://github.com/joeyism/nnnba_website/wiki#coefficients)   
   * [Example Usage](https://github.com/joeyism/nnnba_website/wiki#example-usage)


## Players
![Main Page](https://raw.githubusercontent.com/joeyism/nnnba_website/master/wiki/images/main_01.png)

The main page displays all NBA players from last year, with how much they got paid (PAID ▴) and how much they'll get paid in the 2017-18 season (PROJECTED SALARIES ▴). Both columns can be sorted. There's a search bar which allows you to search for specific players, as can be seen from the image below

![Search for a player](https://raw.githubusercontent.com/joeyism/nnnba_website/master/wiki/images/main_02.png)

Each player's name is clickable, which leads to details about that player.

## Player View
![Seth Curry](https://raw.githubusercontent.com/joeyism/nnnba_website/master/wiki/images/player_without_model.png)

This page shows the player's relevant stats from 2016-17 season, from basic stats like no. of games won, no. of rebs, to more advanced stats like TS%, PIE, etc. Salary from 2016-17 season and future 2017-18 salary is also shown. 

There's a dropdown menu that allows you to select a specific model.

## Player View: Model Selected
![Seth Curry](https://raw.githubusercontent.com/joeyism/nnnba_website/master/wiki/images/player_with_model.png)

By selecting a specific model, an additional field of **WORTH** is shown. This field is the calculated value, based on the selected model. For example, from the image above, the model [Bayes Ridge](http://scikit-learn.org/stable/auto_examples/linear_model/plot_bayesian_ridge.html) has calculated, based solely on Seth Curry's stats last year, that he is actually worth $7,929,546.49 instead of the $3,028,410.00 that he is getting paid. To see details the model details, click on [View Model Details]((https://github.com/joeyism/nnnba_website/wiki#models)

# Models

![Model](https://raw.githubusercontent.com/joeyism/nnnba_website/master/wiki/images/model_avg.png)

Each model takes in the stats (same ones that are displayed in the [Player View](https://github.com/joeyism/nnnba_website/wiki#player-view) ), and computes to find the player's value. Each model is sorted by calculated **WORTH**.

There are 9 models available:
* [linear regression](http://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html)
* [lasso](http://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LassoCV.html)
* [ridge](http://scikit-learn.org/stable/modules/generated/sklearn.linear_model.RidgeCV.html)
* [bayesian ridge](http://scikit-learn.org/stable/modules/generated/sklearn.linear_model.BayesianRidge.html)
* [keras regressor](https://keras.io/scikit-learn-api/)
* [XGBoost](http://xgboost.readthedocs.io/en/latest/python/python_api.html)
* [ElasticNet](http://scikit-learn.org/stable/modules/generated/sklearn.linear_model.ElasticNet.html)
* [TheilSen](http://scikit-learn.org/stable/modules/generated/sklearn.linear_model.TheilSenRegressor.html#sklearn.linear_model.TheilSenRegressor)
* avg, which averages Bayesian Ridge, Lasso, and ElasticNet

A player's **WORTH** is calculated based on their stats from the previous season, and **VALUE DIFFERENCE** is the `WORTH - PROJECTED SALARIES`, where Projected Salaries is the 2017-18 salary. A positive Value Difference means the player is underpaid, and a negative Value Difference means the player is overpaid.

![Search for a player](https://raw.githubusercontent.com/joeyism/nnnba_website/master/wiki/images/model_avg_search.png)

It is still possible to search for a specific players to view their calculated worth and value difference. It is also possible to click on each player's name, which will take you back to the [Player View](https://github.com/joeyism/nnnba_website/wiki#player-view) page.

## Coefficients
Some of the models surfaces the coefficients. The higher a coefficient is, the more it correlates to a higher salary. Different models has different coefficients calculated, and it is actually quite interesting to see the differences. 

### Example Usage
![Coefficient](https://raw.githubusercontent.com/joeyism/nnnba_website/master/wiki/images/coef.png)

For example, the image above shows that Bayesian Ridge has calculated that higher MIN/G and PTS/G is highly correlated with the value of a player, based on last year's stats. This makes sense, as expensive superstars have a tendency to play more minutes. The next most important stat is REB, which is found to be a lot more important to AST. This is probably due to the smaller pool of big men in the league, and we are at the golden age of point guards. It is also (in my opinion) easier for an average player to get an assist than a rebound, as getting consistently high rebounds usually require height and/or athleticism. Wins are obviously weighted positively. An interesting stat is the importance of FTM and FGM, which propels players like DeRozan (7.4 FTM, 9.7 FGM) and Isaiah Thomas (7.8 FTM, 9.0 FGM) to be deemed very valuable. 
