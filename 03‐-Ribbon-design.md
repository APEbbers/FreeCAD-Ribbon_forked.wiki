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