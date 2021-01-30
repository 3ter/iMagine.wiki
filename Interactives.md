# Interactives in iMagine

## Introduction

Items behave differently than regular plain text in maps or maps themselves. They can be placed on maps, interacted with by the player, taken into the inventory and used from there.

Same goes for props, such as doors. These can be interacted with on the map, sometimes they are even dependend of an item being in an inventory.

## Integration Into Maps

### As Items

Placing items into maps means they need to be properly referenced. They can be referenced either by maps or other interactives. However, the player does not need to see the full reference, they just need the properly written text. As such, the word "door" can reference multiple different doors of the game and refer to the door of a lighthouse, of a room in a house, of a cupboard etc. The reference of the word in the map needs to be properly put into context of the map text.
After obtaining an item which was placed in a map, the reference must no longer be there, probably easiest done with conditional text!

Every Interactive is its own file and will be referenced whenever it is interacted with. Take for example a **key**:

```
On the table you can see a {"key":keyCupboard1}.
```

In this instance, the text which is visible would simply display

```
On the table you can see a key.
```

similarly to hyperlinks. The word "key" here would refer to the `keyCupboard1` file. Say, it has this content:

```
keyCupboard1

#name old cupboard key

#description An old key with a square hole in the end, It looks like it belongs to a cupboard of some sort.
```

If the player is on this very map and now types

```
Take key.
```

the game would automatically refer the player's "key" to the item `keyCupboard1`.

Here is how the interaction with the key in the world could look like to a player:

(paragraphs beginning with `:` symbolize the input of a player.)

```
On the table you see a key.

:look at key

An old key with a square hole in the end, It looks like it belongs to a cupboard of some sort.

:take key

You have taken the old cupboard key.
```

### As Props

Similarly to how items behave, props within a map can be set up in a similar way.

```
This room appears to have been a living room once. You see a locked {"cupboard":oldCupboard1} in the corner.
```

The `oldCupboard1` is the cupboard the key belongs to. This doesn't need to be programmed into its map, in case the cupboard should be moved on another map later in development. As such the cupboard itself is its own entitiy.

```
oldCupboard1

#look This appears to be an old cupboard.

#open.locked The door won't budge, it is locked tight.

#condition.keyCupboard1 The key fits and the door now appears to be unlocked {set state=unlocked}

#open.unlocked You open the door of the cupboard and reveal a list of 5 things which are inside. Number 2 will SHOCK you!
```

With the map and the `oldCupboard1` the following experience for the player can unfold:

```
This room appears to have been a living room once. You see a locked cupboard in the corner.

:open cupboard

The door won't budge, it is locked tight.

:use old cupboard key on cupboard

The key fits and the door now appears to be unlocked

:open cupboard

You open the door of the cupboard with a long squeal and reveal a list of 5 things which are inside. Number 2 will SHOCK you!
```