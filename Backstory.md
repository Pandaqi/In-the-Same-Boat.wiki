In order to create a lively, realistic, interesting game world, the server actually generates a **backstory**.

Everything in the world, from docks, to cities, to resources, to monsters, has a _reason_ to be there. That reason is known to the computer and can be discovered by the players (during the game). 

Generating a single backstory is easy. Generating a backstory in which everything is _connected_ (like, you know, real life) is the real challenge.

This page will explain the ideas and algorithms used for generating the "history" of the world.

# The main idea

This algorithm creates a _timeline_. It starts at time = 0, and then takes step after step, letting history play out, until it reaches a certain end condition.

Very generally, this is the algorithm:

* Initialize empty game world; set time = 0
* As long as we haven't reached the end ...
  * Take another step (time + 1)
  * Check current situations going on in the world, and whether they should change/end/have an influence
  * If nothing's going on, generate a new event (with a certain probability)
  * Check if the timeline is complete
* Save the timeline 
  * Use the 5 "w"s: what happened, who was involved, where did it happen, when did it happen, and WHY did it happen.
* Place objects in the world, based on the timeline
* Distribute clues/hints/treasures throughout the world, based on the timeline

# When is the timeline complete?

We can only stop the timeline once we have enough to create a working game. This means:

* All player groups need to be in the world. 
* All monsters need to be in the world.
* There needs to be X number of docks/cities/landmarks. (Probably an average ratio like "1 dock per island". This could still mean that certain islands have like 10 docks, and others have nothing.)
* There need to be thrice as many treasures as there are players. This way, anyone has a shot at winning the game, at any time, regardless of how many treasures other players have already found.
* At least X years have been simulated. (It could be that we have enough information after only a few "months" on the timeline. If we stop immediately, the world would probably be too young and not so diverse/interesting.)

There is a slight chance that it takes a LOOOONG time to reach these goals. If we're unlucky, all requirements might be met _except for one_, and it takes thousands of timeline steps to get the requirement.

There are several ways to soften this problem:
* Manipulate probabilities. If we don't have enough treasures yet, but we do have enough docks, guess what we're most likely to create?
* Check if it takes "too long" between events. If so, force the event (disregarding anything else), or lower the requirements. (If we're just one treasure short, and we haven't gotten the treasure in 100 years, well, let's just play the game with one fewer treasure.)
* Create a certain randomness in the conditions. This will also increase the amount of different timelines we can get, without losing anything important. (I mean, who cares if we have just too much or too little of a certain thing?)

# Implementation

In a large dictionary, I store all events. Events are categorized into two lists: MAIN_EVENTS and SUB_EVENTS. 

Each event consists of the following properties:

* A unique ID (name/type)
* List of events that might come after it, by ID
* Conditions that need to be met

**Example:** 
* Event = "join war"
* List of subsequent events = "increase army", "join battle", "pledge support", etc.
* Conditions that need to be met = bad relationship with enemy OR an inciting incidence (e.g. enemy destroys one of your docks)

This is how these events are used:

* As we step through the timeline, whenever a new event happens, all possible subsequent events are saved. 
* Every step (after that), there's a certain probability of picking one of those possible events. 
* Once an event is chosen, all other possible events are discarded, and this cycle starts again.

Most events increase the number of possibilities. Only "ending" events, like the end of a war or the end of a terrifying pirate, will remove many possibilities.

**IDEA:** Now it's just random (you're equally likely to end a war with a battle as with diplomacy, regardless of the situation). This works fine; well enough for this type of game.

In the future, I might want a _neural network_ to choose the events. I can train neural networks against themselves, letting them evolve (using nn evolution algorithm), and after a while pick the best set of neural networks.

In this case, a neural network would do the following:

* Get a bunch of inputs (the current state of the world and events that have already happened)
* Go through some neurons/hidden layers
* Output a _probability_ for taking each possible action. The _allowed action_ with the _highest probability_, will be chosen.

I'm reasonably sure this should work :p 

# Where the magic happens

There are two areas that require the most work. These need to be handcrafted, based on what I know about good storytelling, and require the most diversity/flexibility.

