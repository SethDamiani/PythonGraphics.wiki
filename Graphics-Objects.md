The library provides the following classes of drawable objects: 
- [Point](#point-object)
- [Line](#line-object)
- [Circle](#circle-object)
- [Rectangle](#rectangle-object)
- [Oval](#oval-object)
- [Polygon](#polygon-object)
- [Text](#text-object)
- [Entry](#entry-object)
- [Image](#image-object)

All  graphics objects are initially created unfilled with a black outline. 

All graphics objects support keyword arguments in their constructors that correspond to their available methods, i.e. `Text` objects support `fill`, `size`, `style`, and `face`.
Example:

`textObject = Text(Point(50, 50), "Hello world", fill="red", style="bold")`

Graphics objects also support method chaining, i.e.:
`textObject.setText("Hi").setFill("blue")`

All graphics objects (except Point, Image and Entry) support the following generic set of methods:

- **`setFill(color)`**  
  Sets the interior of the object to the given color.  
  Example: `someObject.setFill("red")`  

- **`setOutline(color)`**  
  Sets the outline of the object to the given color.  
  Example: `someObject.setOutline("green")`  

- **`setWidth(pixels)`**  
  Sets the width of the outline of the object to the desired number of pixels.  
  Does not work for `Point` objects.  
  Example: `someObject.setWidth(3)`  

- **`draw(someGraphWin)`**  
  Draws the object into the given GraphWin and returns the drawn object.  
  Example: `someObject.draw(someGraphWin)`  

- **`undraw()`**  
  Undraws the object from a graphics window.  
  If the object is not currently drawn, no action is taken.  
  Example: `someObject.undraw()`  

- **`move(dx, dy)`**  
  Moves the object `dx` pixels in the x direction and `dy` pixels in the y direction.  
  If the object is currently drawn, the image is adjusted to the new position.  
  Example: `someObject.move(10, 15)`  

- **`clone()`**  
  Returns a duplicate of the object. Clones are always created in an undrawn state. Other than that, they are identical to the cloned object.  
  Example: `objectCopy = someObject.clone()`  

### Point Object

`Point` objects are unique. They can be drawn like regular graphics objects, but they are also used to represent coordinates throughout the library. `Point` objects are used to construct all other Graphics Objects, e.g.  
`box = Rectangle(`**`Point(50, 35)`**`, `**`Point(128, 203)`**`)`.

Constructor:

- **`Point(x, y)`**  
  Constructs a point with the given coordinates.  
  Example: `aPoint = Point(3, 8)`  

Methods:

- **`getX()`**  
  Returns the x coordinate of the point.  
  Example: `xValue = aPoint.getX()`  

- **`getY()`**  
  Returns the y coordinate of the point.  
  Example: `yValue = aPoint.getY()`  

- **`isInside(object)`**  
  Returns `True` if the point is located inside the given object.  
  Example: `print(Point(50, 78).isInside(aCircle))`  

### Line Object

Constructor:

- **`Line(point1, point2)`**  
  Constructs a line segment from `point1` to `point2`.  
  Example: `aLine = Line(Point(1,3), Point(7,4))`  

Methods:

- **`setArrow(endString)`**  
  Sets the arrowhead status of a line. Arrows may be drawn at either the first point, the last point, or both.  
  Possible values of `endString` are `"first"`, `"last"`, `"both"`, and `"none"`. The default is `"none"`.  
  Example: `aLine.setArrow("both")`  

- **`getCenter()`**  
  Returns the midpoint of the line segment as a Point object.  
  Example: `midPoint = aLine.getCenter()`  

- **`getP1()`**, **`getP2()`**  
  Returns the corresponding endpoint of the line segment as a Point object.  
  Example: `startPoint = aLine.getP1()`  

- **`containsPoint(point)`**  
  Returns `True` if the given point is located along the line segment.  
  Example: `if not aLine.containsPoint(point): break`  

### Circle Object

Constructor:

- **`Circle(centerPoint, radius)`**  
  Constructs a circle with the given center point and radius.  
  Example: `aCircle = Circle(Point(3,4), 11)`  

Methods:

- **`getCenter()`**  
  Returns the center point of the circle as a Point object.  
  Example: `centerPoint = aCircle.getCenter()`  

- **`getRadius()`**  
  Returns the radius of the circle.  
  Example: `radius = aCircle.getRadius()`  

- **`getP1()`**, **`getP2()`**  
  Returns the corresponding corner of the circle's bounding box as a Point object.  
  These are the opposite corners of a square that surrounds the circle.  
  Example: `cornerPoint = aCircle.getP1()`  

- **`containsPoint(point)`**  
  Returns `True` if the given point is located inside the circle.  
  Example: `if not aCircle.containsPoint(point): break`  

### Rectangle Object

Constructor:

- **`Rectangle(point1, point2)`**  
  Constructs a rectangle with opposite corners at point1 and point2.  
  Example: `aRectangle = Rectangle(Point(1,3), Point(4,7))`  

Methods:

- **`getCenter()`**  
  Returns the center point of the rectangle as a Point object.  
  Example: `centerPoint = aRectangle.getCenter()`  

- **`getP1()`**, **`getP2()`**  
  Returns a clone of the corresponding point used to construct the rectangle.  
  Example: `cornerPoint = aRectangle.getP1()`  

- **`containsPoint(point)`**  
  Returns `True` if the given point is located inside the rectangle.  
  Example: `if not aRectangle.containsPoint(point): break`  


### Oval Object

Constructor:

- **`Oval(point1, point2)`**  
  Constructs an oval in the bounding box determined by point1 and point2.  
  Example: `anOval = Oval(Point(1,2), Point(3,4))`  

Methods:

- **`getCenter()`**  
  Returns the center point of the oval as a Point object.  
  Example: `centerPoint = anOval.getCenter()`  

- **`getP1()`**, **`getP2()`**  
  Returns a clone of the corresponding point used to construct the oval.  
  Example: `cornerPoint = anOval.getP1()`  

### Polygon Object

Constructor:

- **`Polygon(point1, point2, point3, ...)`**  
  Constructs a polygon with the given points as vertices.  
  Also accepts a single parameter that is a list of the vertices.  
  Example: `aPolygon = Polygon(Point(1,2), Point(3,4), Point(5,6))`  

Methods:

- **`getPoints()`**  
  Returns a list containing the points used to construct the polygon.  
  Example: `pointList = aPolygon.getPoints()`  

- **`containsPoint(point)`**  
  Returns `True` if the given point is located inside the polygon.  
  Example: `if not aShape.containsPoint(point): break`  


### Text Object

Constructor:

- **`Text(anchorPoint, textString)`**  
  Constructs a text object that displays textString centered at anchorPoint.  
  Example: `aText = Text(Point(3,4), "Hello!")`  

Methods:

- **`setText(string)`**  
  Sets the text of the object to the given string.  
  Example: `aText.setText("Goodbye!")`  

- **`getText()`**  
  Returns the current string.  
  Example: `textString = message.getText()`  

- **`getAnchor()`**  
  Returns the anchor point as a Point object.  
  Example: `centerPoint = aText.getAnchor()`  

- **`setFace(family)`**  
  Changes the font face to the given font family.  
  Possible values are `"helvetica"`, `"courier"`, `"times roman"`, and `"arial"`.  
  Example: `aText.setFace("arial")`  

- **`setSize(point)`**  
  Changes the font size to the given point size.  
  Sizes from 5 to 150 points are legal.  
  Example: `aText.setSize(18)`  

- **`setStyle(style)`**  
  Changes font to the given style.  
  Possible values are: `"normal"`, `"bold"`, `"italic"`, and `"bold italic"`. Default value is `"normal"`.  
  Example: `aText.setStyle("bold")`  

- **`setTextColor(color)`**  
  Sets the color of the text to color.  
  Note: setFill has the same effect.  
  Example: `aText.setTextColor("pink")`  

### Entry Object

Constructor:

- **`Entry(centerPoint, width)`**  
  Constructs an Entry object with the given center point and width.  
  The width is specified in number of characters of text that can fit in the Entry object.  
  Example: `inputBox = Entry(Point(3,4), 5)`  

Methods:

- **`getAnchor()`**  
  Returns the point at which the Entry object is centered.  
  Example: `centerPoint = inputBox.getAnchor()`  

- **`getText()`**  
  Returns the current string of text that is currently in the Entry object.  
  Example: `inputString = inputBox.getText()`  

- **`setText(string)`**  
  Sets the text of the Entry object to the given string.  
  Example: `inputBox.setText("Name")`  

- **`setFace(family)`**  
  Changes the font face to the given family.  
  Possible values are `"helvetica"`, `"courier"`, `"times roman"`, and `"arial"`.  
  Example: `inputBox.setFace("courier")`  

- **`setSize(point)`**  
  Changes the font size to the given point size.  
  Sizes from 5 to 150 points are legal.  
  Example: `inputBox.setSize(12)`  

- **`setStyle(family)`**  
  Changes font to the given style.  
  Possible values are: `"normal"`, `"bold"`, `"italic"`, and `"bold italic"`.  
  Example: `inputBox.setStyle("italic")`  

- **`setTextColor(color)`**  
  Sets the color of the text to color.  
  Note: setFill has the same effect.  
  Example: `inputBox.setTextColor("green")`  

### Image Object

Constructor:

- **`Image(anchorPoint, filename)`**  
  Constructs an image object from contents of the given file, centered at the given anchor point.   
  Example: `flowerImage = Image(Point(100,100), "flower.gif") `  

Methods:

- **`getAnchor()`**  
  Returns the point at which the Image object is centered.  
  Example: `centerPoint = inputBox.getAnchor()`  

- **`getWidth()`**  
  Returns the width of the image.  
  Example: `widthInPixels = flowerImage.getWidth()`  

- **`getHeight()`**  
  Returns the height of the image.  
  Example: `heightInPixels = flowerImage.getHeight()`  

- **`getPixel(x, y)`**  
  Returns a list `[red, green, blue]` of the RGB values of the pixel at position `(x, y)`.   
  Each value is a number in the range 0-255 indicating the intensity of the corresponding RGB color.  
  These numbers can be turned into a color string using the color_rgb functionin the Color section of this wiki.  
  Example: `red, green, blue = flowerImage.getPixel(32,18)`  

