## Anatomy of an Interactive `graphics.py` Program
An interactive graphics program generally contains the following sections: 
- Initial setup of GraphWin and Graphics Objects
- Main game loop
Objects can either be drawn during initial setup or inside the loop. The loop must contain all game logic that depends on user input (mouse events or keyboard events).

## Mouse Clicks
`graphics.py` supports detecting left clicks as well as right clicks. There are two ways to detect mouse clicks:
- **`getMouse(buttonNumber)`**  
  This method stops the program and waits for the specified mouse button to be clicked.  
  `buttonNumber` is `1` for the left mouse button and `2` for the right mouse button.  
  `getMouse` is useful for testing graphics programs that don't have game loops yet.  
  Example:  
  ```python   
  from graphics import *  
    
  win = GraphWin("Graphics Window", 200, 200)  
  aCircle = Circle(Point(100, 100), 50)  
  aCircle.draw(win)  
    
  win.getMouse(1)  # If this getMouse() weren't here, the program would draw the window and the circle then immediately close.  
  win.close()  
  ```  

- **`checkMouse(buttonNumber)`**  
  Returns the most recent mouse click location since the last call of `getMouse()` or `checkMouse()` for the specified mouse button.  
  If no click has occurred since the last call to `getMouse()` or `checkMouse()`, it returns `None`.  
  `checkMouse` is useful when controlling animations or when multiple events are required.  
  Example:  
  ```python   
  from graphics import *  
    
  win = GraphWin("Graphics Window", 200, 200)  
  aCircle = Circle(Point(100, 100), 20)  
  aCircle.draw(win)  
    
  while True:  
      leftClick = win.checkMouse(1)  
      rightClick = win.checkMouse(2)  
      if aCircle.containsPoint(leftClick):  # If aCircle contains the leftClick point  
          aCircle.move(5, 5)  
      elif aCircle.containsPoint(rightClick):  
          aCircle.move(-5, -5)  
      elif rightClick is not None or leftClick is not None:  
          win.close()  
          break  
  ```  
