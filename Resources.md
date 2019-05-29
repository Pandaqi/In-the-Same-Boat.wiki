I have a problem with this game.

It could _really_ benefit from resources. You're trying to manage a ship together, what's the best way to force you to work together? Shared resources. You want to spend all our wood on an upgrade? Well, the Sailor also wants an upgrade. Who gets it? What's most important? 

The game is, however, made to be played on a _smartphone_ and should be accessible for families/younger players. Resource management is typically found in complex strategy games, made for big computer screens.

As such, there are several issues to solve:
* How many resources are there in the game?
* How are these resources displayed?
* How are these resources managed/controlled?
* How do we keep it simple/easy to understand/intuitive?

# Resources in the game

Each variant adds more resources.

## Beginner variant

You start with 4 different types of resources.
* Gold: used to buy other resources and/or upgrades
* Wood: used to repair the ship and/or buy upgrades.
* Crew: needed to operate the ship and its equipment/weapons/etc.
* Gun Powder: needed to be able to fire your weapons (and thus attack others)

Crew is a "replenishable resource". You don't spend your crew, you just allocate them to a certain role/part of the ship. At the start of the next turn, therefore, all your crew is returned.

**Remark:** gun powder might be renamed to something else. Weapons? Cannon balls? Ammunition? Something like that.

In the beginner variant, your options for gathering resources are limited. (This is to keep the game simple and easy to learn.)
* The Sailor and Weapon Specialist determine your starting resources.
* If your ship is adjacent to a dock, you can trade with the dock. Docks offer certain good(s) for fixed prices. (For example: for every 5 gold, you get 10 wood.)
* When you destroy another ship, you get all their resources.

**Remark:** Docks are also the place where you can pick up extra crew. This is very important, but also very expensive. 

**IDEA:** Crew doesn't cost something upfront ... but costs X amount of gold every turn? (You're paying their salary, so to speak.)

**IDEA:** I think the game could really benefit from a role that allows you to search the waters for treasure? Otherwise, resource gathering is _very_ difficult.

**IDEA:** Alternatively, the game could give players bonuses for eliminating sea monsters or fulfilling certain _quests_??

**IDEA:** The more resources you have on board ... the slower your ship moves! (Because it's heavier/too full.)

## Amateur variant

Lala

# Resource display

**WORKING IDEA** Every player knows the current resource situation on the ship. It's displayed at the top of the interface, no matter your role or current situation.

**ALTERNATIVE** Only a single role knows the resources. (The most likely option would be the Captain. He can see the amount of gold/wood/gun powder/crew on the ship, but nobody else can.)
* In more complex variants of the game, the amount of resources grows quickly. Other roles could have their own set of resources that only they could see. For example: only the cook/fisherman can see food and water resources on the ship, only the explorer/treasure hunter can see the amount of treasures on the ship.

Resources are nothing more than an icon/symbol with a number next to it. Resources can never be negative - if that happens, something is wrong with the game.

# Resource management

**WORKING IDEA** Every time you use resources, it happens immediately. You press the button "upgrade for 5 wood", and a signal is sent to the server to use that 5 wood. Subsequently, everyone is informed of the change and the display is updated.

It could be that, while you send your signal, someone else snatched the resources before you. That's why the server ALWAYS checks if it is possible, and if not, returns an error telling you that you don't have the resources.

Advantages? It feels nice and intuitive, it makes the _order_ and _speed_ at which you do things a little more important, and it feels realistic.

Disadvantages? Might be heavy on the server, if everyone is updating the resource count all the time.

**ALTERNATIVE** During the turn, you can click or select all you want. Only at the _end of the turn_, does the server collect all this information and do things with it. If you don't have the resources to do everything you planned, it will just discard some (or all??) of your actions.

For example, say you have 5 wood. You upgraded for 4 wood, but someone else also upgraded for 4 wood. That's more wood than you have, which means your upgrades won't be executed at all. (You keep your wood, obviously.)

Advantages? Lighter on the server, allows you to change your mind and "take back" something before it is final.

Disadvantages? A little confusing and unrealistic. If you upgrade something, you expect it to happen right away, not at the start of next turn.

# Keep it simple, stupid

Lala