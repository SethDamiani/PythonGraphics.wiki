A `GraphWin` object represents a window on the screen where graphical images may be drawn. A program may define any number of `GraphWin`s. The `GraphWin` constructor is as follows:


- **`GraphWin(title, width, height)`**  
  Constructs a new graphics window for drawing on the screen.  
  The parameters are optional; the default title is "Graphics Window", and the default size is 200 x 200 pixels.  
  Example: `win = GraphWin("Investment Growth", 640, 480)`  

A `GraphWin` understands the following methods:

- **`plot(x, y, color)`**  
  Draws the pixel at (x, y) in the window.  
  Color is optional; black is the default.  
  Example: `win.plot(35, 128, "blue")`  

- **`setBackground(color)`**  
  Sets the window background to the given color.  
  The default background color depends on your system.  
  Example: `win.setBackground("white")`  

- **`close()`**  
  Closes the on-screen window.  
  Example: `win.close()`  

- **`getMouse()`**  
  Pauses for the user to click a mouse in the window and returns where the mouse was clicked as a Point object.  
  Example: `clickPoint = win.getMouse()`  

- **`checkMouse()`**  
  Similar to getMouse, but does not pause for a user click. Returns the last point where the mouse was clicked or None if the window has not been clicked since the previous call to checkMouse or getMouse.  
  Example: `clickPoint = win.getMouse()`  

- **`getKey()`**  
  Pauses for the user to type a key on the keyboard and returns a string representing the key that was pressed.  
  Example: `keyString = win.getKey()`  

- **`checkKey()`**  
  Similar to getKey, but does not pause for the user to press a key. Returns the last key that was pressed or "" if no key was pressed since the previous call to checkKey or getKey.  
  Example: `keyString = win.checkKey()`  

- **`containsPoint(point)`**  
  Returns `True` if the given point exists inside the window.  
  Example: `if not win.containsPoint(point): break`  

