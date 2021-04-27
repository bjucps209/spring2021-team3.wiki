# Serialization Design
## Logic for Save and Load
I am going to create a binary file to save each variable in the game model. There will be a save and load method in the model class. Both methods will take the String name of the binary file for its parameters. To save and load all the enemies, the number of enemies will be saved with all the enemies and the load method will then loop through the deserialize method for all enemies.


In the save method, I use DataInputStream to write things to the file passed in by the parameters. I will start by writing the values of simple variables like the game clock and points. Then the method will use the serialize method of the player, enemies, and other game objects that have their own classes for the other objects in the game. The parameters of the serialize methods will take the instance of DataInputReader that the save method is using. 

The load method will use DataOutputStream to read the binary file and set the model’s objects to the values saved objects in the file. This method will use the deserialize methods of the game model objects to read the different types of objects. 

## Save File Format
* int number for incurrentLevelIndex variable
* int number for the difficulty
* saves the player saves play property in this order: direction, state, scorePropertY, healthProperty, X and Y centerPoint, effect list, x and y velocity.
* saves the level saves property in this order: width, height, enemies, blocks, currentTimeProperty, maxTimeProperty, idleTimeProperty, currentTimeMillis, and collectables.   


## Documents with Serialization Logic

* [save and load methods](https://github.com/bjucps209/spring2021-team3/blob/main/DinoAdventure-Game/src/model/Game.java)

* [Player serialize/ deserialize](https://github.com/bjucps209/spring2021-team3/blob/main/DinoAdventure-Game/src/model/Player.java)

* [Enemy serialize/ deserialize](https://github.com/bjucps209/spring2021-team3/blob/main/DinoAdventure-Game/src/model/Enemy.java)

* [Serialization test](https://github.com/bjucps209/spring2021-team3/blob/main/DinoAdventure-Game/src/model/SerializationTest.java)

## Design Review

4/3/2021 at 5:15

reviewed by Luke Darling

There was nothing he said to change, but I feel like there more to add to the unit test when more is added to the model.