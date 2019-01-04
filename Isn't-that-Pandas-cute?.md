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

