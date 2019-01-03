Whilst looking for data science jobs it is readily apparent that Python is one of the most used tools. However, I think it has to be used with a lot of add-ons or modules that extend its capabilities. This is one of the reasons why open source is a **good thing**.

My first problem to solve now that I have the data and the Python environment is how to get the data into it. The data is in csv format - and has a lot of related files that are related by keys (such as team id, player id, year etc.). SQL is made for this by using foreign keys and constraints, but how does Python do this? And how to load csv into python?

Let's tackle the loading first. There is the standard csv module that I will try.

`import os
import csv

os.chdir('working directory')
with open('teams.csv', newline='') as csvfile:
	reader = csv.DictReader(csvfile)
	for row in reader:
		print(row['name'], row['nickname'])

New York Jacks
Philadelphia Sun Kings
Brooklyn Skyrockets
St. Louis Patrollers
San Antonio Viceroys`



