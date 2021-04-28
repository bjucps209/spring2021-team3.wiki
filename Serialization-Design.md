# Serialization Design
## Logic for Save and Load
I am going to create a binary file to save each variable in the game model. There will be a save and load method in the model class. Both methods will take the String name of the binary file for its parameters. Game properties like that player and currentLevel will use the serialize/deserialized method in its class. The serialize method will pass the writer and go through the variables of the class and write their values. The deserialize method will pass the reader and read and set the variables to what there were saved as. 


The save method uses DataInputStream to write things to the file passed in by the parameters. I will go through the list of Game properties and save them. For the properties that have their own class with a serialize method like level and player, those methods will be called to do the serialization work. The load method will use DataOutputStream to read the binary file and set the model’s objects to the values saved objects in the binary file. This method will use the deserialize methods in the player and level class. 

Save and Load supports saving a game during any point of the game in either normal or custom mode. However, a saved game that was running in Schaub mode will not load like it is a custom level. 

## Save File Format
* String for userName
* int for id
* int for score
* Boolean for cheating
* int number for incurrentLevelIndex variable
* int number for the difficulty
* saves the player saves play property in this order: direction, state, scorePropertY, healthProperty, X and Y centerPoint, effect list, x and y velocity.
* saves the level saves property in this order: width, height, enemies, blocks, currentTimeProperty, maxTimeProperty, idleTimeProperty, currentTimeMillis, and collectables.   


## Documents with Serialization Logic

* [save and load methods](https://github.com/bjucps209/spring2021-team3/blob/main/DinoAdventure-Game/src/model/Game.java)

* [Player serialize/ deserialize](https://github.com/bjucps209/spring2021-team3/blob/main/DinoAdventure-Game/src/model/Player.java)

* [Enemy serialize/ deserialize](https://github.com/bjucps209/spring2021-team3/blob/main/DinoAdventure-Game/src/model/Enemy.java)

* [Serialization test](https://github.com/bjucps209/spring2021-team3/blob/main/DinoAdventure-Game/src/model/SerializationTest.java)

* [Level serialize/ deserialize](https://github.com/bjucps209/spring2021-team3/blob/main/DinoAdventure-Game/src/model/Level.java)

## Design Review

4/3/2021 at 5:15

reviewed by Luke Darling

There was nothing he said to change, but I feel like there more to add to the unit test when more is added to the model.