Now to switch gears. I've done the very basic steps of learning how to do stuff in Python. Now I actually want to be able to solve a really simple problem - namely what is the relation between basic batting and pitching stats and how much a team wins. This has been done very many times in a lot of different ways. In fact, I've done it using SQL, shell scripting and lpsolve (a linear programming solver). But we are staying away from SQL and trying to stay in the Python environment.

The basic statement of the problem:

1. I have sets of historical data of OOTP teams win-loss records.
2. I have corresponding sets of data for the teams hitting and pitching statistics.
3. The "model" is that the a linear relationship can be made between winning percentage and the set of stats
4. Solving the model is essentially finding what coefficient to put in front of each stat.

So first of all let's get the data sets all together:

`team_records = pd.read_csv('team_history_record.csv')`

`team_bat_stats = pd.read_csv('team_history_batting_stats.csv')`

`team_stats = pd.merge(team_records, team_bat_stats, left_on=['team_id','year'],right_on=['team_id','year'])`

`team_stats = team_stats[(team_stats['split_id'] == 0)]`

The split_id in the last line is for what kind of record it is for - regular season, postseason, etc. I am interested in the regular season as there are more data points.

The simplest thing to start with is to see if there a relationship between one batting stat and the number of wins the team makes. Right now I am not going to complicate things by using normalized stats. The obvious stat to start out with is the number of hits a team makes. Common sense says that the more hits a team has, the more wins. So lets see if that is true.

The website that I found to do this first linear regression (i.e. fitting a line) model is [Simple and Multiple Linear Regression in Python](https://towardsdatascience.com/simple-and-multiple-linear-regression-in-python-c928425168f9). The author uses the statsmodels module that is available by pip, we just need to import the api:

`import statsmodels.api as sm`

The arguments for the linear regression model are a set of numbers for the independent variables ("hits" in our example) and a set of numbers for the dependent variables - the numbers we are interested in "fitting". Essentially it is the basic algebraic line equation:

`y = ax + b`

In fact, x,y,b can be matrices and vectors of multiple dimensions, depending on the number of independent variables. But we'll get there later. Here is how the 1D model is set up:

`X = team_stats['h']`

`y = team_stats['w']`

`X = sm.add_constant(X)`

These are then input into the statsmodels api as:

`model = sm.OLS(y, X).fit()`

_OLS_ is the ordinary least squares method of linear regression. Once the model is set up then all that is needed is to do the model solving or prediction:

`predictions = model.predict(X)`

To see the summarized results just call the summary function:

`model.summary()`

I won't reproduce the results (there is a ton of information on the model and the characteristics of the fit.) The main thing is to notice if there is a correlation. This is done through the R^2 correlation coefficient. Our result is

`R^2 = 0.886`

So there is a sizable correlation to the question of whether wins goes up with hits! This algorithm can be extended to multiple variables just by modifying the initial vector X:

`X = team_stats[['h','k','d','t','hr','sb','cs','bb']]`

Here I extended the vector to strikeouts, doubles, triples, homeruns, stolen bases, caught stealing and walks. As expected, I got a better correlation a R^2 of 0.98. The unexpected finding was that the coefficient for strikeouts was positive - the more strikeouts the more wins! One hypothesis for this is that strikeouts could be correlated themselves with another variable - say, homeruns, which have a stronger effect. Some teams put with a slugger striking out over 100 times a season if they can get 40 to 50 homeruns out of them. 

