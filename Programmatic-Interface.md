On this page I try to give an overview over the concepts implemented in the [[Interface-Layer|Home]].

# Implementation
 
The implementation of this layer is split into two files: 
1. ./bcfplugin/**programmaticInterface.py** (short `pI.py`)
2. ./bcfplugin/frontend/**viewController.py**

(1) is responsible for the interfacing between the user and the data model. (2) provides functions for manipulating, and reading the state of the object view of FreeCAD. In the following section (1) is discussed in more detail. 
Note: in the following discussion the terms 'Project' and 'BCF-File' are used interchangeably, therefore 'opening a project' is to be considered equal to 'opening a BCF-File'.

## Programmatic Interface

The associated file (`pI.py`) contains functions able to add, modify or delete elements from the data model. After initialization, the global variable `pI.curProject` is the only place where the complete, current version of the data model is stored. It gets populated with reading in the contents of the given BCF file during a successful run of `pI.openProject()`. The time of opening a project is the only duration during the lifetime of the plugin, in which control of `curProject` is not completely inside `pI.py`. At the end of this duration control is passed on from `reader.py` and `pI.py` assumes full control over the current instance of the data model. Afterwards only copies of, or of parts, of the data model are passed to other functions. This behavior shall enable the pI (programmatic interface) to enforce constraints put upon the data by the [BCF specification](https://github.com/BuildingSMART/BCF-XML/tree/master/Documentation).