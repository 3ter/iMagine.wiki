# iMagine Map Editor Guideline

## Summary

Each map is its own file containing all the required info, such as
* Text content
* Interaction content
* Map exits
* Location of other maps

## Map System

To prevent the necessity of having to type everything into the same map, instead each map includes data relevant to itself as well as where it leads. This makes it easier to rearrange maps at a later stage.

Here is some pseudocode for what a written map could look like. (This section can be changed as soon as the actual code is figured out.)

```
StartMap
#north ForestMap
#east MountainMap
#south SeaMap
#west DesertMap

#look "This is where you came from."

#content "You are on the starting map. What do you want to do?"
```

```
ForestMap

#south StartMap

#look "You see a dark forest which lures you in."

#content "You are surrounded by trees."
```

The two map examples would create a gameplay similar to this (user inputs are indicated by a preceding `:`

```
START GAME

You are on the starting map. What do you want to do?

:look north

You see a dark forest which lures you in.

:go north

You are surrounded by trees.

:look south

This is where you came from.
```

For interior settings, it's even possible to extend this system with #up and #down descriptors to give the possibility of stairways or other height relevant movement options.

## Advantages of the Map System

Having maps in separate files makes it easier to create a basic map layout. It also delivers a considerable advantage over a purely grid based map system, such as this:

![Grid](https://user-images.githubusercontent.com/4452303/103487430-b3022f80-4e05-11eb-932f-78d61651bdce.png)

Here, there is no possibility for "complex" map structures, such as here:

![Advanced System](https://user-images.githubusercontent.com/4452303/103487174-c0b6b580-4e03-11eb-8626-eb6dd8e4e9f8.png)

In a purely grid based system, maps B and G would necessarily be connected with each other and splitting paths such as at C and I would be impossible.

Furthermore, such a system would allow for potential "lost woods" scanarios where it's easy to set the player returning to the start at a wrong turn.

![Don't do a wrong turn!](https://user-images.githubusercontent.com/4452303/103487179-c6ac9680-4e03-11eb-9ded-f6e97cb158f4.png)

## Map Exits

Maps can be left on certain points. These can either be cardinal points or other directions on where to go, such as a door or a cave.
They are defined by their description ("east", "door", "stairs") and the map which that points to. The syntax for these should work universally so that "go down stairs" has the same effect as "go north". (What about staircases you can go both up and down?? What about stairs you can only go down on one map and the player types "go up stairs", would that still work? Should defined exit points have the option for a modifier which specifies the "go" command to tell it, it only works in this combination?)


```
Mountain
#east ForestMap
#south SeaMap
#west DesertMap
#cave CaveMap
```

If the player wants to go somewhere which doesn't exist the game should simply respond by saying it can't go there.

## Conditions

Some maps can have lock conditions before they can be entered. These conditions can obviously be having a key or having solved a puzzle somewhere. These can be set in the map's preamble as well.

```
TestMap
#condition Inventory.Key1
```

Would mean, Key1 needs to be in the players inventory in order to access the map. Some maps however can be hardlocked, such as being at the edge of the map but letting the player look beyond it.

```
SeaEdgeWest
#condition Locked

#look "You see nothing but water everywhere. In the faraway distance, the last rays of sunbeam are visible."
```

## Adaptive Text

Apart from maps being locked behind conditions, certain text elements can also work adaptively to sew more variety through the experience and make the text less monotone. There are different kind of switches that can trigger different texts.

### Pass through the map

```
#content.1 You enter a room with an ancient armchair. There's a sunray shining into the room almost directly illuminating the armchair.

#content.2 You're back in the room with the armchair. Dust particles almost glitter in the sunbeam.

#content.3 You're in the room with the armchair again. You begin to wonder how long it has been since the last time somebody sat on it...
```

Some of the text blocks can cycle between each other after a certain point. Not sure how to properly set this up easily. Maybe with a "goto" or something after a text?

### After certain action had been done

After certain actionv have been done in the game the text can change accordingly. Of course these actions can always simply trigger certain switches which are bound to these actions.

```
#content There is little of relevance in this room, except a wooden door on the other side.

#content.triedDoor There is little of relevance in this room, except a wooden door on the other side. You have already tried opening it but it wouldn't budge.
```

### Items in inventory

Owning certain items can change the text which is displayed in a room.

```
#content On the other side of the room is a green lock. It has a triangle shaped keyhole.

#content.inventory.keyGreen On the other side of the room is a green lock. You wonder if the green triangle shaped key fits well into this keyhole.
```

## Further Thoughts

Of course, al lot more can be constructed with such a modular approach. such as sound effects playing at times or music changing. For example, in the lost woods map, the music could slightly change when you look in a certain direction to lead you the correct path, very much like the Lost Woods in Ocarina of Time.