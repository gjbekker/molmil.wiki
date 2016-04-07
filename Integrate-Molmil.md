#### Integration examples

It is possible to integrate Molmil on your own website. The following example is a simple webpage including the required JavaScript to load and initialize Molmil: <br />
<a target="_blank" href="http://gjbekker.github.io/molmil/examples/simple.html">Simple integration example</a>.

It's also possible to add custom functionality to the pages such as follows: <br />
<a target="_blank" href="http://gjbekker.github.io/molmil/examples/custom-select.html#2prg-A">Advanced integration example</a>. <br />
In the above example the <a target="_blank" href="http://pdbj.org/mine/summary/2prg">2prg</a> entry is loaded and the A chain is displayed. Furthermore, the binding sites annotated within the entry are also listed and can be toggled via the check boxes. Additionally, the display modes can be modified via the radio elements below the canvas.

An overview of available examples can be found on the <a href="https://github.com/gjbekker/molmil/wiki/Molmil-integration-examples">Molmil integration examples</a> page.
#### Deployment methods


The simplest way to deploy Molmil is to use the example described above. This simply uses the version of Molmil hosted on GitHub. However, if you would like to have a copy of Molmil on your own server/workstation, you can do the following:

1. Go to <a target="_blank" href="https://github.com/gjbekker/molmil/tree/gh-pages">Molmil's GitHub Page</a> which holds all the required files for deployment.
2. Click on `Download ZIP` to download a package containing all the files in the above directory. Then unpack this file on your server or workstation.
3. The `index.html` file contained in this package has been configured to use the Molmil version contained in the package. To test it out, you can simply open this file directly in your web browser. In case you place this on a server and would like to use this deployed version of Molmil from a script in a different folder, make sure that you have set the following variables correctly:
  - Path to `molmil.js` in your html file:
  ```html
  <script src="http://domain.com/path/to/molmil/molmil.js"></script>
  ```
  - Configure molmil_settings/src so that Molmil can find the correct path for all the required libraries and resources:
  ```javascript
  var molmil_settings = {src: "http://domain.com/path/to/molmil/"};
  ```