Those areas are:
* Generating events. (One obvious example would be "start a war". However, there's many things attached to such an event. There must be a REASON to start the war, we must save WHO is involved, we must generate a few large battles in the future, etc.)
* Distributing clues/treasures throughout the world. (If we know a treasure is on location A7, we can't just give that information to the player. We must generate 5 or 10 "vague hints" to this location and give those to the player. Example: "Oh yeah, I heard of Blackbeard's treasure. People think it should be somewhere south of this island.")

Below I will explain how I implemented these features and what they can do (and CAN'T do).

# Generating events

There are main events and sub events. Once a main event has started, its sub events will take place over time, until the main event ends.

This keeps the code and algorithm much cleaner than if I just made all events equal.

**Example**: "war" is a main event. This makes sense intuitively: a war is a big deal and takes a long period of time. Posible sub events of a war are "(large) battles", "gathering an army", "taking control of something/someone", "betrayal", "finding allies", "diplomacy", etc.

## Main Events

A main event does not always need precedent (a reason for happening), but does always change the dynamic/state of the world permanently.

**Example**: a new group of people can suddenly enter the world (because they discovered the islands). From that point on, there's an extra group in the world with wants/needs/conflict, drastically changing history.

Each event comes as a twin: "start" and "end". A war can break out, but will also end. An important pirate can be born, but will also die. This makes saving and using the timeline later on much easier.

This is a list of all main events:
* War breaks out
* A new group enters the world
* A new monster enters the world
* An important person (usually a pirate) enters the world
* An important person dies
* A great ship is destroyed (and/or sinks)
* A new city is founded
* A new dock is founded
* Another landmark or construction (like a gate/bridge) is built or discovered
* Territory is taken into control (forcefully or not)
* Something important/great is destroyed
* A (trade) route is discovered or established
* A new resource is discovered, being cultivated, or dies out.
* (A resource scarcity breaks out, making prices jump up, and making players start with LESS of that resource?)

LALA TO DO

IDEA: After a battle, much loot is taken. This event is often followed with pirates burying a treasure.

IDEA: Pirates (or important people) don't need to be dead at the start of the game, of course. It's much more interesting if they can actually be found and perhaps battled.

## Sub Events

A main event can have many different reasons or ways it will play out. For each of the possibilities I have a sub event. 

(Note that with "possibilities" I mean variations that I find most appealing and most universal. I could create a sub event about a pirate's wife poisening him because she has a mental illness which she inherited from her great grandfather ... but that's too detailed and will not help the game.)

LALA

TO DO

# Distributing Information

There's two parts to distributing information.

The first is actually generating all the necessary information. If a pirate has buried a treasure somewhere, we need to generate a little more information about the event. For example, we could check if the treasure is in deep water or undeep water. Or, if the treasure is within 10 tiles of a dock. Or, whose treasure it is.

The second is placing this information all over the world. There are several ways to get information, and all of these need to have _something_. Essentially, I need to generate exactly enough information to fill all the "clue locations" in the world.

## Generating Clues

Lala

TO DO

## Distributing Clues

These are the locations where clues can be found:
* Docks
* Cities
* Other ships
* Caves / landmarks / shipwrecks (anything you can "explore")
* Inside another treasure

Once all locations are established, we count how many spots we have: call this LOCATIONS.

We also count how many bits of information we've available: call this CLUES.

If CLUES >= LOCATIONS, there's no problem. We can place multiple clues at a single location. We can also remove clues that aren't essential, but rather add some extra flavor/backstory to the game. (For example, the origins of a monster are nice to know, but don't really impact gameplay.)

If CLUES < LOCATIONS, there's a slight problem. We could just allow some locations to have no information at all, but if that happens too often, the experience becomes frustrating (and people might just stop looking/asking). We want CLUES ~= LOCATIONS. So, we need to generate more clues. Treasures might get a few more clues, and otherwise we need to add those flavor bits on purpose.

(Alternatively, we could reduce the number of locations, but that might be problematic. We've created this huge entangled backstory - we can't just destroy 10 cities.)

Instead, we can keep track of the CLUES and LOCATIONS value during generation, to ensure they will approximately line up at the end. If we see that we already have too many locations, the algorithm might favor a different event, or simply destroying one of the locations.

_What does it mean to "put" a clue at a location?_ That location saves the clue as a small piece of text. Once a player reaches the location AND explores it, the piece of text is sent to his/her device and displayed. 

(In the case of cities, "exploring" means "asking around for rumours/clues". These cases will receive a slightly different text, to enrich the experience. In a city, people might say "Yeah yeah, I did hear about that ship, _Blackbeard's Revenge_, sinking near the dock." When you explore a deep sea shipwreck, you will get something like "You found an old chest, hidden behind a pile of wood. Inside it was a note, reading: _blabla_")




