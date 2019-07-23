This page is dedicated to giving an overview over the parts of the plugin concerning the GUI. These include the general structure and design philosophy followed as well as the integration of the plugin into FreeCAD itself.
Further, this page is dedicated mainly to the [[Front-end Layer|Home]]. 

# General

The graphical user interface is realized as a Qt5 application using the [PySide2](https://pypi.org/project/PySide2/) python module. As every graphical application in the present days should, the plugin uses relative size and distance calculation. The base unit for every size and distance used in the plugin is: Millimeter. Every variable containing a distance or size value has a counter part, whose name is equal except for an added 'Q' to signify that this variable contains already the number of pixels the distance/size value corresponds to.

At the initialization of the plugin the reference to the [QScreen](https://doc.qt.io/qt-5/qscreen.html)-object, associated with the screen the application is currently running on, 

# Integration