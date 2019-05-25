This game should be started on a computer. This computer will display general game information, visible to everyone. From now on, this is called a **monitor**.

Once a game is started, a room code is displayed. All players can join the game using their own device (smartphone, tablet, personal computer), by filling in the room code. This device is called a **controller**.

# The general idea

In this game, all players are put into a boat. You are, however, not alone. Groups of 2, 3 or 4 players will have to commandeer the same ship!

To do so, everyone gets a different role (or set of roles) on the ship. One player might be the first mate, responsible for steering. Another player might be the captain, making tough decisions like "should we explore this island?" and "should we attack that ship in the distance?"

As the game progresses, all teams are working together to explore the map, keep their ship (and crew) alive, and collect all treasures (before anyone else).

# The 4 game states

Every game goes through 4 states:
* Lobby
* Preparation
* Game
* Game over

Almost all time is spent in the "game" state, where, as you might expect, you're actually playing the game. 

## Lobby

Players join the game in the lobby.
* The **monitor** displays a list of all currently joined players (and their avatar, if available).
* The **controller** displays a canvas where players can draw their own avatar.

The first player to join, will become the VIP. He gets a button that, once pressed, starts the game.

## Preparation

In this phase, players take actions to prepare for the game. Examples are "choosing your starting resources", "giving a title to your ship", and "drawing your ship and flag".

* The **monitor** displays all the boats in the game. As information is entered, the screen updates to show the titles and avatars of the different ships. (It also displays a message telling players to look at their devices and fill in the information.)
* The **controller** displays the interface necessary for every role. For example, the player who is captain will have a different screen than the first mate.

Once the server has received all the necessary information, the game automatically starts.

## Game

This is a turn-based game. Every turn is exactly X seconds (configurable at the start). 

Within that time frame, players can perform their actions on their device. As long as the signal reaches the server before the end of the turn, it is registered.

Once the turn ends, the server performs a lot of calculations, changes the game state, and the next turn starts.
* The **monitor** displays general information that all players need to know. A timer for the current turn, a "pirate radio" that tells them when something happened, etc. During the game, more and more of the world map is revealed.
* The **controller** displays the interface necessary for every role, and information on the status of their ship. Because a single player might have multiple roles, this is a tabbed interface.

If, at the end of any turn, somebody has achieved a winning condition, the game is over! We move to the "game over" state.

## Game over

As you might expect, this screen tells us who won the game and how.

* The **monitor** displays the full world map, the winner (and their "score"), and other nice information (such as a timeline and the option to play again)
* The **controller** simply tells players the game is over, gives them their score (and last known ship status), and encourages them to talk about it.

The VIP has the power to start a new game or end this one.

