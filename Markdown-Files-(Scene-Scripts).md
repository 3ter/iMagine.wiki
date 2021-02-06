# Format

The script sections are divided by section identifiers prefixed by `#` e.g.
```
# get_compass
```
A section consists out of the following
1. [optional] Ambience commands in brackets
```
`[Audio: Wave.ogg]`
```
2. The text that is shown
```
You see a forest but you can’t go there yet.
```
If you want to show text distributed among several text boxes separate them by an empty line.

While this text is shown no commands are processed.

3. One or more keywords surrounded by backticks \` for the player to jump to a different section e.g.
```
`(Go south)`

`[Audio: Wave.ogg]`

South is nothing but the sea. You do not have a boat with you to sail away - although you really would love to….

`(Go north)`

You see a forest but you can’t go there yet.

`(Go west) > gone_west`
```
After the keyword there can be anything specified in 1 and 2 above.

With the keywords you not only have the option to show text but to jump to another section in the same script.
This is done using the redirection operator `>` followed by the section keyword (not prefixed by a `#` this time).

## HTML-like inline formatting

Within the text you can add HTML-like text with CSS-like key-value syntax to mark-up the text. e.g.
```html
You find yourself at a beach. <span style="text-speed:2000">You hear the waves come and go</span>, the <span style="color:red">red</span> sunset reflects on the <span style="color:blue">water’s</span> surface.
```
The currently supported keys can be looked up in the function `applyMarkdownCommand` in the file `narrator.go` (as it belongs to the narrator text, the player text is currently not marked-up).

# CAVEAT: Moving between scenes

Currently it's mandatory to have the scene end in something like this (yes, exactly like this with the **two empty lines** at the end of the file.
```
`(End)`

End of the Mountain scene.


```
Otherwise you won't be able to move away from this scene again. Feel free to open an issue for it.