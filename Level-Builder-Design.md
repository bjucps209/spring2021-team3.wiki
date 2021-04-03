## Overview


## File Format

The file format of the saved level will be a modified UTF-8 binary file.
The first section of the file will be:

```

difficulty (String)
Level Hight (int)
Level Width (int)

```
The second section will hold the entities of the level (the enemies)

```
numberOfEntities (int)
(for each entity)
   id (int)
   entityType (String)
   Xcoardinate (int)
   Ycoardinate (int)
   width (int)
   height (int)
```

The third section will hold the obstacles 


```
numberOfSurfaces (int)
(for each surface)
   id (int)
   surfaceType (String)
   Xcoardinate (int)
   Ycoardinate (int)
   width (int)
   height (int)
```
## Classes

* [link]()
* [link]()
* [link]()
* [link]()