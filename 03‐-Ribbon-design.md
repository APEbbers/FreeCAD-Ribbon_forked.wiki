When clicking on the button "Ribbon Design" in the Application menu, a Ribbon Design dialog will show up.  
Please be aware that in order to get all the commands per toolbar and per workbench, all workbenches need to be loaded. This will result in a loading time of the menu. It can take a minute or two.
  
The dialog will modify the "RibbonStructure.json" file which is used to store the design of the ribbon UI.
  
### The UI

<img src="https://github.com/user-attachments/assets/8e38a109-876a-488a-9c09-579bdfd0f8d2" height="500">

The Ui is divided in 4 main sections:
* The tab bar
* Reset and restore buttons
* Dialog buttons
* Help button
  
<ins>Tab bar</ins>  
With the tab bar you can select the different tabs
  
  
<ins>Reset and restore buttons</ins>  
The restore button is used to restore the current "RibbonStructure.json" to a previous version. For this the backup function needs to be enabled.
With the reset button you can reset the ribbon to the initial design. For this the file "RibbonStructure_default.json" is used. See chapter "Scripts"on how to create your own "RibbonStructure_default.json" file.
  
  
<ins>Dialog buttons</ins>  
The update button updates the "RibbonStructure.json" without closing the dialog.  
The cancel button closes the dialog without updating "RibbonStructure.json".  
The close button updates the "RibbonStructure.json" and closes the dialog.  

<ins>Help button</ins>  
This button opens the home page of this wiki in your default browser.
  
### The quick access toolbar
<img src="https://github.com/user-attachments/assets/50d5a520-10cb-4377-9a99-c485983e277d" height="500">

<ins>Filter area</ins>
The filter area can be used to shorten the list of commands. This can be helpful when searching for a command.  
  
<ins>Add commands to the quick access toolbar</ins>  
On the left you will see all commands with an icon that are present in FreeCAD. You can select multiple commands and add them to the list on the right by clicking on the arrow pointing to the right. If you select a command on the list on the right and click on the arrow pointing to the left, you remove the command from the quick access toolbar.  
You can sort the commands on the quick access toolbar by select a command and click on the arrows point up or down.
  
  

### Exclude panels  

<img src="https://github.com/user-attachments/assets/d80b6d1a-8765-480e-aabe-235299051025" height="500">

It is important to understand that all panels are based on FreeCAD toolbars. (Except for custom panels)
This tab will show a list of toolbars which can be excluded from being used to create panels for the ribbon.

<ins>Filter area</ins>  
The filter area can be used to shorten the list of toolbars. This can be helpful when searching for a command.  

<ins>Exclude panels</ins>  
You can exclude panels by selecting one or more toolbars from the list on the left.  
Click on the arrow pointing to the right, to exclude the selected toolbar(s).
Select an excluded toolbar and click on the arrow pointing to the left, to include the toolbar again.
