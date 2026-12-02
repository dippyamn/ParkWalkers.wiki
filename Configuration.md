Configuration
File: `plugins/ParkWalkers/config.json`. Run `/parkwalk reload` after editing by hand. Missing options are added automatically.
Visibility / network
Option	Default	Meaning
`viewDistance`	48.0	Distance at which a group becomes visible to a player
`hysteresis`	8.0	Extra distance before a group hides again (prevents flicker)
`visibilityIntervalTicks`	10	How often visibility is re-checked
`moveIntervalTicks`	2	Simulation and packet rate (2 = 10 Hz)
`maxVisibleNpcsPerPlayer`	200	Cap on people shown to one player
Clients only see entities inside Paper's entity tracking range; if you raise `viewDistance` above it, raise the tracking range too.
Pace and variety
Option	Default	Meaning
`minSpeed` / `maxSpeed`	1.6 / 2.8	Group walking speed range (blocks/s)
`slowFraction`	0.2	Fraction who dawdle
`fastFraction`	0.2	Fraction who walk fast
`orbitFraction`	0.5	Of the fast ones, fraction who circle the group
`slowMultiplierMin/Max`	0.5 / 0.8	Dawdler speed multiplier
`fastMultiplierMin/Max`	1.3 / 1.7	Fast walker speed multiplier
`leashRadius`	6.0	How far people drift from their group
Avoidance
Option	Default	Meaning
`blockAvoidance`	true	Avoid terrain
`separationRadius`	1.0	NPC personal space (0 = off)
`playerAvoidRadius`	1.4	Space given to real players (0 = off)
Reactions to players
Option	Default	Meaning
`playerLoudAvoidRadius`	3.0	Personal space around a loud player
`startleEnabled`	true	Spook people when a player is loud
`startleRadius`	5.0	Base spook distance (scaled by each person's skittishness)
`watchChance`	0.35	Chance a disturbed person stops and watches you instead of backing away (0 = off)
`watchSeconds`	2.5	How long a watcher stares and follows you with their head
`watchCooldownSeconds`	6.0	Cooldown before they can watch again
`startleSeconds`	2.0	How long they keep backing away
`startleSpeed`	3.2	Top speed while backing away (blocks/s)
`loudHoldSeconds`	1.5	How long a sprint/jump counts as loud
`curiosityRadius`	8.0	Idle people may look at a player within this (0 = off)
`curiosityChance`	0.35	Chance of looking
`unstickMinPlayerDistance`	24.0	No teleport-back while a player is this close
Looks
Option	Default	Meaning
`entityTypes`	`["minecraft:mannequin"]`	Entity types picked at random per person
`skins`	`[]`	Skin usernames (see [[Skins and Names]])
`names`	`[]`	Display names for name tags
`uniqueSkinsPerGroup`	true	Avoid repeats inside a group
`showNames`	false	Show name tags
Routing and pathfinding
Option	Default	Meaning
`destinationFraction`	0.7	Fraction of groups that pick a destination and take the shortest route (the rest wander)
`minTripDistance`	20.0	Prefer destinations at least this far (route blocks)
`pathfinding`	true	Walk around terrain between linked nodes
`pathMaxDistance`	64.0	Links longer than this stay straight
`pathMaxExpansions`	4000	A* search limit per link
`pathBudgetPerTick`	2	Max links pathfound per server tick
`pathRetrySeconds`	10.0	Wait before retrying a failed link
Authoring
Option	Default	Meaning
`wandLinkRadius`	10.0	The wand links a new node to every node within this many blocks
`autoLinkRadius`	0.0	New nodes also link to existing nodes within this many blocks (0 = only the previous node)
Authoring visuals
Option	Default	Meaning
`vizRange`	32.0	Only draw within this many blocks (client hides particles beyond ~32)
`vizIntervalTicks`	10	Redraw rate
`vizMaxParticles`	700	Max particle packets per admin per redraw
`population` holds the rules created by `/parkwalk spawn`; edit via the command rather than by hand.