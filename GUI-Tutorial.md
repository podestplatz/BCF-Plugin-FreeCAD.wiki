The following paragraphs shall give you an introduction into the graphical user interface of the plugin.
Starting point of this tutorial is the already opened plugin, that means right after you started the `BCFPlugin.FCMacro` from inside FreeCAD or right after you have executed:

```bash
$> python plugin_view.py
```
----
You are presented with a rather small window: 

![Initial window presented to the user](https://github.com/podestplatz/BCF-Plugin-FreeCAD/blob/feature/gui/tutorial-screenshots/starting-window.jpg)

### Opening a BCF File

The group containing the "Open"-Button (further called "Project-Open"-group) with the label besides, will be present through the lifetime of the plugin. Thus at every point in time another project file can be opened. But beware: _opening another project file without saving it beforehand does discard the current working state!_. 

You are presented with the file open dialog that already filters for "*.bcf" and "*.bcfzip" files.

<img src="https://github.com/podestplatz/BCF-Plugin-FreeCAD/blob/feature/gui/tutorial-screenshots/file-open-dialog.jpg" width="40%" alt="File open dialog"/>

When a file was selected, the plugin extracts the contents of the [[underlying zip file|Home]] into a new directory in the system's temporary directory. After that the contents of the extracted files are read into the data model.
After completion of this process the GUI builds up completely and looks like the following: 

<img src="https://github.com/podestplatz/BCF-Plugin-FreeCAD/blob/feature/gui/tutorial-screenshots/no-topic-selected.jpg" width="40%" alt="Opened project without selected topic"/>


### Opening a topic

Per default no topic is opened and the plugin's UI looks rather empty. In the group below the "Project Open"-group you will find a combo-box (drop-down list) labeled "Topic", this group shall further be called topic-group. It shows every topic that is available in the project and could be parsed. The combo-box shows only the the titles of the projects.

If you have selected a topic, the contents of it will automatically populate the remaining UI elements (e.g.: the comment list, the snapshot bar and the viewpoints list).

<img src="https://github.com/podestplatz/BCF-Plugin-FreeCAD/blob/feature/gui/tutorial-screenshots/topic-selected.jpg" width="40%" alt="A topic was selected"/>

The group right below the topic-group is the comment-group. It is consists of two elements: a list of comments, and a line edit element that enables the user to add new comments.


### Comments

A comment is shown in a customized, two-line list element. In the first line, the main line, the actual text of the comment is displayed. The second line contains the author of the latest change to the comment and the date of the latest change. If the comment was just created and no change has taken place since then, the original author  and the date of creation will be shown. 

The following screenshot shows a resized version of the plugin. 

<img src="https://github.com/podestplatz/BCF-Plugin-FreeCAD/blob/feature/gui/tutorial-screenshots/comment-view-delete-button.jpg" width="40%" alt="Resized view of the plugin plus delete button above one comment"/>

The above screenshot not only gives a good view of the comment elements but also shows a delete button on the right side of one comment. This delete button will show up over the comment the mouse is hovering over. A push of this button will delete the corresponding comment.

**Note:** The first comment is painted in blue! This means that linked to that comment is a viewpoint. Selecting such a comment will automatically also select the corresponding viewpoint in the viewpoints list (see below). However, at the point of writing (2019-07-24) this feature was only planned but not implemented.


#### Adding/Modifying comments

A comment can be easily added by utilization of the line edit field below the comments list (the second element in the comment-group). In addition to the comment it is required to also add the email address of the author. Comment and author's eMail have to be separated by " -- ". If you have finished writing a new comment, hit [Enter] and the comment gets submitted.

<img src="https://github.com/podestplatz/BCF-Plugin-FreeCAD/blob/feature/gui/tutorial-screenshots/comment-view-add-comment.jpg" width="40%" alt="Adding a new comment"/>

Existing comments can be modified also. To do that double press, with the left mouse button, onto the desired comment. The comment text and the author are presented to you inside a drop-in text editor in the format described above. Now you can edit the comment. Also change the author's eEmail address, if it does not already match your own. This is not required by design, but it is good practice to foster good collaboration!
To submit the changes hit the [Enter] key. The drop-in text editor disappears and the updated comment will be shown. 

<img src="https://github.com/podestplatz/BCF-Plugin-FreeCAD/blob/feature/gui/tutorial-screenshots/edit-comment.jpg" width="40%" alt="Modification of a comment"/>


### Exploring Snapshots and Viewpoints

The bottom-most group is called the "snapshot"-group, due to a lack of better names I took the name of the first element I added to this group. 
It, however, actually not only shows snapshots associated with the opened topic, but has the capability of displaying one of many widgets. The desired widget to show can be selected in the combo-box. Currently it is possible to open one of two widgets/views: 

- **Snapshot-List**: This view/list displays at most three snapshots in a horizontal list. Snapshots are just plain screenshots of the BIM (Building Information Model) the BCF file was created for. With a double press on one snapshot it can be opened in a separate window in its full resolution. 
- **Viewpoints-List**: The viewpoints list is a vertical list of all viewpoints associated with a topic. Viewpoints are just settings that describe how the BIM shall be displayed to make the issue with it more clear. Each viewpoint is accompanied by an icon if the viewpoint has an associated snapshot.

The screenshot below shows the viewpoints list: 

<img src="https://github.com/podestplatz/BCF-Plugin-FreeCAD/blob/feature/gui/tutorial-screenshots/viewpoints-list.jpg" width="40%" alt="Viewpoints list"/>