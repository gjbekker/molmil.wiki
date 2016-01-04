### Browsers requirements
To be able to run Molmil, you need a web browser that supports WebGL. To test for WebGL support, see http://webglreport.com/?v=1. <br />
In addition, to be able to load large structures, sufficient memory is recommended. Especially for the extremely large structures consisting of millions of atoms such as <a href="http://pdbj.org/mine/summary/3j3q" target="_blank">3j3q</a>, 8GB of memory and a 64-bits browser are recommended. Note however that due to a limitation in Chrome's JavaScript engine, this entry cannot be loaded (Chrome cannot load large data files). Using 64-bits Firefox or 64-bits Safari is recommended in these cases.

### Deployment
If you want to deploy Molmil on your own workstation or server, besides `molmil.js`, `molmil_dep.js`, `molmil.css` and the `shaders/` folder, Molmil has some additional dependencies:
- `cif.js` (https://github.com/gjbekker/cif-parsers)
- `gl-matrix-min.js` (https://github.com/toji/gl-matrix)
- `FileSaver.js` (https://github.com/eligrey/canvas-toBlob.js & http://purl.eligrey.com/github/FileSaver.js)
- `pako.js` (https://github.com/nodeca/pako)

Furthermore, an index.html file is required and the mmcif dictionary file in case mmcif/pdbml files need to be loaded. For a full overview of the required files see the Molmil GitHub Pages branch: https://github.com/gjbekker/molmil/tree/gh-pages. Note that the files within the GitHub Pages branch can also be loaded directly in your custom web-app. See https://github.com/gjbekker/molmil/wiki/Integrate-Molmil for additional details.