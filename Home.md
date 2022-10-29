# Who can benefit from this:
* Unity programmers who want to create menu pages procedurally: generating menu pages using code and executing this code during runtime as opposed to setting up UI elements manually in the editor.  This allows a much quicker way to alter the design of the graphics user interface and can also help reduce clutter in the hierarchy window.

![](https://github.com/tyler23456/Unity-GUI-System/blob/main/Menu%20Screenshots/Game6.png)

# How it works:
* the GUI/ menu system uses a state machine design pattern.  Each page of the menu is a different state.  The menu folder contains a "head" class which acts as a hub for all the different state class objects.  To create a new page, simply create a new class and set it up using the examples already given in the other classes.
* the menu is set up to use delegate events such as "OnValueChanged(float value)" to help decouple the GUI system from its business logic.

![](https://github.com/tyler23456/Unity-GUI-System/blob/main/Menu%20Screenshots/Game7.png)

Video showcasing this project can be viewed by clicking the following link:
* [https://www.youtube.com/watch?v=sUhlfVxlZAo](https://www.youtube.com/watch?v=sUhlfVxlZAo)