![GIF of example](https://github.com/SethDamiani/PythonGraphics/blob/master/images/EventsMouseClickExample.gif)

## Mouse Hovers
`graphics.py` supports detecting where the mouse cursor is located within the window. The method to invoke this functionality is as follows: 

- **`checkMousePosition()`**  
  Returns a `Point` object containing the mouse cursor's current location. Returns `None` ff the mouse cursor is not in the GraphWin.  
  Example:  
  ```python  
  from graphics import *

  win = GraphWin("Test Window", 400, 400)

  aCircle = Circle(Point(100, 100), 50)
  aCircle.draw(win)

  while not win.isClosed():
      mousePosition = win.checkMousePosition()
      if aCircle.containsPoint(mousePosition):
          aCircle.setFill("black")
      else:
          aCircle.setFill("white")
  ```  
![GIF of Example](https://github.com/SethDamiani/PythonGraphics/blob/master/images/EventsMouseHoverExample.gif)

## Keyboard Presses
`graphics.py` supports detecting keyboard button presses. There are two ways to detect keyboard button presses: 

- **`getKey()`**  
  Stops the program and waits for a keyboard button to be pressed. Returns the value as a string of the button pressed.  
  Example:  
  ```python
  from graphics import *

  win = GraphWin("Test Window", 400, 400)

  aCircle = Circle(Point(100, 100), 50)
  aCircle.draw(win)

  keyPress = win.getKey()
  if keyPress == "w":
      aCircle.setFill("white")
  elif keyPress == "r":
      aCircle.setFill("red")
  ```  

- **`checkKey()`**  
  Returns the most recent keyboard button press since the last call of `getKey()` or `checkKey()`.  
  Example:  
  ```python
  from graphics import *

  win = GraphWin("Test Window", 400, 400)

  aCircle = Circle(Point(100, 100), 50)
  aCircle.draw(win)

  while not win.isClosed():
      keyPress = win.checkKey()
      if keyPress == "w":
          aCircle.setFill("white")
      elif keyPress == "r":
          aCircle.setFill("red")
  ```  

#### List of keyboard buttons and their string representations

| Button        | String        |    | Button        | String        |
|---------------|---------------|----|---------------|---------------|
| Escape        | Escape        |    | {             | braceleft     |
| F1-F12        | F1-F12        |    | }             | braceright    |
| 0-9           | 0-9           |    | \             | backslash     |
| a-z, A-Z      | a-z, A-Z      |    | /             | slash         |
| `             | quoteleft     |    | \|            | bar           |
| ~             | asciitilde    |    | ;             | semicolon     |
| !             | exclam        |    | :             | colon         |
| @             | at            |    | '             | quoteright    |
| #             | numbersign    |    | "             | quotedbl      |
| $             | dollar        |    | ,             | comma         |
| %             | percent       |    | .             | period        |
| ^             | asciicircum   |    | <             | less          |
| &             | ampersand     |    | >             | greater       |
| *             | asterisk      |    | ?             | question      |
| (             | parenleft     |    | Enter         | Return        |
| )             | parenright    |    | CapsLock      | Caps_Lock     |
| -             | minus         |    | fn            | Super_L       |
| =             | equal         |    | Up Arrow      | Up            |
| _             | underscore    |    | Down Arrow    | Down          |
| +             | plus          |    | Left Arrow    | Left          |
| [             | bracketleft   |    | Right Arrow   | Right         |
| ]             | bracketright  |    | Space Bar     | space         |

## Putting It All Together

`graphics.py` allows the use of multiple events at once. Here's an example:

![GIF of the example below](https://github.com/SethDamiani/PythonGraphics/blob/master/images/EventsSummaryExample.gif)

```python
# Import the graphics library
from graphics import *

# Open a GraphWin (graphics window)
graphicsWindow = GraphWin("My Program", 400, 400)

# Build a house in graphics
wall = Rectangle(Point(200, 100), Point(100, 200))
wall.setFill("blue")
wall.draw(graphicsWindow)
door = Rectangle(Point(120, 140), Point(160, 200))
door.setFill("lightblue")
door.draw(graphicsWindow)
doorhandle = Circle(Point(150, 170), 5)
doorhandle.setFill("turquoise")
doorhandle.draw(graphicsWindow)
roof = Polygon(Point(100, 100), Point(200, 100), Point(150, 70))
roof.setFill("yellow3")
roof.draw(graphicsWindow)

# Build the mouse status objects
mouseStatus = Rectangle(Point(10, 240), Point(390, 390))
mouseStatus.setWidth(5)
mouseStatus.draw(graphicsWindow)
textSize = 20
mouseLocation = Text(Point(200, 275), "Mouse Location: (---, ---)")
mouseLocation.setSize(textSize)
mouseLocation.setStyle("bold")
mouseLocation.setFace("courier")
mouseLocation.draw(graphicsWindow)
clickLocation = Text(Point(200, 325), "Click Location: (---, ---)")
clickLocation.setSize(textSize)
clickLocation.setStyle("bold")
clickLocation.setFace("courier")
clickLocation.draw(graphicsWindow)
clickButton = Text(Point(200, 365), "Click Button: -----")
clickButton.setSize(textSize)
clickButton.setStyle("bold")
clickButton.setFace("courier")
clickButton.draw(graphicsWindow)

# Main loop
while not graphicsWindow.isClosed():  # Exit program cleanly if 'x' button is pressed

    currentPosition = graphicsWindow.checkMousePosition()  # Get current mouse position coordinates
    currentClick = graphicsWindow.checkMouse(1)  # Check for a left click
    currentClickRight = graphicsWindow.checkMouse(2)  # Check for a right click
    currentKey = graphicsWindow.checkKey()  # Check for a keyboard button press

    if currentClick is not None:  # If there is a left click event
        if currentClick.isInside(doorhandle):  # If the coordinates of the left click are inside the doorhandle object
            doorhandle.setWidth(5), wall.setWidth(1), door.setWidth(1), roof.setWidth(1)  # Make the doorhandle's border wider
        elif currentClick.isInside(door):
            doorhandle.setWidth(1), wall.setWidth(1), door.setWidth(5), roof.setWidth(1)
        elif currentClick.isInside(wall):
            doorhandle.setWidth(1), wall.setWidth(5), door.setWidth(1), roof.setWidth(1)
        elif currentClick.isInside(roof):
            doorhandle.setWidth(1), wall.setWidth(1), door.setWidth(1), roof.setWidth(5)
        else:
            doorhandle.setWidth(1), wall.setWidth(1), door.setWidth(1), roof.setWidth(1)

    elif currentClickRight is not None:  # If there is a right click
        if currentClickRight.isInside(doorhandle):  # If the coordinates of the right click are inside the doorhandle object
            doorhandle.setOutline("red"), door.setOutline("black"), wall.setOutline("black"), roof.setOutline("black")  # Set the doorhandle's border to red
        elif currentClickRight.isInside(door):
            doorhandle.setOutline("black"), door.setOutline("red"), wall.setOutline("black"), roof.setOutline("black")
        elif currentClickRight.isInside(wall):
            doorhandle.setOutline("black"), door.setOutline("black"), wall.setOutline("red"), roof.setOutline("black")
        elif currentClickRight.isInside(roof):
            doorhandle.setOutline("black"), door.setOutline("black"), wall.setOutline("black"), roof.setOutline("red")
        else:
            doorhandle.setOutline("black"), door.setOutline("black"), wall.setOutline("black"), roof.setOutline("black")

    if currentPosition is None:  # If the mouse position is outside the graphics window
        mouseStatus.setFill("Red")
        mouseLocation.setText("Mouse Location: (---, ---)")
    else:
        mouseStatus.setFill("Green")
        mouseLocation.setText("Mouse Location: ({}, {})".format(currentPosition.getX(), currentPosition.getY()))

    if currentClick is not None:
        clickLocation.setText("Click Location: ({}, {})".format(currentClick.getX(), currentClick.getY()))
        clickButton.setText("Click Button: LEFT ")
    elif currentClickRight is not None:
        clickLocation.setText("Click Location: ({}, {})".format(currentClickRight.getX(), currentClickRight.getY()))
        clickButton.setText("Click Button: RIGHT")

    if currentKey == "Escape":
        graphicsWindow.close()
        break
```