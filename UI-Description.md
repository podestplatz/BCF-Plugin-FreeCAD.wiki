## General description of the UI

The intention behind the design of the plugin was to make it streamlined and intuitive. For this reason it is that only one option is given the user right after the launch of the plugin: to open a BCF file. Has a file been selected, the remaining parts of the GUI are shown. The UI is separated into groups, which are shown and hidden depending on the state of the application. For example the initial screen is comprised of just one small part of the whole UI which is always shown. It is called "project-group". 

Right after opening of a file four groups are shown, aligned from top to bottom (project, topic, comment snapshot). The information displayed in each of them was considered to be most emphasized by the standard, and thus was placed right on the opening window. 

Most emphasized, however, is the comment system which is placed at the center of the window. Apart from the general concepts of the UI, which are described below, the comment system links to another group, the snapshot group. If a comment, displayed in blue color, is being selected then automatically a viewpoint in the viewpoints list is also selected. Such comments are referred to as "special comments", because they reference a viewpoint. This link between a comment and a viewpoint is made apparent by the mutual selection. However, the direction of mutual selection goes only from comment to viewpoint and not the other way around. 

As already mentioned above, there are some general concepts tat go through the complete UI experience. The most rudimentary, though, is that elements in lists and tables can be selected by a single left mouse click. this operation does not alter the state of FreeCAD in any way, at most some elements are shown/hidden as a result.
Issuing a double click starts an action that either provides means to change the data model of the plugin or modifies the object view of FreeCAD. For example: is a comment double clicked, or a table element in the topic metrics window, an editor opens, enabling the modification of that particular value in the data model. 
The third and last concept is the one of submission of modified or new data. In an editor, if finished with the data entry, [Enter] starts the submission. Before the first modification can be submitted, the plugin asks for an E-Mail address of the author. It can be left empty. This is done to keep information about who was the last person that edited a comment or topic. If no author will be given and an already modified comment or topic is about to be modified once more the previous modifier's E-Mail address will be deleted. This prevents users from masquerading their changes as someone else's.

## UI Elements

TODO: write about the behavior of each element.

## Design choices

TODO: write about the menu situation.