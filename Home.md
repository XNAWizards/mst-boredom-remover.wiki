Put information vital to the usage of your stuff here. For example, screen indexes are the following:

* 0 = main menu screen
* 1 = in game screen
* 2 = new game screen

Tile characters:
* + = plains
* M = mountains
* D = deserts
* ~ = ocean
* % = dreadlands
* T = tundra
* F = forest

UI CONFIG FORMAT:

* start
* {menu 1}
* {menu 2}
* {menu n}
* end

MENU:

* menu start
* [string:texture name]
* [int: xpos]
* [int: ypos]
* [int: thisID]
* menu controls start
* {object 1}
* {object 2}
* {object n}
* menu controls end
* menu end

TEXT INPUT:

* text input start
* [string:texture name]
* [string: active texture name]
* [int: xpos]
* [int: ypos]
* text input end

BUTTON:

* button start
* [int:xpos]
* [int:ypos]
* [float:scale]
* [string:Button text]
* [t/f using size?]
* button end

