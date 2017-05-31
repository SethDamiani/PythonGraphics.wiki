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
  This method returns the most recent mouse click location since the last call of `getMouse()` or `checkMouse()` for the specified mouse button.  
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
      if clickedOn(aCircle, leftClick):  # If the coordinates of the leftClick are inside aCircle  
          aCircle.move(5, 5)  
      elif clickedOn(aCircle, rightClick):  
          aCircle.move(-5, -5)  
      elif rightClick is not None or leftClick is not None:  
          win.close()  
          break  
  ```  

## Mouse Hovers
This section coming soon.

## Keyboard Presses
This section coming soon.