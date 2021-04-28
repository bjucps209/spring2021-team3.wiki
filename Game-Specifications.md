# Dino Adventure Specifications

This document contains the specifications of our Dino Adventure Game.

## Story

The main character is a cute dinosaur that is trying to find his way home. Guide Dino through the stage and find his way back home. Be careful, the path will be torturous, filled with obstacles and dangerous enemies! 

## Gameplay

By walking left and right, and jumping, the player will navigate through the map, attacking enemies, navigating obstacles until the player gets to the end of the level. Once at the end of the level, the game will end and the score will be calculated.

## Characters and Objects

The player will control Dino, the main character of the game.

![](https://github.com/bjucps209/spring2021-team3/blob/main/DinoAdventure-Game/src/assets/images/player/player-standing-right-1.png)

The Map will be built out of blocks of various types laid out in a grid pattern.

![](https://github.com/bjucps209/spring2021-team3/blob/main/DinoAdventure-Game/src/assets/images/world/ground-2.png)

Upon reaching the flag, the level will end, and the player can choose to continue or go to menu.

![](https://github.com/bjucps209/spring2021-team3/blob/main/DinoAdventure-Game/src/assets/images/world/finish-flag.png)

## Items

all items are either found in the level or randomly dropped by enemies when the player kills them.

`HP-power-up` will be items that can be collected to gain `5 HP` and give points.

![](https://github.com/bjucps209/spring2021-team3/blob/main/DinoAdventure-Game/src/assets/images/collectables/healthpowerup.png)

`Feather` boosts Dino's jumping height. Powerup is lost upon taking damage.

![](https://github.com/bjucps209/spring2021-team3/blob/main/DinoAdventure-Game/src/assets/images/collectables/featherpowerup.png)

`Coin` gives the player `+25` `Score`. Either found in the level or dropped from upon enemy death.

![](https://github.com/bjucps209/spring2021-team3/blob/main/DinoAdventure-Game/src/assets/images/collectables/coin.png)

`Speed-Powerup` Boosts Dino's movement speed for `10` seconds

![](https://github.com/bjucps209/spring2021-team3/blob/main/DinoAdventure-Game/src/assets/images/collectables/speedpowerup.png)

`Large Coin` gives the player `100` points.

![](https://github.com/bjucps209/spring2021-team3/blob/main/DinoAdventure-Game/src/assets/images/collectables/coinpowerup.png)

## Types of Enemies

The `fleeing-Enemy` tries to avoid the player by moving away from the player, sadly they often end up walking off the edge. But don't feel bad for them, they're the enemy.

 ![](https://github.com/bjucps209/spring2021-team3/blob/main/DinoAdventure-Game/src/assets/images/enemies/following-standing-left-1.png)

The `Jumping-Enemy` is the most formidable enemy in the game. He moves in short hopes and will try to knock into Dino, causing him to lose `HP` or even push him off the level.

![](https://github.com/bjucps209/spring2021-team3/blob/main/DinoAdventure-Game/src/assets/images/enemies/jumping-standing-right-1.png)

And last, but not least, the `Wandering-Enemy` who slowly and randomly moves around. 

![](https://github.com/bjucps209/spring2021-team3/blob/main/DinoAdventure-Game/src/assets/images/enemies/wandering-standing-right-1.png)

The `Following-Enemy` slowly moves toward Dino. 

![](https://github.com/bjucps209/spring2021-team3/blob/main/DinoAdventure-Game/src/assets/images/enemies/fleeing-standing-left-1.png)


### Player Health

Dino will have health points depending on the difficulty of the game, if he runs into an enemy he will lose `5 HP`, if Dino loses all his HP he dies.
HP can be replenished by collecting items. also if the player falls off the edge, Dino will lose `10 HP`.

### Enemy Collison

If the player touches the enemy on the top, the enemy will be defeated, if the player touches the enemy on either side, the player will lose `HP` and bounce off the enemy in the opposite direction.

### Difficulty Level

`Easy` the player will start with `20 HP` and will have `500` seconds to finish the level.

`Medium` the player will start with `15 HP` and will have `400` seconds to finish the level.

`Hard` the player will start with `10 HP` and will have `300` seconds to finish the level.

`Cheat` In Cheat Mode the player will be invulnerable to enemy attacks, and time will be unlimited.

### Player Death

If the player runs out of `HP` the round will end, and a screen will pop up and ask the player to choose whether to go back to the main menu or restart the level.

### Enemy Death

Dino can defeat an enemy by jumping on its head. Once an enemy is defeated it will be removed from the world, and drop random `Items`

### Game Controls

Dino can be controlled with the arrow keys. Once in the air, Dino will be pulled to the ground by gravity.

## Game-Modes

### Normal

* Play through three levels in a row, score will be kept through the playthrough. Only game mode where High scores are calculated

### Custom

* Play a level that was created in the level builder program

### Shuab

* `Unknown`

## Saving/Loading

At any time while a level is being played, the player can pause the level and save. This save can then be loaded to restore the game to the state of the game when the game was saved.

## Scoring

Points are scored, collecting items. Extra time will be rewarded based on how much time is left at level completion.
Every second remaining on the clock will reward the player with `1` point.

`Score` = `Coines collected` * `25` + `Large Coins collected` * `100` + `Time Remaining` + `difficultyBonus`

difficultyBonus:
`Easy: 100`
`Medium: 300`
`Hard: 500`

## Level Designer

The Designer will be a standalone application that can create and save levels, that can then be played in `Custom` mode. 
To make a level in the level builder, simply enter a name in click `create`. Once the level is created, click on the buttons on the left to add items to the level. Once you click an item, it will appear on the level. Click and drag the item to move it to the desired location. `delete` items by right-clicking them. Ensure to place a flag at the end of the level to make it completable. Once your done ensure to click `save` so your changes to the level will be saved. You can change the level your currently editing by choosing a level in the drop down menu at the top left, and clicking load, any unsaved changes at the time of load will be lost.


### Title Screen

This is the first screen that is displayed. It will have a main menu where the player can navigate to Help to go to the Help screen and look at the instructions for the game, About, Highscores to look at the HighScore screen with the list of HighScores, or Play to start playing the game. 

### Help Screen

This screen will give the player step-by-step instructions to play the game. It shows the controls for the game, and details of how it's scored.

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

  