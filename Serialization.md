# JSON Serialization
JSON data is used to store the character, class, map formation and save data.

# Character Stats
Character stats are pretty complicated owing to the sheer number of Fire Emblem games and how they've evolved over the years. Thus, the following:

|HP   |Str  |Mag  |Skl  |Spd  |Lck  |Def  |Res  |Con  |Mov  |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|

Note that some games do not have Constitution, others combine Strength and Magic, and still others combine Magic and Resistance.
In the event a game combines two or more stats, simply copy those stats; otherwise, a 0 will indicate that stat is unnecessary.

For more information, see the [Stats](Stats) page.

# Characters
```
{
	"name" : "Hector",
	"uniq" : "He",
	"gender" : 1,
	"loyalty" : 'f',
	"affinity": 't',
	"job" : "General",
	"level" : 20,
	"baseStats" : [ 48, 18, 18, 20, 10, 15, 30, 15, 20, 5 ],
	"curStats" : [ 48, 18, 18, 20, 10, 15, 30, 15, 20, 5 ],
	"growthStats" : [ 85, 50, 50, 10, 10, 30, 10, 10, 5, 0 ],
	"items" : [
		{
			"name" : "Brave Axe",
			"drop" : false
		},
		{
			"name" : "Silver Lance",
			"drop" : false
		},
	],
	"weapons" : [
		{
			"type" : "lance",
			"level" : 'a'
		},
		{
			"type" : "axe",
			"level" : 'a'
		}
	],
	"skills" : []
}
```

# Classes

# Maps

# Saves
