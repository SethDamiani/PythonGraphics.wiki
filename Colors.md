### Representing Colors
Colors are indicated by strings. These strings can be:
1. A name of a color, ex. `"red"`, `"purple"`, `"green"`, etc. A full list of available colors is available [here](http://cng.seas.rochester.edu/CNG/docs/x11color.html). Many colors come in various shades
2. A hex code of a color, ex. `#FF0000`, `#800080`, `#008000`, etc. You can generate your own hex codes [here](http:htmlcolorcodes.com).


### Generating Colors
The graphics module also provides a function for mixing your own colors numerically. The function `color_rgb(red, green, blue)` will return a string representing a color that is a mixture of the intensities of red, green and blue specified. These should be ints in the range 0-255. Thus `color_rgb(255, 0, 0)` is a bright red, while `color_rgb(130, 0, 130)` is a medium magenta.
You use this function inside other methods, like `aCircle.setFill(color_rgb(125, 50, 255))`.