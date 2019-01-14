Whilst looking for data science jobs it is readily apparent that Python is one of the most used tools. However, I think it has to be used with a lot of add-ons or modules that extend its capabilities. This is one of the reasons why open source is a **good thing**.

My first problem to solve now that I have the data and the Python environment is how to get the data into it. The data is in csv format - and has a lot of related files that are related by keys (such as team id, player id, year etc.). SQL is made for this by using foreign keys and constraints, but how does Python do this? And how to load csv into python?

Let's tackle the loading first. There is the standard csv module that I will try.

`import os`

`import csv`

`os.chdir('working directory')`

`with open('teams.csv', newline='') as csvfile:`
	`reader = csv.DictReader(csvfile)`
	`for row in reader:`
		`print(row['name'], row['nickname'])`

Partial results:

`New York Jacks`
`Philadelphia Sun Kings`
`Brooklyn Skyrockets`
`St. Louis Patrollers`
`San Antonio Viceroys`

OK, I can access the data. However the data right now isn't doing anything. How to make it ready to be manipulated? Well, I need a goal. One of the most basic baseball statistics is batting average - the ratio of hits to at bats. I will break the problem into many parts, not the least because the data is broken into many parts. The goal is to print out lines with these fields: Player name, team, batting average (in 3 decimal places).

So the first step is to print out the player names and teams. This is going to need some hooking between the player files and the team files. And this comes to another impasse - the csv package alone is not going to get me there without a lot of custom code. The intertubes tells me that Pandas and Numpy are the bomb for this kinda thing. So lets pip them in.

`pip3 install pandas`

This installs pandas and numpy - so we are set. The next post will go through my initial data manipulation.

