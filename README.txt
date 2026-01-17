ALL CREDITS TO THE ORIGINAL X6 TWEAK'S TEAM
AND VIRAL NIGHTMARE TEAM
AND X CORRUPTED TEAM
AND N'S TWEAKS TEAM
AND PEOPLE FROM DISCORD THAT GAME ME TIPS
AND ALL THE YOUTUBERS THAT TALKED ABOUT THIS GAME
AND (you get the idea)
i got lots of ideas from them and lots of different people

i just made a config to their patcher program
i dont even know how to code stuff to the ps1
feel free to mod my work, add it to your mods and works
knowledge, and mods, should be free
as so, this mod should be FOSS

FREE AND OPEN SOURCE

any discoveries about the inner engine of X6
and its misterious design, shall be documented in this readme
values, memory shnenigans, prototype behaviours, the works
and if i ever discover how, i document it here, now... the mistery

	"HOW"
	the entity composed of missing sprites
	now called and properly understood
	its name being

	"NIGHTMARE x" works...

"he is my personal mistery, as i mod the game further...
	is he still in the game's code ?
	can i re-enable it ? Is He a BOSS ?
	how much of him is inside of the game as of now ?
	can i port X4's or X5's code to make him a boss ?
	is the game on the same engine ? too many misteries to solve.
	too little time to release. Must Investigate Further"

This document shall record the findings about him.
Note: Whenever i metion Buster / Saber
I always mean X Buster And Z Saber
AND X's Saber and the Z Buster
unless otherwise stated

Version 1.9.5
"????"
-- Hitbox Adjustments

Version 1.9.4
"The Eepy Update"

-- Re-Enabled The Missing Hitboxes
	Should Deal with Nightmare X
	FOR NOW

-- Guard Shell now... GUARDS the player
	given new hitboxes
	and damage numbers
	lets see how this goes

-- Nightmare Effects Tweaked AGAIN
	Damage Numbers Tweaked Even Further
	Should Mean the player is able to deal with them
	Using only the buster and or saber

TODO LIST: Draw Missing Sprites ASAP
	This should Fix X's Missing Nightmare-ish Sprites

Version 1.9.3
"I'm too far deep to go back now, i'm in the depts of the spaghetti code!"

- Falcon armor damage values buffed as to match ULTIMATE's armor
	that means the armor is able to oneshot certain enemies
	"piercing" doesnt properly work still
	as game code implies that's vanilla behaviour
- Revised lots of unecessary "?" collision and hitboxes
	disabled most of them, the ones that didnt seem
	to actually do anything
- Z-Buster now ignores most if not all "enemy shield" collision
	should make the game lag less and give players a new option
- entirely removed "nighmare dark" from the game
	i have plans for its code for later.
	they involve a "sigma rework"
- Also, i dont know if i documented this yet but
	you can air dash out of a dash jump
	you can also double jump out of a dash jump
	this has been in the game from AGES AGO
	so play with that in mind
	the reasoning is, as always, empowering the player
- High MAX is able to be defeated buster only / shadow armor
	this restores "prototype" behaviour
	that i loved and i included in the game
	for that reason only
	no boss should be unbeatable buster only
- High JUMPS have been GREATLY BUFFED
	they are able to latch to most ceilings in the game
	SO MORE OPTIONS YOU HAVE IT NOW
- Removed Nightmare X
"i always come back"

TODO LIST: as of 1.9.3
- Zero's Live's Counter still broken and displaying even with "unlimited lives" activated
- Stuff that shouldnt collide still collides, must be "Nightmare Iron" table
- Implement missing sprites, mostly regarding blade and or shadow armor
- Draw and post online the missing sprites
	FOR FREE!
	if i cant implement the myself
	someone else can!

- Remove "extra bugs" from game's code by brute force
- give MORE weakness' to stage and or nightmare effects
	empowering player creativity

- move important stuff out of secret/nightmare areas
	as players SHOULD be able to collect everything in ONE GO
	if they route and or plan accordingly
	increasing replayability

