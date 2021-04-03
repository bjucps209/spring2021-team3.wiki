# Serialization Design
## Logic for Save and Load
I am going to create a binary file to save each variable in the game model. There will be a save and load method in the model class. Both methods will take the String name of the binary file for its parameters. 

In the save method, I use DataInputStream to write things to the file passed in by the parameters. I will start by writing the values of simple variables like the game clock and points. Then the method will use the serialize method of the player, enemies, and other game objects that have their own classes for the other objects in the game. The parameters of the serialize methods will take the instance of DataInputReader that the save method is using. 

The load method will use DataOutputStream to read the binary file and set the model’s objects to the values saved objects in the file. This method will use the deserialize methods of the game model objects to read the different types of objects. 

## Save File Format
* time
* level
* other game properties 
* players (position, score, state, )
* enemies (position, type, state, direction)
* any other game properties that have their own class.


## Documents with Serialization Logic

* [save and load methods](https://github.com/bjucps209/spring2021-team3/blob/main/src/model/Game.java)

* [Player serialize/ deserialize](https://github.com/bjucps209/spring2021-team3/blob/main/src/model/Player.java)

* [ Enemy serialize/ deserialize](https://github.com/bjucps209/spring2021-team3/blob/main/src/model/Enemy.java)

* [Serialization test](https://github.com/bjucps209/spring2021-team3/blob/main/src/model/SerializationTest.java)

## Design Review

4/3/2021

Luke Darling reviewed my serialization.

He questioned how I am saving the enemies. I plan to save the number and loop it through the file that many times so each enemy is saved.

There was nothing he said to change, but I feel like there more to add to the unit test when more is added to the model to the model.