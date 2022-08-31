## Treestructure (File/Folder Structure of a Project)

Treestructure is the folder an file view of the Ide.\
It can be analized and manipulated in code. Files and folders can be hidden, added, deleted and their apperance can be altered.

![image](https://user-images.githubusercontent.com/61619428/187498701-34cc8e71-8010-45e5-86db-2afbc00f5f4f.png)

## Implementing TreeStructureProvider

To change the treestructure there must be an implemetation of `TreeStructureProvider` and implements the `modify()` method. The method is called each time the filestructure is updated(file added/deleted or opening/closing folders). Each file/folder is a node that holds the files properties and can be manipulated.

## Treestructure registration in plugin.xml

The class that implements the `TreeStructureProvider` Class must be registered in plugin.xml by added the  `<treeStructureProvider implementation=""/>` tag and adding the packagepath of the implementation as parameter.
