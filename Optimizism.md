Now to switch gears. I've done the very basic steps of learning how to do stuff in Python. Now I actually want to be able to solve a really simple problem - namely what is the relation between basic batting and pitching stats and how much a team wins. This has been done very many times in a lot of different ways. In fact, I've done it using SQL, shell scripting and lpsolve (a linear programming solver). But we are staying away from SQL and trying to stay in the Python environment.

The basic statement of the problem:

1. I have sets of historical data of OOTP teams win-loss records.
2. I have corresponding sets of data for the teams hitting and pitching statistics.
3. The "model" is that the a linear relationship can be made between winning percentage and the set of stats
4. Solving the model is essentially finding what coefficient to put in front of each stat.