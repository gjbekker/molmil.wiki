### How to play an animation such as a trajectory file or a PDB entry with multiple models
1) Load a PDB file from your local hard drive containing multiple models or an NMR PDB entry such <a target="_blank" href="http://gjbekker.github.io/molmil/#molmil.loadPDB('1q9f')">1q9f</a> <br />
2) From Molmil's main menu (&#9776;), select "Animation" <br />
3) Click on the play button (&#9658;) to play the animation <br />
4) Use the other controls in the panel to reset or manually change the frame/model. <br />

### How to open the command line interface
In the left bottom corner there is a "<" button. Clicking on it will open the command line interface. Clicking on ">" will again close the command line interface.

### How to open a file from the local hard drive
1) From Molmil's main menu (&#9776;), select "Open" and then one of the file formats (above the separation line) <br />
2) Choose a file and click on "Load" to load the entry <br />
<br />
Alternatively, drag and drop one or multiple files from your local hard drive directly into Molmil's canvas.  <br />See <a target="_blank" href="https://github.com/gjbekker/molmil/wiki/Molmil-usage">Alternative file input</a> for supported file extentions.

### How to save a PNG image
1) From Molmil's main menu (&#9776;), select "Save" > "PNG image" <br />
2) Adjust the slider to increase or decrease the resolution (the aspect ratio will not be modified) <br />
3) Click "Save" to save the PNG file.

### How to modify the projection mode
1) From Molmil's main menu (&#9776;), select "Settings" <br />
2) Under "Projection mode" select either "Perspective projection" or "Orthographic projection" <br />
3) Click on "Save" to save the settings. Molmil will remember your preferences the next time you use Molmil.

### How to manipulate the display and/or color modes
There are three options: <br />
##### Via the _Structures menu_ <br />
1) Open the right-side menu (<<<)  <br />
2) Navigate through the structures, chains and residues by left-clicking on the objects with a "+" in front of them. <br />
3) Right-click on one of the objects to display the context menu. <br />
4) Navigate through the context menu to modify the display or color mode of the selected object <br />
 <br />
##### Via the _In-canvas menu_ <br />
1) Hover the mouse cursor over the atom, residue or chain you want to modify <br />
2) Right click on the object <br />
3) The context menu will display information about the clicked atom in the first line of the context menu. Confirm whether the selection is correct <br />
4) Navigate through the context menu to modify the display or color mode of the selected object <br />
 <br />
##### Via the _Command line interface_ <br />
1) Open the command line interface ("<" button in the bottom-left corner) <br />
2) Issue the appropriate select commands <br />
3) Issue the appropriate display/color commands <br />
A list of example commands can be found on the <a target="_blank" href="https://github.com/gjbekker/molmil/wiki/Simple-CLI-examples">Simple CLI examples page</a>