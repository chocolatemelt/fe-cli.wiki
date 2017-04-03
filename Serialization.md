# JSON Serialization
JSON data is used to store the character, class, map formation and save data.

# Characters
```
{
	"name" : "Hector",
	"uniq" : "He",
	"gender" : 1,
	"loyalty" : 'a',
	"affinity": 't',
	"job" : 'general',
	"supports" : [
		"eliwood" : 'd',
		"lyn" : 'd',
		"oswin" : 'd',
		"matthew" : 'd',
		"serra" : 'd',
		"farina" : 'd'
	],
	"weaponrank" : [
		"lance" : 'a',
		"axe" : 'a'
	],
	"current_level" : 20,
	"base" : [48, 18, 18, 20, 10, 15, 30, 15, 20, 5],
	"current" : [48, 18, 18, 20, 10, 15, 30, 15, 20, 5],
	"cap" : [60, 30, 30, 35, 15, 20, 40, 25, 30, 10],
	"bonus" : [5, 0, 0, 0, 0, 0, 0, 0, 0, 0],
	"growth" : [85, 50, 50, 10, 10, 30, 10, 10, 5, 0],
	"current_experience" : 0,
	"activeSkills" : [],
	"inactiveSkills" : [],
	"bag" : [
		"fe6_brave_axe" : 30,
		"fe6_silver_lance" : 20
	],
	"equipped" : 0,
}
```


# Character Stats
Character stats are pretty complicated owing to the sheer number of Fire Emblem games and how they've evolved over the years. Each character's stats is stored in a feStats class. This is basically a list of integers with each stat seen in some iteration of a game getting its own value. Thus, the following:

|HP   |Str  |Mag  |Skl  |Spd  |Lck  |Def  |Res  |Con  |Mov  |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|

Note that some games do not have Constitution, others combine Strength and Magic, and still others combine Magic and Resistance. In the event a game combines two or more stats, simply copy those stats; otherwise, a 0 will indicate that stat is unnecessary.

For more information, see the [Stats](Stats) page.

# Classes
Soon(TM)

# Maps

# Saves
