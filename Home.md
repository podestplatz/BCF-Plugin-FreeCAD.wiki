You made it to the wiki page of the BCF-Plugin for FreeCAD. In the following paragraphs and sections I will write about the current status of the plugin, and give an introduction to the plugin. This will hopefully help anyone trying to understand the underlying code and aid him or her in extending the functionality. 

## How is the plugin structured? 
The plugin is structured into three layers:

 - [[Front-end|Qt-Plugin]] (separated into GUI front-end mode and Non-GUI front-end mode)
 - [[Interfacing between first and third layer|Programmatic-Interface]]
 - [[Data model layer|BCF-Package]].

Following graphic shall illustrate this structure:

<img src="https://raw.githubusercontent.com/podestplatz/BCF-Plugin-FreeCAD/master/doc/plugin-structure.svg?sanitize=true" width="50%"/>

In the following three sections I want to give a short description of each layer. More detailed descriptions can be found in the associated pages. 


### Data Model Layer

Holds a complete representation of the BCF file in memory and presents it for modification. Apart from just the classes holding only data, the Data Model also includes "interfaces" that add functionality to the data model during runtime. An example would be the `Hierarchy` interface, which provides the user of an inheriting class with the ability to generate a hierarchy of the given element, corresponding to the hierarchy the associated XML element has in the source XML file (but more on that on the page [BCF-Package](https://github.com/podestplatz/BCF-Plugin-FreeCAD/wiki/BCF-Package)). The source files are contained in the `./bcfplugin/rdwr`. For reading and writing the modules `reader.py` and `writer.py` are offered. `reader.py` reads a BCF file into the in-memory representation whereas `writer.py` writes updates to the BCF file. But for more detail please see the dedicated page on the `bcf` package. 


### Interface Layer

The Interface Layer provides access to the in-memory representation of the BCF file (i.e.: the data model). Apart from just modifying the underlying objects it also has to insure that the constraints of the BCF standard are not violated. One such constraint for example might be that a `Comment` must not reference a `Viewpoint` that is not listed inside the `Markup` node. Therefore, when a `Viewpoint` is being deleted from a topic then the Interface Layer ensures that no comment will reference it any-longer and thus lead to bad user experience. 


### Front-end Layer

This layer is logically separated into two parts: the GUI part and the non-GUI part. Former is manifested in code whereas latter one is listed here just for completeness sake. The non-GUI part of this layer is in effect the direct access to the lower interface layer. It offers the user the ability to use the plugin as either a standalone python application or inside the python console of FreeCAD.

**GUI Front-end Layer:** provides the Qt5 user interface to the user and lets him or her modify the contents of the BCF file through the Interface Layer. 

***

## What is the current status? 

#### 2019-07-23
The bottom most layer (Data Layer) is finished, although one can never be sure of the complete absence of bugs. The middle layer offers basic update capabilities (add/modify/delete) of the data model to the user, and is able to apply viewpoint settings to the currently open view of FreeCAD using the [coin3D-library](https://bitbucket.org/Coin3D/coin/wiki/Home). However, I am not so sure about the application of the camera settings, specifically I doubt that the mathematics behind it is correct.

The top most layer (Front-end) offers the user the following options:
  - Open a project (a BCF file)
  - Select a random topic 
  - View all comments, add comments to a topic, modify existing comments and delete existing comments
  - Lists at most three snapshots of a given topic and open them in original resolution on double click
  - Lists a list of all viewpoints, with a associated snapshot as icon
  - Save the current state of the BCF file to a given location again

#### 2019-06-25
Currently the lowest layer (Data Model Layer) is finished and initial work has begun on the Interface Layer. The development process, I am currently following, is to write some code and then test it by writing unit tests. But recently I run into strange bugs that occur when I run all test cases at once. As a result, some of these fail, but are the affected test cases executed one by one they succeed. The currently affected test suit is `interface_tests.py`. 