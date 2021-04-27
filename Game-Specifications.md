# Dino Adventure Specifications

This document contains the specifications of our Dino Adventure Game.

## Characters and Objects

The player will control Dino, the main character of the game.

![](https://github.com/bjucps209/spring2021-team3/blob/main/DinoAdventure-Game/src/assets/images/player/player-standing-right-1.png)

The Map will be built out of blocks laid out in a grid pattern.

![](https://github.com/bjucps209/spring2021-team3/blob/main/DinoAdventure-Game/src/assets/images/world/ground-2.png)

Mushrooms will be items that can be collected to gain `5 HP` and give points.

![](https://github.com/bjucps209/spring2021-team3/blob/main/DinoAdventure-Game/src/assets/images/world/mushroom-1.png)

There will be two types of power-ups. 

One that makes the character move faster and jump higher.

The other

## Story

The main character is a cute dinosaur that is trying to find his way home. Guide Dino through the stage and find his way back home. Be careful, the path will be torturous, filled with obstacles and dangerous enemies! 

## Gameplay

By walking left and right, and jumping, the player will navigate through the map, attacking enemies, navigating obstacles until the player gets to the end of the level. Once at the end of the level, the game will end and the score will be calculated.

 
### Player Health

Dino will have health points depending on the difficulty of the game, if he runs into an enemy he will lose `5 HP`, if Dino loses all his HP he dies.
HP can be replenished by collecting items. also if the player falls off the edge, Dino will lose `10 HP`.

### Enemy Collison

If the player touches the enemy on the top, the enemy will be defeated, if the player touches the enemy on either side, the player will lose `HP` and bounce off the enemy in the opposite direction.

### Difficulty Level

`Easy` the player will start with `20 HP` and will have 500 seconds to finish the level.

`Medium` the player will start with `15 HP` and will have 400 seconds to finish the level.

`Hard` the player will start with `10 HP` and will have 300 seconds to finish the level.


### Player Death

If the player runs out of `HP` the round will end, and a screen will pop up and ask the player to choose whether to go back to the main menu or restart the level.

### Enemy Death

Dino can defeat an enemy by jumping on its head. Once an enemy is defeated it will be removed from the world, and the player will gain points.

### Game Controls

Dino can move left, with the `A` key or right with the `D` key, or jump with the `W` or `Space` keys. Once in the air, Dino will be pulled to the ground by gravity.

### Cheat Mode
In Cheat Mode the player will be invulnerable to enemy attacks, and time will be unlimited.

## Scoring

Points are scored by defeating enemies, collecting items. Extra time will be rewarded based on how much time is left at level completion.
defeating enemies will reward the player with `25` points, and collecting items will gain `10` points each. Every second remaining on the clock will reward the player with `1` point.

`Score` = `Enemies Defeated` * `25` + `Items Collected` * `10` + `Time Remaining` + `difficultyBonus`

difficultyBonus:
`Easy: 100`
`Medium: 300`
`Hard: 500`

## Level Designer

The Designer will be a standalone application that can create and save levels, that can then be played in the game.


### Title Screen

This is the first screen that is displayed. It will have a main menu where the player can navigate to Help to go to the Help screen and look at the instructions for the game, About, Highscores to look at the HighScore screen with the list of HighScores, or Play to start playing the game. 

### Help Screen

This screen will give the player step by step instructions to play the game. It shows the controls for the game, and details of how it's scored.

### About Screen

This screen gives credit to the programmers who worked on the games.

### High Score Screen

This screen will display a list of the highest scores. 

### Assets
* [Artwork Documentation](https://github.com/bjucps209/spring2021-team3/tree/main/DinoAdventure-Game/src/assets/images)

* Title screen music - “Summers-in-Quirkyville” by Eric Matyas (www.soundimage.org)

* Sound Effects: 
    * Coins and Enemy kill - Eric Matyas (www.soundimage.org)
    * Jump - (https://www.dreamstime.com/stock-music-sound-effect/jump.html)

  