- X's midstage charge shot and lemons still go through Inami temple's and Trash Compactor's
	Moving Platforms
	Needs fix, must be related to damage / collision tables
	Most likely "common enemy" or "common shield" tables
	I have to investigate which ones are causing this bug
	That is harmless, bug cause visual oddities

- Use AN ACTUAL PS1 DEBUGGER to make changes and or patches to the game's memory
	to see what is breaking / handling collision
	> why, WHY DIDNT I THINK OF THIS EARLIER !?

NOTE DO SELF: DEAL WITH NIGHTMARE X ASAP
	as to clarify: The appearence / Entitiy Known as "Nightmare X"
	is a collection and or apparition provenient of the game's deep and unknown
	ancient spaghetti code, must investigate further, might yield useful results

Version 1.9.2 - The DreamGate update
- Disabled LOTS of unecessary collisions
- like, LOTS OF THEM, the game code must be broken at this point
	but it needs proper playtesting
	at worst, the games lags less
	at best, i've fixed lag and crashes i've been having on original hardware

- Falcon armor SHOULD be able to pierce anything really
	i disabled most of the charge shot collisions with things that
	dont really are enemies
	but damage values are still in the game's code as a failsafe
- Removed Nightmare X

Version 1.9.1 - The Midnight Crew's Hotfix
- Falcon's Charge Shot should be able to PIERCE enemies now
- Fixed MORE funny yet harmless bugs about colision / hitboxes
- Removed Nightmare X

	For now, work should be done on missing sprites
	As so, the project might seem asleep
	But i'm working as i type this

Version 1.9
This should be the last bugfix before 2.0
- Fixed more collision bugs related to the falcon armor not piercing
- Falcon's Charge Shot Buffed
- Nightmare Effects are able to be dealt with using only the buster / saber
- High Max should be beatable using only buster / saber

	To:Do
	Test on "original" hardware

Version 1.8
OH GOD WHY DOES MANY STUFF EVEN USE THE "nightmare iron" TABLE
- Even MORE bugfixes related to stuff colliding where they shouldn't

Version 1.7
- Fixed MORE collision bugs related to the X buster / Z-Saber
	most of them were related to things that shouldn't take tamage but were taking
	also high max related, he wasn't taking damage from the saber combos / air slashes

Version 1.6
- Fixed some collision bugs regarding enemy shields
- Sabers should go through most shields now.

Version 1.5
- Falcon armor re-enabled
- Falcon's Charge Shots Should Ignore Shields
- Plasma Shots also ignore shields now

Version 1.4
- Fixed some bugs introduced in 1.3
- High max has proper buster vunerability
- some enemy shields have their weakness reworked
	STILL NEEDS PROPER TESTING

	WISHLIST AS OF 1.4:
	- altering level designs 
	as to introduce teleporters out of secret stages
	and into the main ones, boss room preferred

	- Shadow Armor Hover Sprite Bug Fix
	i dont know how to make that work
	
	- fixing bugs / weird interactions
	- Legacy Collection Port
	we still have a long way to go until then

	- Shadow Armor being able to use special weapons
	BUT NOT CHARGE THEM
	Pallet swap should be in the joints / golden parts of the armor
	As to not mess with the armor STYLE and COLOR

CHANGES AS OF 1.3
OH DOG I BROKEN SO MUCH STUFF

- High Max has been DE-nerfed
	damage table adjusted
	able to be beaten buster only

- Most nightmare effects are able to be dealt with the buster
	although most are disabled by default

oh hi there, you really opened this up
well, here are some of the main changes as of 1.1:

- High MAX is beatable BUSTER ONLY
- Nightmare effects are able to be dealt with using only BUSTER / SABER
- Falcon Armor is re-enabled (ALTHOUGH I HATE IT PERSONALLY)
- Many damage values changed (Too many to list here)
- X has its hover from the fourth armor by default and Shadow armor also has it
- Saber speed has been increased across the board