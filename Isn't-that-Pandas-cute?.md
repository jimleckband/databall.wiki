I've got pandas on my system now. My situation right now is that I have a couple of csv files that need to be joined to get data out of them. I have data on players, teams, and batting statistics. The first task I will do will be to output players names and their teams.

In my previous challenge, I used the csv module to read the data files. Now I need to replicate that with pandas:

`import pandas as pd`

`import os`

`os.chdir(.../...)`

`teams = pd.read_csv('teams.csv')`

`teams.loc[0:10,['name','nickname']] <- Print out the first 11 names and nicknames of teams.csv`

`            name    nickname`
`0       New York       Jacks`
`1   Philadelphia   Sun Kings`
`2       Brooklyn  Skyrockets`
`3      St. Louis  Patrollers`
`4    San Antonio    Viceroys`
`5      Baltimore    Veterans`
`6         Boston  Satellites`
`7     Cincinnati     Tracers`
`8         Albany   Albacores`
`9        Buffalo     Beetles`
`10     Rochester       Blitz`

Cool! I assume I know how to do that with players.csv:

`players = pd.read_csv('players.csv')`

`players.loc[0:10,['first_name','last_name']]`

   `first_name  last_name`
`0      Gerald   Thompson`
`1      Ronald    Shelton`
`2       Steve    McQueen`
`3      Martin      Smith`
`4       Pedro     Aviles`
`5     Antonio  Rodriguez`
`6     Stanley    Elliott`
`7        Jack     Parker`
`8    Clifford   McDonald`
`9      Miguel     Guerra`
`10      Craig     Kelley`

Now to print out the players names and their teams - or better yet create a dataframe (that is what "pd" is) that has them. 

`player_teams = pd.merge(players, teams, left_on='team_id', right_on='team_id')`

This is an inner join where I only get players that have team ids. Which is fine for this case. There are players that don't have teams - they are free agents or retired. I'm not considering them for now.

Let's see what this looks like:

`player_teams.loc[0:10,['first_name','last_name','name','nickname']]`

`   first_name last_name          name nickname`
`0       Jorge     Gomez  Wakefield HS     Owls`
`1         Dan    Graham  Wakefield HS     Owls`
`2      Martin     Ortiz  Wakefield HS     Owls`
`3      Lonnie     Young  Wakefield HS     Owls`
`4        Mike   Wheeler  Wakefield HS     Owls`
`5       Tomas     Lopez  Wakefield HS     Owls`
`6       Steve   Randall  Wakefield HS     Owls`
`7       Peter  Andersen  Wakefield HS     Owls`
`8        Jack  McCarthy  Wakefield HS     Owls`
`9       Henry    Thomas  Wakefield HS     Owls`
`10       Cris    Flores  Wakefield HS     Owls`

I assume that an artifact of the join is that I can't control how the players come out. How can I sort them by last name? There is a sort function, but I only got it to work by creating a new data frame:

`player_sort = player_teams.sort_values(by=['last_name'])`

`print player_sort[['first_name','last_name']]`

     `first_name    last_name`

`3613      Trent       Abbott`

`1390      Jason       Abbott`

`4764       A.J.       Abbott`

`3912     Steven       Abbott`

`3115     Dwayne    Abernethy`


