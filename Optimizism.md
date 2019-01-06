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

The website that I found to do this first linear regression (i.e. fitting a line) model is [Simple and Multiple Linear Regression in Python](https://towardsdatascience.com/simple-and-multiple-linear-regression-in-python-c928425168f9)
