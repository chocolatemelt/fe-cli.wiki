# Skills
Skills are a core part of FE-CLI. Characters have up to 5 skills and 1 personal skill, for a total of 6 skills. Skills range from being as simple as stat buffs (HP+5) to AoE map-affecting skills (Savage Blow). Skills can have certain triggers, affect characters, affect the map, and even add an action that a character can use (Pivot).

# Architecture
Skills are pretty complex. Because of the wide variety of applications, there are a couple child classes that will handle their actions differently:

### feSkillStat
These are the simplest skills, and simply add a raw ```feStat``` bonus to the character.

### feSkillPreCombat
These are skills that affect how combat plays out, such as Astra (5 repeated attacks).

### feSkillCombat
These are skills that affect a single combat scene, such as Luna (calculate damage as if halved Def/Res).

### feSkillAction
These are skills that affect the game state in some way, through an action the unit can take, such as Pivot.

### feSkillPreMap
These are skills that affect the game state in some way before combat.

### feSkillPostMap
These are skills that affect the game state in some way after combat, such as Savage Blow (enemy and adjacent enemies take 7 damage after combat).

All skills are to be implemented as singletons that implement one of the previous named child classes. Each of them will have a uniquely overloaded ```apply()``` method or similar. Through dynamic casting, we run through the list of skills a character has for each phase of the game in which a skill will be used, and call the relevant method. While it's possible that we could implement each skill as a static method, such as ```static void luna()``` for the Luna skill, that would
require a large function to iterate through available skills for each phase.
