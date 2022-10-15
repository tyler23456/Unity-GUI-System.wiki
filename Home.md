# Who can benefit from this:
* this repository is for Unity programmers who wish to create menu Items procedurally.  This means generating menu pages using code and executing this code during runtime as opposed to setting up UI elements manually in the editor.  If setup properly, this allows a much quicker way to alter the design of the graphics user interface.
* this can also help reduce clutter in the hierarchy window because instructions for how to display the menu are given in code.

# How it works:
* Following the advice of several professional Unity developers, the GUI/ menu system uses a state machine design pattern.  Each page of the menu is a different state.  The menu folder contains a "head" class which acts as a hub for all the different state class objects.  To create a new page, simply create a new class and set it up using the examples already given in the other classes.
* the menu is set up to use delegate events such as "OnValueChanged(float value)" to help decouple the GUI architecture from the systems it changes.  It is recommended to use interfaces and delegate events to completely separate the GUI architecture from all other systems.