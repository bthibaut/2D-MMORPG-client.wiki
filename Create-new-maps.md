In this document, you will learn how to create new maps for 2D-MMORPG, and how to load them into the database.

## 1/ Mapping

In order to create new maps, you need to use [Tiled Map Editor](https://www.mapeditor.org/), which is an awesome map editor for Windows, macOS and Linux.  
You also need some tilesets. You can find a lot of free resources [here](https://opengameart.org).

Once you have created a new map with Tiled Map Editor, you need to add some **TP zones** and some **collision zones**.
- TP zones: _these zones are used to teleport from the current map to another._
- Collision zones: _these zones are considered unpracticable for the characters, no one will be able to walk through these zones._

### 1-1/ Create a TP zone
To create a TP zone, you need to create an **Object Layer** on the map and call it '**MAPx**', where x is the name of the next map in the database. In this object layer, you can add rectangles that will represent the actual TP zones.

In this example, we have two maps in our database, repectively named '1' and '2' (see **name** field).
<img width="534" alt="Screenshot 2020-05-02 at 14 12 55" src="https://user-images.githubusercontent.com/9871294/80863908-9febfe00-8c7f-11ea-8ca1-841d55c02c97.png">

If we create a TP zone rectangle within an object layer called MAP2, in the map 1, this zone will teleport the player from the map 1 to the map 2.  

### 1-2/ Create a collision zone
You also need to create an object layer, but you need to call it **Collisions**. Within this object layer, you can also create some rectangles that will represent the zones that the characters can't cross.  

### 1-3/ Example
Here's a full map example:  
<img width="1132" alt="Screenshot 2020-05-02 at 13 52 15" src="https://user-images.githubusercontent.com/9871294/80863913-ae3a1a00-8c7f-11ea-8c79-eac3b4ad8b01.png">

- The pink objects on the right are the Object Layers.  
- The Collisions object layer contains the rectangles for the trees and the water.  
- The MAP2 object layers are the rectangles on each side of the map -which means all the sides of the map teleport to the same map, which is only relevant for this demo and not for a real game ;)  

## 2/ Load the map into the database
You need to save your map from Tiled Map Editor **as JSON file**. Then you can load it into your database using the dedicated Gamemap loader page that you'll find [here](https://github.com/ThibautBremand/2D-MMORPG-character-creator).