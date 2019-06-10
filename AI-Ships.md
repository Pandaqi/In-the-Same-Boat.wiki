To make the world even more lively and realistic, there are AI ships sailing around in this game, minding their own business. You can attack them, but if they are able, they will fight back. They won't initiate attacks themselves, unless they are also pirates or YOUR reputation is bad. 

Their loot is often much better and more diverse than loot from sea monsters. They can give you any type of resource, even crew!

## Creating ships

At the start of the game, X ships are created. Each ship starts at a harbor

Each ship has these properties (which are very similar to sea monsters):
*  Attack: how much damage it does to your ship (if they attack you)
*  Attack range: from how far out they can see you
*  Defense/Health: how many times you need to hit the ship to kill it
*  Movement speed: how many tiles the ship moves per turn

## Moving ships

I want ships to move and behave realistically, like these are actual fishing boats or merchants, trying to make a living for themselves.

They move from harbor to harbor. When they reach a harbor, they pick a new destination, find the route that leads there, and embark on their new journey.

Every turn, they just move as many tiles as they can in their desired direction.

As a result, you can figure out where you can find the most AI vessels. They will be near a large harbor, or at a point that lies on busy trading routes between multiple harbors.

## How do you calculate a route?

When the game starts, routes between harbors are calculated using a variation on the famous A* algorithm. (This variation ensures a path is found _as quickly as possible_, not that it's the shortest path.)

But not all routes are used. Larger islands have larger harbors => larger harbors have more trading routes.

_Why aren't all routes considered?_ Let's say we have 10 harbors. Calculating the route between any one harbor and all the others, means calculating 9 routes. Do that for 10 harbors, and you have to do 90 computationally expensive operations.

Instead, let's say we have 2 big harbors, 4 medium, and 4 small. Small harbors only know 1 route. Medium harbors know 2 routes. Big harbors know 4 routes. How many do we need to calculate? 2*4 + 4*2 + 4 = 20 routes. Much less expensive, but at the same time more realistic.

Once these routes are known and saved on the server, AI ships need almost no logic to them: 
* When at a harbor, pick a random route that's saved here.
* When not at a harbor, follow your established route.
* When attacked, attack back, but do not change course.

## Getting loot

If you destroy an AI ship, you gain all the loot they had on the ship. This will look similar to your own resources: some gold, some crew, etc.

Not all crew will join you. They'd rather die or swim to shore (I think, I can't read the AI's mind :p). That's why this number will always be low, but it's _still_ worth it.

## Spawning new ships

Whenever an AI ship is destroyed, a new one is spawned at a random harbor.
