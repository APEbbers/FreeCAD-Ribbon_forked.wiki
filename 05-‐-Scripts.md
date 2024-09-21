Standard three scripts are provided to help setup and customize the FreeCAD Ribbon.

<img src="https://github.com/user-attachments/assets/5c8ebc7e-062e-46c1-bc9f-c3f4ef993308" height="400">  

The script are located in the directory "Scripts" in the folder of this add-on. For example, in windows this is:  
_"C:\Users\<User name>\AppData\Roaming\FreeCAD\Mod\FreeCAD-Ribbon\Scripts"_  

You can of course customize these scripts or add your own scripts if you like. These will then also appear in the script menu.
Click on a script and it will be opened in FreeCAD. You can then run it by pressing Ctrl+F6 or go to Macro -> Execute macro.

<ins>CreateDefaultRibbonStructure.py</ins>  
<img src="https://github.com/user-attachments/assets/cfe02bbb-c6f7-43af-a40a-0865e5aa3bfb" height="400">
<img src="https://github.com/user-attachments/assets/0d6f8bb0-a5d5-49c4-a008-625b0897a5d1" height="400">  
This macro is ment to create a starting point for your own Ribbon design. When running this script, for every workbench every first command of a panel will be set to large. If you have already some customization done for a workbench you can add this to the script. Comments are provided within the script to clarify the functions. The standard customization as provided with the Ribbon is already added to the script.
  
After running this script, a file called "RibbonStructure_default.json" is created. This is used by the Ribbon Design Dialog to reset the ribbon.  
You can change the name of this file to a different name if you like.
  
<ins>GenerateCommandsList.py</ins>  
With this script you can create a list of commands. The list looks as shown in the picture below.  
<img src="https://github.com/user-attachments/assets/180723f2-697b-4f14-bc11-c743d79b605c" height="400">  
A list item consists of the commandname followed by a list. This list consists of three items:  
1. The name of the workbench to which the command belongs to  
1. The menu text of this command. (This is what is shown on the ribbon by default)
1. Three dots. You can replace these dots with your own menu text.
This command list is used by the next script: "UpdateCommandNames.py"  

As with "CreateDefaultRibbonStructure.py" you can add toolbars, workbenches, icon only toolbars, etc to the various lists. These will be ignored by the script. 
  
<ins>UpdateCommandNames.py</ins>  
With this script you can update your "RibbonStructure.json" file with your custom menu text.
If you want to update a different json file, you can change this in the script.  


