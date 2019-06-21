The BCF package is contained in `./src/bcf` and comprises the whole Data Model Layer, as described in [[Home|Home]]. This page gives a clear understanding of how the Data Model is built and what specialties I implemented to make use of it easier. Lastly I write about the two work horses of this package: `reader.py` and `writer.py`. 

## Representing the BCF file in python
The structure of the BCF package closely resembles the hierarchical structure of a BCF file. In the design phase I oriented myself primarily on the provided [XML Schema Definition files](https://github.com/buildingSMART/BCF-XML/tree/master/Schemas), provided by [buildingSMART](https://github.com/buildingSMART). Every complex type got its own class and references its children through member variables. For example the class representing `Comment` looks like this (here a simplified version is shown that contains only the member variables without any functions): 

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

In this example `Viewpoint` represents another class, contained in the BCF package, which represents a viewpoint. Since classes with just member variables would be of little functional use, every class implements one or more interfaces. They are not actually pure interfaces, as one knows it from Java or C#, but can be compared to abstract classes (for the sake of this wiki page I will call them interfaces anyway). These interfaces can be found in `./src/interfaces` and following is a list of the currently available ones: 

- `XMLName`: Provides every implementing class with the member variable `xmlName`. This variable shall be set to the name of the XML node the respective class represents. In addition to this member variable, every inheriting class is supposed to implement `XMLName.getEtElement()`. This function takes on an object of type `xml.etree.ElementTree.Element` and fills it with the content of its member variables in order to return the argument again. At the end of execution of this function the argument shall be a precise XML representation of the class. 
- `Hierarchy`: Provides every inheriting class with the member `containingObject`. This member variable is supposed to be set to reference the object that contains an instance of the class. For example: an instance of `Markup` contains a list of instances of `Comment`. Therefore in every instance of `Comment` `containingObject` is set to reference the instance of `Markup`. In addition to the inherited member, `Hierarchy` provides a convenience function `getHierarchyList()` that iteratively goes up the chain and stores every `containingObject` in a list until it reaches the top. This list is then returned. The topmost element of the so constructed hierarchy is an object of type `Project`. `Project` directly represents the contents of `project.bcfp` and a list with all topics contained in the project/BCF file.
- `Identifiable`: This interface is inherited by nearly every class, and provides every object with a unique `id`. This `id` is created upon creation of the object, and is not supposed to be changed during the lifetime of the object. Even if a deep copy of the object is created, the value of `id` shall stay the same. This enables efficient search algorithms that start at the top (`Project`) and search the whole data model for an object matching the supplied `id`.
- `XMLIdentifiable`: Apart from `Identifiable` this interface is only implemented by classes that represent XML nodes that are identified by the `Guid` attribute. These nodes are:
    - `Comment`
    - `Viewpoint`
    - `Project`
    - `Topic`
Thereby it supplies the above listed classes with a member `xmlId` that holds the value of `Guid` inside an instance of pythons `uuid.UUID` class. 
- `State`: Every class that represents a node or attribute in the XML file implements `State`. State provides its heirs with a member `state` that is an instance of the enum type `State.States` (an enum defined inside the interface `State`). Every implementing class can, thus, assume one of the following four states:
    - `ORIGINAL`: nothing has changed since the object was created or since the last file update
    - `ADDED`: this object was newly created after the data model was read in or updates were written to file
    - `DELETED`: an object in this state will be deleted from the BCF file in the next update. This state can only be assumed after the data model was read in.
    - `MODIFIED`: the value of an object in this state was changed. **BUT** this state is not transitive. Therefore if a `Comment` was changed the instance of `Comment` will be in state `MODIFIED` but its `containingObject`, of type `Markup`, will not. It actually is a bit more complex than that, but this will be explained shortly.

Although it might seam pretty intuitive to represent simple XML nodes (like `Author` of a `Comment`) as atomic member variables inside the respective class, that is not the way I chose to do in the end. Every representation of a simple XML node or an XML attribute is itself an instance of `SimpleElement` or `Attribute` respectively. Both of these classes are defined inside `project.py`. This kind of representation of the simplest XML nodes/attributes offers the advantage of also being able to maintain a state, assign a XML name and assign each such object its own unique `id`. The value of `xmlName` of an instance of `SimpleElement` or `Attribute` thereby is either the tag of the XML node or the name of the attribute it represents. This enables a more fine grained approach to updating the BCF file and avoids duplication of bookkeeping code (like the name of the XML element a class member is serialized to).

***

In the next two sections I will describe the basic inner workings of `reader.py` and `writer.py`