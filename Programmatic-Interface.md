On this page I try to give an overview over the concepts implemented in the [[Interface-Layer|Home]].

# Implementation
 
The implementation of this layer is split into two files: 
1. ./bcfplugin/**programmaticInterface.py** (short `pI.py`)
2. ./bcfplugin/frontend/**viewController.py**

(1) is responsible for the interfacing between the user and the data model. (2) provides functions for manipulating, and reading the state of the object view of FreeCAD. In the following section (1) is discussed in more detail. 
(2) will be discussed in the last section __View controler__
Note: in the following discussion the terms 'Project' and 'BCF-File' are used interchangeably, therefore 'opening a project' is to be considered equal to 'opening a BCF-File'.

## Programmatic Interface

The associated file (`pI.py`) contains functions able to add, modify or delete elements from the data model. After initialization, the global variable `pI.curProject` is the only place where the complete, current version of the data model is stored. It gets populated during reading the contents of a given BCF file by calling `pI.openProject()`. The time of opening a project is the only duration during the lifetime of the plugin, in which control of `curProject` is not completely inside `pI.py`. At the end of this duration control is passed on from `reader.py` to `pI.py` and latter  assumes full control over the the data model for the remaining life-time. Afterwards only copies of, or of parts, of the data model are passed to other functions. This behavior shall enable the pI (programmatic interface) to enforce constraints put upon the data by the [BCF specification](https://github.com/BuildingSMART/BCF-XML/tree/master/Documentation).

To ensure that no reference artifacts/residues remain in a copy retrieved from `pI.py` deep copies are created. This, however, imposes a rather significant performance penalty in combination with the "Hierarchy-interface". As described on [[this page|BCF-Package]] this interface supplies every instance of an implementing class with a reference to the instance of the class containing a reference to it. The below figure shall illustrate this issue. Every node corresponds to an instance of a class. Every solid line indicates that the instance, at which the line starts, contains an instance referencing the instance at which the arrow points. The dashed lines show that every class contains a reference (`containingObject`, inherited by implementing `./bcfplugin/rdwr/interfaces/hierarchy.py:Hierarchy`) to its "containing object". Further, solid lines represent a one to many mapping, dashed lines represent a one to one mapping. 

<img src="https://github.com/podestplatz/BCF-Plugin-FreeCAD/blob/master/doc/containingElementIssue.svg?sanitize=true" width="30%"/>

Now consider the case where the user wants to retrieve object "C". The `pI` creates a deep copy of this object, which results in also copying every object referenced by this object, and the objects referenced by the referenced object and so on. In our example, the copy algorithm follows the reference of `containingObject` (the dashed line) upwards to "B", it knows that "C" was already copied and follows the second reference of "B", ending at "A". "A" again has two references, one pointing at "B" and one at "D"; again the algorithm knows that "B" was already copied and goes on to copy "D". "D" only contains one reference, which however was already copied. At that point the algorithm stops and results in a copy of the complete data model.

Such a complete copy can make the user experience slow and unresponsive. Thus the classes in the data model implement a custom version of the deep copy algorithm. This custom version only copies the `containingObject` references from the starting element on downwards. On the example of creating a copy of "B" in the above picture, this means that a copy of "C" is created, and its reference, `containingObject`, is populated with a reference to "B", but "B"'s `containingObject`-reference will not be followed. This results in a copy of a subtree of the whole project, enhancing the performance in tasks like updating a comment, for example.


### Return values

`pI.py` defines two return values in an enumeration `OperationResults`. 

```python
from enum import Enum

class OperationResults(Enum):
    SUCCESS = 1
    FAILURE = 2
```

Depending on the operation executed, either a enumeration value (`SUCCESS` or `FAILURE`) will be returned as result or an object or list of objects. For example the call `pI.getComments(topic)` returns a list of comments contained in the given topic, if successful, otherwise `OperationResults.FAILURE` is returned. 


### Usage modes

Since this layer is used by the GUI layer, and the user directly, the choice was made to always return tuples in retrieve operations. The first element of the tuple shall be a string representation of the returned element and the second element shall be a reference to the copied object itself. For example the call `pI.topics()` returns a list of tuples where the first element is the name/title of the topic, as specified in the project file, and the second element is a copy of the topic object, and all its contained objects. 

This makes it easier to explore the project by directly using `pI` in the non-GUI mode.


### Element modification

As already mentioned, `pI` provides functions (called "modification functions" in the further discussion) to add/modify/delete elements to/in/from the data model. A modification function expects a object from a class in the data model which will be incorporated (thereby meaning the changes will be applied to the original version of the data model) into `curProject` and then be passed onto the writer module. The writer module applies the changes to the working copy of the project file on disk. If the update could not be processed by the writer module, the state of `curProject` is rolled back to the state before the function was called. 


## View controller

The associated file only contains functions that modify the state of FreeCAD's object viewer, or read the current state. It, therefore, is used in requests for applying given visualization settings, defined normally in the `viewpoint.bcfv` file. These include for example the position and orientation of the camera, or the set of objects that shall be displayed in selected mode. For a full list of available settings please consult the [BCF-specification](https://github.com/BuildingSMART/BCF-XML/tree/master/Documentation).

#### 2019-08-19
Since the last update three new features were added: 
  - Clipping planes can be added to the object viewer
  - Elements can be hidden, depending on the settings in `viewpoint.bcfv`
  - Lines can be created

#### 2019-07-23
At the point of writing, this module implements the following capabilities:

- Select a specified set of objects
- Set the shape-color of a set of objects.
- Modify the camera's position and orientation