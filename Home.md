# How to Use the Site

* [Players](https://github.com/joeyism/nnnba_website/wiki#players)
   * [Player View](https://github.com/joeyism/nnnba_website/wiki#player-view)
   * [Player View: Model Selected](https://github.com/joeyism/nnnba_website/wiki#player-view-model-selected)
* [Models](https://github.com/joeyism/nnnba_website/wiki#models)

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