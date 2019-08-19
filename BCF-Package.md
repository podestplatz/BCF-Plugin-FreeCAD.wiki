The BCF package is contained in `./bcfplugin/rdwr` and comprises the whole Data Model Layer, as described in [[Home|Home]]. This page gives a clear understanding of how the Data Model is built and what specialties were implemented to make using them easier. Lastly I write about the two work horses of this package: `reader.py` and `writer.py`. 

## Representing the BCF file in python
The structure of the BCF package closely resembles the hierarchical structure of a BCF file. In the design phase I oriented myself primarily on the provided [XML Schema Definition files](https://github.com/buildingSMART/BCF-XML/tree/master/Schemas), provided by [buildingSMART](https://github.com/buildingSMART). From every complex XML type I derived a class. Every class has members that represent the children of the respective XML node. For example below you will find a simplified version of the class representing a comment: 

```python
class Comment: 
   guid: str
   author: str
   date: datetime
   comment: str
   viewpoint: Viewpoint
   modifiedAuthor: str
   modifiedDate: datetime
```

In the above example `Viewpoint` represents another class, contained in the BCF package, which represents a viewpoint. Since classes with just member variables would be of little functional use, every class inherits from one or more abstract classes, which will be called interfaces from now on (although they are not actually pure interfaces, as you might know them from Java or C#). These interfaces can be found in [./bcfplugin/rdwr/interfaces](https://github.com/podestplatz/BCF-Plugin-FreeCAD/tree/feature/gui/bcfplugin/rdwr/interfaces) and following is a list with an accompanying description: 

- **XMLName**: Provides every implementing class with the member variable `xmlName`. This variable shall be set to the name of the XML node the respective class represents. If, in the constructor of the implementing class, the constructor of `XMLName` is not passed a name then the name of the class is written to `xmlName`. To clarify consider the code example below showing initialization code of `XMLName`.
In addition to this member variable, every inheriting class is supposed to implement `XMLName.getEtElement()`. This function takes on an object of type `xml.etree.ElementTree.Element` and fills it with the content of its member variables in order to return the modified version again. At the end of execution of this function the argument shall be a precise representation of the class and its members in XML form. 
    ```python
    class XMLName:
         def __init__(self, name=""):
             if name == "":
                 name = self.__class__.__name__
             self.xmlName = name
    ```

- **Hierarchy**: Provides every inheriting class with the member `containingObject`. This member variable is supposed to be set to reference the object that contains an instance of the class. For example: an instance of `Markup` contains a list of instances of `Comment`. Therefore in every instance of `Comment` `containingObject` is set to reference the instance of `Markup`. In addition to the inherited member, `Hierarchy` provides a convenience function `getHierarchyList()` that iteratively goes up the chain and stores every `containingObject` in a list until it reaches the top. This list is then returned. The topmost element of the so constructed hierarchy is an object of type `Project`. `Project` directly represents the contents of `project.bcfp` and a list with all topics contained in the project/BCF file. The code example below shall illustrate the behavior of Hierarchy based on two classes `A` and `B`, where an object of `B` is stored inside `A`. 
    ```python
    class A(Hierarchy):
        def __init__(self, obj):
            Hierarchy.__init__(self, None)
            self.child = obj
            self.child.containingObject = self

    class B(Hierarchy):
        def __init__(self):
            Hierarchy.__init__(self, None)

    b = B()
    a = A(b)
    b.getHierarchyList()
    #Result: [<class B 0xFFFFFFFF>, <class A 0xFFFFFFFF>]
    ```
- **Identifiable**: This interface is inherited by nearly every class, and provides every object with a unique `id`. This `id` is created upon creation of the object, and is not supposed to be changed during the lifetime of the object. Even if a deep copy of the object is created, the value of `id` shall stay the same. This enables efficient search algorithms that start at the top (`Project`) and search the whole data model for an object matching the supplied `id`.
- **XMLIdentifiable**: Apart from `Identifiable` this interface is only implemented by classes that represent XML nodes that are identified by the `Guid` attribute. These nodes are:
    - `Comment`
    - `Viewpoint`
    - `Project`
    - `Topic`

  Thereby it supplies the above listed classes with a member `xmlId` that holds the value of `Guid` inside an instance of python's `uuid.UUID` class. 
- **State**: Nearly every class that represents a node or attribute in the XML file implements `State`. It provides its heirs with a member `state` that is an instance of the enum type `State.States` (an enum defined inside the interface `State`). Thus every implementing class can assume one of the following four states:
    - `ORIGINAL`: nothing has changed since the object was created or since the last file update
    - `ADDED`: this object was newly created after the data model was read in or updates were written to file
    - `DELETED`: an object in this state will be deleted from the BCF file in the next update. This state can only be assumed after the data model was read in.
    - `MODIFIED`: the value of an object in this state was changed. **BUT** this state is not transitive. Therefore if a `Comment` was changed the instance of `Comment` will be in state `MODIFIED` but its `containingObject`, of type `Markup`, will not. It actually is a bit more complex than that, but this will be explained shortly.

### Representation of Simple Slements and Attributes
Although it might seam pretty intuitive to represent simple XML nodes (like `Author` of a `Comment`) as atomic member variables inside the respective class, that is not the way chosen in the end. Every representation of a simple XML node or a XML attribute is itself an instance of `SimpleElement` or `Attribute` respectively. Both of these classes are defined inside `project.py`. This kind of representation of the simplest XML nodes/attributes offers the advantage of also being able to maintain a state, assign a XML name and assign each such object its own unique `id`. The value of `xmlName` of an instance of `SimpleElement` or `Attribute` thereby is either the tag of the XML node or the name of the attribute it represents. This enables a more fine grained approach to updating the BCF file and avoids duplication of bookkeeping code (like the name of the XML element a class member is serialized to).

The integration of members of type `SimpleElement` or `Attribute` is hidden from the user of these classes. At time of instantiation, the constructor receives values of integral types, for these members. In the constructor these values are wrapped inside an instance of `SimpleElement` or `Attribute` respectively. Every such class is supposed to also implement properties for every member of type `SimpleElement` or `Attribute`, providing an easy way to access the value stored inside these objects. Further, the names of the members shall be prefixed with '_', whereas the name of the accompanying property shall be the same name without the prefix. Following a trimmed version of the class `Comment` again: 

```python
class Comment: 
    def __init__(self, 
                 ...
                 comment: str,
                 ...):
        ...
        self._comment = SimpleElement(comment, "Comment", self)
        ...

    @property
    def comment(self):
        return self._comment.value
    
    @comment.setter
    def comment(self, newVal):
        self._comment.value = newVal
```

`project.py` also defines a third class in relation to simple elements and that is `SimpleList`. It has the same characteristics, but envelops a list of simple elements into one object, with some bookkeeping done.


### Representation of Viewpoints

Like all other complex elements, viewpoints are represented by a hierarchy of classes. The difference, however, is that according to the documentation [viewpoints are immutable](https://github.com/buildingSMART/BCF-XML/tree/master/Documentation#viewpoints). This fact removes the necessity of maintaining a state for every class representing just part of the viewpoint. In more detail the reasons being:
  1. since a viewpoint can't be modified, no object can be modified by itself (here object refers to an object representing part of a viewpoint, like an instance of `Point` for example); 
  2. and only a complete viewpoint can be added and deleted therefore, again, no dedicated state has to be maintained for a single object, other than an instance of `Viewpoint` itself. 

Thus only `Viewpoint` inherits from `State`.
For the same reasons, only `Viewpoint` itself implements `Identifiable`. 

***

In the next two sections I will describe the basic inner workings of `reader.py` and `writer.py`

## Reading-in a BCF file
A BCF file is in essence just a zip file of the following structure: 
```
file.bcf
 |--topic#01/
 |   |--markup.bcf
 |   |--viewpoint.bcfv
 |   \--snapshot.png
 |--topic#02/
 |   |
 |   ...
 ...
 |--project.bcfp
 \--bcf.version
```

The general approach to reading such a file is comprised of the following steps: 
1. unpack the zip file to a temporary directory, thereby utilising python's [tempfile-package](https://docs.python.org/3/library/tempfile.html) 
2. verifying the version of the BCF file (stored in `bcf.version`) and checking if its in the list of supported versions, currently BCF version 2.1 is supported
3. reading `project.bcfp` and all the topic directories with its contents into the data model

Before however an XML file (e.g.: `viewpoint.bcfv` or `markup.bcf`) is read in it is verified by the python package [xmlschema](https://pypi.org/project/xmlschema/). The library contained in this package takes a XSD file and then tries to decode/validate the supplied XML file. During runtime the reader checks whether the schema files (XSD files) are already present on disk, if not it tries to download them from the [buildingSMART/BCF-XML](https://github.com/buildingSMART/BCF-XML/tree/master/Schemas) repository. 
If `xmlschema` could decode/validate a file, it returns the contents as a python dictionary. For parsing the contents of the dictionaries filling the data model with its contents `reader.py` utilises `build*()` functions. For more information on these functions please refer to the code documentation in [reader.py](https://github.com/podestplatz/BCF-Plugin-FreeCAD/blob/master/bcfplugin/rdwr/reader.py).

The, in step 1, extracted zip file, stays in the temporary directory during the lifetime of the plugin. It gets created using [tempfile-package](https://docs.python.org/3/library/tempfile.html). Every file and directory created during the lifetime is prefixed with "bcfplugin_". This prefix is then used to remove all files in the temporary directory at plugin-startup that remained from a previous execution of the plugin. 

All these steps are taken care of by the function `reader.readBcfFile()`. It takes on the path of the BCF file to read in and at the end returns an instance of type `Project` that contains all decodable data. 

### What if something could not be decoded/parsed? 
`xmlschema` provides [three modes](https://xmlschema.readthedocs.io/en/latest/usage.html#xsd-validation-modes) with which a XML file is decoded/validated. These are *strict*, *lax* and *skip*. `reader.py` uses the mode *skip* in which all elements and attributes, that could not be decoded/validated against the corresponding XSD file, are skipped. 


## Writing-out a BCF File
The headline might give the wrong impression on the approach that is taken to make changes in the data model permanent. It might suggest that the data model, upon closing the plugin, is serialized and compressed to a zip file. That is not the actual approach, which will be explained in this section.

`writer.py` handles everything associated to writing a BCF file and uses for every operation one of the three main functions 
- `addElement()`
- `modifiyElement()`
- `deleteElement()`

Every function takes on an object of a class in the data model and updates the unzipped BCF file, in the temporary directory accordingly. For example one might write the following code: 

```python
project = reader.readBcfFile(pathToFile)
if len(project.topicList) > 0:
    topic = project.topicList[0].topic
    topic.title = "Hello World"
    writer.modifyElement(topic)
```

In the above code example, a BCF file is read in and subsequently checked to have read in more than one topic. If that is the case the title of the first topic is set to `"Hello World"`. By calling `writer.modifyElement()` on the modified topic instance the extracted BCF file gets updated to reflect the new state of the data model. 

However, this example shall only serve as aid to understanding the `writer`-module. The user is not supposed to call one of the listed update-functions directly. Instead, `writer.py` provides another way of issuing updates to the data model which becomes clear when looking at the two lists it manages:
- `projectUpdates`: contains a chronological list of updates that still have to be processed
- `projectSnapshots`: every successfully processed update is stored in this list. However it stores only the `N` most recent, finished updates. 

In the context of `writer.py` an update is a tuple consisting of (1) a deep copy of the whole data model from the time when the update was issued, (2) a reference of the object that has to be updated and (3) the value the object had before the update. Latter element is only set if the update is a modification to an object, and is `None` if the object shall be added or deleted. 
In addition to these two lists `writer.py` exports two functions: 
- `addProjectUpdate()`: appends the supplied update to `projectUpdates`
- `processProjectUpdates()`: processes the list `projectUpdates`, beginning at the oldest element. If an update could not be processed then this function returns the copy of the data model that is erroneous. 

**Note**: For modifying the data model functions provided by `pI.py` should be used instead of directly interfacing with the `writer.py`-module!

### Update Approach
Therefore `writer.py` implements an in-place-update approach to writing a BCF file. The reason this type of making changes persistent was chosen in favor of just serializing the whole data model at one point in time stems from the following problem: 

    BCF files are not guaranteed to comply with the XSD files to 100%.

This problem led to the problem of how to edit such files, and make them accessible to the user. It was clear that elements and attributes that could not be decoded/validated also won't be stored in the data model. Thus they only reside inside the extracted BCF file. These elements or attributes, however, could still hold valuable information the creator and user don't want to get lost. The in-place-update approach preserves these not decodable/validatable elements by not overwriting them, as would the other approach do.