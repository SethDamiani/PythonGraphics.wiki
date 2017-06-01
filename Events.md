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