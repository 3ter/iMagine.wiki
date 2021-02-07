The name map config probably needs a revision.

These contain the adjacent scenes so can move to them accordingly by typing `go North` (not yet implemented, currently its only scene names).

On the other side they also are expected to be the save system. In these files we could write the state the scene is currently in. The most simple form of which would be the current section that the player is at (see the [markdown file page](https://github.com/3ter/iMagine/wiki/Markdown-Files-(Scene-Scripts)) for 'section').

# Expected format

```
{
    "directions": {
        "north": "Forest",
        "east": "Mountain",
        "south": "Sea",
        "west": "Desert"
    },
    "look": "You see a beautiful beach full of jellyfish."
}
```

## `directions`
Directions are a map from a direction to a scene name.

## `look`
Look provides the information that is provided when someone looks at this scene (only possible from an adjacent map tile).