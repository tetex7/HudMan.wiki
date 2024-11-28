Elements to be rendered to the screen via the JSON config file

***

## Velocity vector
Visualizes the player's velocity
<br>
ElementID: `hudman:velocity_vector`<br>
stringOptions:
- `doTooltip`: renders a tool tip background

![player's velocity](https://github.com/tetex7/HudMan/blob/master/.repoAssets/ElementPortraits/velocity_vector.png)

***


## Text
This puts text on your screen
<br>
ElementID: `hudman:text`<br>
stringOptions:
- text to put on the screen Is live parsed with Qlang
- `center`: We'll center this horizontally in the screen

Qlang tags:
- `%USER%`: Minecraft username
- [Standard Tag](https://github.com/tetex7/HudMan/wiki/QLang#standard-tag-library) library is enabled

![text Element](https://github.com/tetex7/HudMan/blob/master/.repoAssets/ElementPortraits/text.png)
***


## Compass
This puts a compass text on your screen
<br>
ElementID: `hudman:compass`<br>
stringOptions:
- `raw`: We'll display the degrees you'r the face
- `!center`: We'll not center this horizontally in the screen

![Compass Element](https://github.com/tetex7/HudMan/blob/master/.repoAssets/ElementPortraits/compass.png)
***


## FPS
This puts a FPS on your screen
<br>
ElementID: `hudman:fps`<br>
stringOptions:
- No configuration options for this one

![FPS Element](https://github.com/tetex7/HudMan/blob/master/.repoAssets/ElementPortraits/fps.png)
***


## Coordinates
This puts a Coordinates on your screen
<br>
ElementID: `hudman:coords`<br>
stringOptions:
- `"X:%X%, Y:%Y%, Z:%Z%"`: A customizable string of how you want your coordinates to be displayed

![Coordinates Element](https://github.com/tetex7/HudMan/blob/master/.repoAssets/ElementPortraits/coords.png)
***
<br>


