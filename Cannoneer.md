The **cannoneer** is responsible for buying, upgrading and loading the weapons on the ship. The captain has the button to fire all cannons at once.

(First, this role was called the "weapon specialist". I already thought that sounded wrong. I came up with less generic names, like "gun guy", "cannon cutie" and "weapon warrior". But I think "cannoneer" is the best, as it immediately describes what the roles does, AND it is shorter.)

## Preparation

The cannoneer determines with how many "gun powder" the ship starts. To do so, he moves a slider.
* If he chooses more gun powder, the ship will start with less wood.
* If he chooses less gun powder, the ship will start with more wood.

Wood is vital for upgrading and repairing parts of the ship (such as the weapons).

**ALTERNATIVE IDEA**: If you start with less gun powder, you start with more cannons (or a more upgraded cannon)??

## Interface

At the top, he sees a layout of the ship, with numbers on each side. This helps to quickly remind this player which cannon is on which side. (Cannon 1 is the front, Cannon 2 is the right, etc.)

Underneath it is a list of all cannons (four of them, one for each side). 
* If a cannon hasn't been bought yet, it just displays a BUY button.
* If a cannon has been bought, it shows the current load (how many ammunition is in the cannon), and a "load" button to provide more ammunition.

At the bottom, there's the familiar _Upgrade_ button. This upgrades _all the cannons you currently have_. The cost is always the same (for a given level), regardless of the number of cannons you're upgrading.

However, new cannons become more expensive, because they immediately "shoot" to your current level.

**Example**: 
* You have 2 cannons bought, 2 not bought, and you are level 2. 
* Clicking upgrade will upgrade both your cannons to level 3. (The cost is the same as it would be if you had only 1 cannon.)
* However, the 2 cannons you haven't bought yet, have become more expensive. Because, if you were to buy one now, it would immediately be level 3.

## Upgrades

Upgrading a cannon increases its _shooting range_ and _shooting spread_. (Note that the cost for level 1 is the cost for buying a new cannon.)

The shooting range determines how many tiles a cannonball flies. The first thing it hits, within that range, will be damaged. The cannonball does not go further.

The shooting spread determines at which angles you can shoot. At the start, cannons can only shoot straight ahead (spread of 0 tiles). A spread of 1 tile, means that cannonballs can also hit things that are at most one tile to the side.

**Level 1** | _Cost: 10 Wood, 5 Gold, 1 Crew_ | Range = 1 tile. Spread = 0 tiles.

**Level 2** | _Cost: 4 Wood_ | Range = 2 tiles. Spread = 0 tiles.

**Level 3** | _Cost: 7 Wood, 1 Crew_ | Range = 2 tiles. Spread = 1 tile.

**Level 4** | _Cost: 10 Wood, 5 Gold_ | Range = 3 tiles. Spread = 1 tile.

**Level 5** | _Cost: 10 Wood, 5 Gold, 1 Crew_ | Range = 3 tiles. Spread = 2 tiles.

**Level 6** | _Cost: 10 Wood, 10 Gold, 2 Crew_ | Range = 4 tiles. Spread = 3 tiles.

(This might be too harsh. It can be very hard to hit a (moving) target with this system, and its very costly to get to a usable cannon. But we'll see.)

NOTE: Spreading your shots means that cannonballs will randomly choose a direction. It's not like every cannonball duplicates itself to fly in different directions. As such, increasing spread actually HURTS if you don't have enough load, because there's a high chance you're not hitting anything.

## Tips & Tricks

There's two things you can do: run or fight. If your ship isn't good at running away (moving quickly and swiftly), then you need to be good at fighting. 

It's your task to make sure you have enough gun powder and it is put in the right cannons (when the captain fires). You also need to communicate with the first mate, because he needs to steer the ship in the right direction for your cannons.

You also need to make sure you upgrade cannons regularly, to get more range. It's hard to decide whether to buy more cannons or upgrade your current ones - pick a strategy and stick to it.

## Old problems/ideas

**PROBLEM**: My mind is split between multiple ideas.
* Multiple cannons. The weapon specialist gets a "layout" of a ship, with one cannon option on each side (left/right/top/bottom). Each cannon must be loaded separately (and bought if you don't have it already)
* Single cannon => movable. You have one cannon, but you can place it on different sides of the ship. It takes some time/resources to move it.
* Single cannon => targetable. You have one cannon, but can target any tile within range.

I really like the idea of multiple weapons. It means you can fire at multiple things within the same turn. (What's better than the feeling of destroying _two_ enemies closing in on you?)

But the interface would be cluttered and hard to navigate well. I NEED A SOLUTION FOR THAT.
* Possibility: list the cannons underneath each other. By looking at where they point (->, <-, etc.) you can quickly see which cannon you're looking at.

I don't really like the idea of cannons being restricted to one side, because it would make diagonal firing very hard. Players could exploit this by approaching every ship diagonally, couldn't they? (Maybe not, because you don't know how the other player is going to move.)

--

Whatever I decide to do, the engineer needs to be able to buy/upgrade cannons, and load them. Firing the cannons is the task of the _captain_. (If he chooses to do so, all cannons are fired at once.)


