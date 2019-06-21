You made it to the wiki page of the BCF-Plugin for FreeCAD. In the following paragraphs and sections I will write about the current status of the plugin, and give an introduction to the plugin. This will hopefully help anyone trying to understand the underlying code and aid him or her in extending the functionality. 

## How is the plugin structured? 
The plugin is structured into three layers:

 - Front-end (separated into GUI front-end mode and Non-GUI front-end mode)
 - Interfacing between first and third layer
 - Data model layer. 

Following graphic shall illustrate this structure:

<img src="https://raw.githubusercontent.com/podestplatz/BCF-Plugin-FreeCAD/master/doc/plugin-structure.svg?sanitize=true" width="50%"/>

In the following three sections I want three sections I want to describe the intended purposes of each layer and also its duties. 


### Data Model Layer

Holds a complete representation of the BCF file in memory and presents it for modification. All files contained in the `./src/bcf` directory comprise the "Data Model Layer". For reading and writing the modules `reader.py` and `writer.py` are offered. `reader.py` reads a BCF file into the in-memory representation whereas `writer.py` writes updates to the BCF file. But for more detail please see the dedicated page on the `bcf` package. 


### Interface Layer

The Interface Layer provides access to the in-memory representation of the BCF file (i.e.: the data model). Apart from just modifying the underlying objects it also has to insure that the constraints of the BCF standard are not violated. One such constraint for example might be that a `Comment` must not reference a `Viewpoint` that is not listed inside the `Markup` node. Therefore, when a `Viewpoint` is being deleted from a topic then the Interface Layer ensures that no comment will reference it any-longer and thus lead to bad user experience. 


### (GUI | Non-GUI) Front-end Layer

The development of this layer has still not started yet so in the future the specifics might change. 
This layer is separated into two parts:

**GUI Front-end Layer:** provides the Qt user interface to the user and lets him or her modify the contents of the BCF file through the Interface Layer. Also this part is supposed to tie in to the visualisation of a BIM file in FreeCAD. 

**Non-GUI Front-end Layer:** this more or less a pseudo layer. In the Non-GUI mode of FreeCAD, the plugin is supposed to be used by directly using the functions the Interface Layer provides. 

***

## What is the current status? 

Currently the lowest layer (Data Model Layer) is finished and initial work has begun on the Interface Layer. The development process, I am currently following, is to write some code and then test it by writing unit tests. But recently I run into strange bugs that occur when I run all test cases at once. As a result, some of these fail, but are the affected test cases executed one by one they succeed. The currently affected test suit is `interface_tests.py`. 