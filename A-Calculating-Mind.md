So far I've learned in Python how to

* Read csv files
* Create dataframes for structured data
* Merge/Join dataframes on a join column
* Sort dataframes on a column

The next step is use the data from these dataframes and calculate a new column. As I stated previously, I will use batting average - number of hits divided by at bats. First thing to do is to combine three tables: players, teams and batting statistics.

`bat_stats = pd.read_csv('players_career_batting_stats.csv')`

`player_stats = pd.merge(player_teams, bat_stats,left_on=['player_id','team_id'],right_on=['player_id','team_id'])`

The statistics file _players_career_batting_stats.csv_ is structured with many rows for a single player/team/year combination. These rows have splits for batting against right/left handed pitchers and whether it is the regular/post season. I am only interested in full splits for the regular season - or split_id = 1. Also, since the stats file has the whole historical record, I just want the current year, which is year = 1914.

I will create a new dataframe with just the columns I want and then filter them:

`player_avg = player_stats[['first_name','last_name','year','name','nickname','h','ab','split_id']]`

`player_avg = player_avg[(player_avg['split_id'] == 1) & (player_avg['year'] == 1914)]`

Now to create a calculated column of batting average:

`player_avg['avg']=player_avg['h']/player_avg['ab']`

This is power of an iterative program like Python - I know that there will be cases where a player will have no atbats, thereby creating a divide-by-zero situation. The beauty is that we can fix it after the fact (but first I need the numpy module:

`import numpy as np`






