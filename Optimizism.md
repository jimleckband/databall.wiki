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

<class 'statsmodels.iolib.summary.Summary'
                            OLS Regression Results                            
==============================================================================
Dep. Variable:                      w   R-squared:                       0.886
Model:                            OLS   Adj. R-squared:                  0.886
Method:                 Least Squares   F-statistic:                 3.611e+04
Date:                Sun, 06 Jan 2019   Prob (F-statistic):               0.00
Time:                        15:24:01   Log-Likelihood:                -16516.
No. Observations:                4666   AIC:                         3.304e+04
Df Residuals:                    4664   BIC:                         3.305e+04
Df Model:                           1                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
const          1.6676      0.273      6.114      0.000       1.133       2.202
h              0.0547      0.000    190.021      0.000       0.054       0.055
==============================================================================
Omnibus:                       38.443   Durbin-Watson:                   0.958
Prob(Omnibus):                  0.000   Jarque-Bera (JB):               59.967
Skew:                           0.021   Prob(JB):                     9.51e-14
Kurtosis:                       3.554   Cond. No.                     2.12e+03
==============================================================================

Warnings:
[1] Standard Errors assume that the covariance matrix of the errors is correctly specified.
[2] The condition number is large, 2.12e+03. This might indicate that there are
strong multicollinearity or other numerical problems.>

