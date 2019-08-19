This page is dedicated to giving an overview over the parts of the plugin concerning the GUI. These include the general structure and design philosophy followed as well as the integration of the plugin into FreeCAD itself.
Further, this page is dedicated mainly to the [[Front-end Layer|Home]]. 

# General

The graphical user interface is realized as a Qt5 application using the [PySide2](https://pypi.org/project/PySide2/) python module. As every graphical application in the present days should, the plugin uses relative size and distance calculation. The base unit for every size and distance used in the plugin is: Millimeter. Every variable containing a distance or size value has a counter part, whose name is equal except for an added 'Q' to signify that this variable contains already the number of pixels the distance/size value corresponds to. Following code shows two variables used to store the value in millimeters and one for the corresponding number of pixels: 

```python
class CommentDelegate(QStyledItemDelegate):
    def __init__(self):
        ...
        self._commentXOffset = a
        self._commentXQOffset = self._commentXOffset * PPM
        ...
```
In the above code example `PPM` stands for Pixels Per Millimeter. In the actual code `self._commentXQOffset` gets assigned at a different place. 

At the initialization of the plugin the reference to the [QScreen](https://doc.qt.io/qt-5/qscreen.html)-object, associated with the screen the application is currently running on. QScreen provides a function to retrieve the  pixels per inch in X and Y direction. 

In the next section a description is given how the code, comprising the user interface, is structured. 


### Structure

The GUI of the plugin is structured into three sub-directories, each containing files with different purposes. 
The directories are: 
  - ./bcfplugin/gui/models
  - ./bcfplugin/gui/delegates
  - ./bcfplugin/gui/views

These names already suggest the fact that in the plugin the [Model/View(/Delegate)](https://doc.qt.io/qt-5/model-view-programming.html) approach is taken. In the following table a short summary of the responsibilities of each kind of class (model, view, delegate) is given

| Class-Type  | Description  |
|---|---|
| Model | Provides access to the actual data, which can be stored in any kind of fashion (e.g.: in a data base, or a custom data model as in the case of this plugin). The data is served in a standardized way to the views. |
| View | Requests data from the data model based on the [index mechanism of Qt](https://doc.qt.io/qt-5/model-view-programming.html#model-indexes). This data is then displayed inside of widgets. |
| Delegate | Serves two purposes: for once they offer the possibility of drawing a list or table element in a custom fashion and for the other they handle modifications of the model data. Thus they are responsible for providing a widget to edit the data to the view and committing the changed data to the model class. |

In addition to the directories the files: 
  - ./bcfplugin/gui/plugin_view.py
  - ./bcfplugin/gui/plugin_panel.py

are in use. `plugin_view.py` is responsible for setting up the Qt application window, whereas `plugin_panel.py` creates a new task panel for the plugin inside FreeCAD, creates a new instance of the plugin and displays it in the task panel.

---

(2019-08-19) Since the last update a second UI element was added that both, model and delegate: the table of topic metrics. For the view component of this table the default `QTableView` was used. 
 
Currently (2019-07-23) the only UI element using all three (model, view and delegate) is the comment view. Here a list element contains the text of the comment, the author's eMail address and the date of last modification (Note: the author can be the creator or the person who made the latest change to the comment. If the comment was changed only the eMail address of the person that changed the comment is displayed.).

The following section describes how what the process is behind opening the plugin inside FreeCAD.


# Integration

`plugin_panel.py`'s purpose is the integration of the plugin into FreeCAD. 

`plugin_panel.py` opens the main window of the plugin in the task panel of FreeCAD. The process of initialization shall be initiated by the start of `BCFPlugin.FCMACRO`. It includes the plugin python package `bcfplugin`, its submodule `plugin_panel.py` and calls `plugin_panel.launch_ui()`. The import of the plugin package is very important, because the dependency checks are made inside `__init__.py` inside `./bcfplugin`, and also in this file it is detected whether the plugin runs inside FreeCAD in GUI mode or in non GUI mode respectively as a standalone plugin.