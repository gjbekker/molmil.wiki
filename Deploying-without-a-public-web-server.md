### Dropbox

Using Dropbox it is possible to store files which can be loaded by Molmil, if these files are made publicly accessible.
The following URL loads a script stored inside a Dropbox account and is executed within the Molmil scripting environment:
https://gjbekker.github.io/molmil/#molmil.loadScript('https://dl.dropboxusercontent.com/s/1ro6u41m1xd7c72/script.js');

This script has the following content:

```javascript
var onload = function(target, struc) {
  molmil.displayEntry(struc, molmil.displayMode_Default);
  molmil.displayEntry(struc, molmil.displayMode_Stick_SC);
  molmil.colorEntry(struc, molmil.colorEntry_Default, null, true, target);
}

molmil.loadFile("https://dl.dropboxusercontent.com/s/h0olxmd12mnf9qp/1crn.pdb", "pdb", onload, true);
```

Here, a second file stored inside the Dropbox account (1crn.pdb) is loaded by the script.

This script can also be extended to e.g. load MD trajectories and add additional styling, camera position & orientation and other commands.

The following steps need to be performed to make the files accessible to Molmil:

1. Set all the required files to public, i.e. share it so that anyone with the link can view these files via the "Share" widget.
2. From the "Share" widget, copy the link via "Copy link". In the case of 1crn.pdb above, the URL is "https://www.dropbox.com/s/h0olxmd12mnf9qp/1crn.pdb?dl=0".
3. However, this URL is not directly accessible by Molmil (or other client side scripts). In order to make this file properly accessible to Molmil, the URL has to be modified slightly. By replacing "www.dropbox.com" with "dl.dropboxusercontent.com", Molmil can properly access the file (https://gjbekker.github.io/molmil/#molmil.loadFile('https://dl.dropboxusercontent.com/s/h0olxmd12mnf9qp/1crn.pdb','pdb')). The URL then becomes "https://dl.dropboxusercontent.com/s/h0olxmd12mnf9qp/1crn.pdb" (the "?dl=0" component is optional). The same process can be repeated for every other file, including the script file.
