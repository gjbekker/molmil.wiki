### Object types
- <b>`molmil.atomObject(xyz, atomName, element, molecule, chain)`</b>: Atom object containing the necessary data for each atom
  - `xyz`: Index within `this.chain.modelsXYZ[]` (note that this refers to the x atom, y-th atom's coordinate is xyz+1, z-th atom's coordinate is xyz+2)
  - `element`: Chemical element of the atom
  - `atomName`: Name of the atom as loaded from the input file
  - `displayMode`: Display mode of the atom (...)
  - `status`: Enables or disables (=hides) the atom (boolean)
  - `rgba`: Red-Green-Blue-Alpha color array for the atom in the format [r, g, b, a], where each element of the array is an integer ranging between 0-255
  - `molecule`: Molecule in the case of a het-group or residue in the case of a protein/dna/rna the atom is part of (pointer to molmil.molObject)
  - `radius`: Van der Waals radius of the atom
  - `AID`: unique ID assigned by Molmil to the atom (used e.g. for the picking interface)

- <b>`molmil.molObject(name, id, chain)`</b>: Molecule object containing the necessary data for each molecule in the case of a het-group or residue in the case of protein/dna/rna
  - `atoms`: Array of atoms part of this molecule
  - `name`: Name of the molecule as loaded from the input file (e.g. residue type)
  - `id`: ID of the molecule as loaded from the input file
  - `RSID`: Same as _id_, unless overwritten by the input file loader
  - `chain`: Chain the molecule is part of (pointer to molmil.chainObject)
  - `ligand`: Indicates whether the molecule is a ligand (boolean)
  - `water`: Indicates whether the molecule is a water (boolean)
  - `status`: Enables or disables (=hides) the molecule (boolean)
  - `next`: Next molecule in the chain (pointer to molmil.molObject)
  - `previous`: Previous molecule in the chain (pointer to molmil.molObject)
  - `rgba`: Red-Green-Blue-Alpha color array for the molecule in the format [r, g, b, a], where each element of the array is an integer ranging between 0-255
  - `sndStruc`: Secondary structure type of the residue (...)
  - `xna`: Indicates whether the molecule is dna/rna (booelan)
  - `showSC`: Indicates whether the sidechains of the residue should be shown (boolean)
  
- <b>`molmil.chainObject(name, entry)`</b>: Chain object containing the necessary data for each chain
  - `name`: Name of the chain
  - `authName`: same as _name_, unless overwritten by the input file loader
  - `molecules`: List of molecules/residues part of the chain
  - `entry`: Entry (file object) the chain is part of
  - `display`: Enables or disables (=hides) the chain (boolean)
  - `modelsXYZ`: Contains the XYZ coordinates for each model's atoms of the chain (first index is model, second index is position of the N't atom's x, as referenced by molmil.atomObject.xyz)
  - `atoms`: List of atoms part of the chain
  - `bonds`: List of bonds, where each bond consists of an array consisting of the two bonded atoms and an integer defining the bond type (1, 2, 3 for single, double and triple bonds)
  - `bondsOK`: Indicates whether the bonds have been initialized (boolean)
  - `displayMode`: Display mode of the chain ()
  - `isHet`: Indicates whether the molecule is a het-group or water (boolean)
  - `rgba`: Red-Green-Blue-Alpha color array for the chain in the format [r, g, b, a], where each element of the array is an integer ranging between 0-255
  
- <b>`molmil.entryObject(meta)`</b>: Entry object containing the necessary data for each entry/file
  - `chains`: List of chains part of the entry
  - `meta`: Associative array with miscellaneous data

- <b>`molmil.polygonObject`</b>

### Settings

Associative array <b>`molmil.settings_default`</b><br />
 - `src`: source location for molmil
 - `pdb_url`: URL for mmjson files (PDB)
 - `comp_url`: URL for mmjson files (chem_comp)
 - `promodeE_check_url`: URL for promode entry status
 - `promodeE_base_structure_url`: URL for promode base structures (pdb)
 - `promodeE_mode_vectors_url`: URL for promode modes (polygon-XML)
 - `promodeE_animation_url`: URL for promode animation (pdb)
 - `molmil_video_url`: URL for molmil mp4 service

### IO
<b>`molmil.loadFile(loc, format, cb, async, soup)`</b>: Loads a file via a URL
- `loc`: url
- `format`: one of `formats`
- `cb`: callback (soup, struc)
- `async`: true/false
- `soup`: molmil.viewer object to load the data into (optional in command-line mode)

<b>formats</b>
- mmjson
- mmcif
- pdbml
- pdb
- polygon-xml
- polygon-json
- gro
- mpbf
- ccp4
- obj
- mdl
- mol2
- gromacs-trr
- gromacs-xtc
- psygene-traj


<b>`molmil.loadPDB(pdbid, cb, async, soup)`</b>
- `pdbid`: PDB id
- `cb`: callback(soup, struc) to be called after loading has completed
- `async`: Indicates whether the file should be loaded asynchronously (boolean)
- `soup`: molmil.viewer object to load the data into (optional in command-line mode)

<b>`molmil.loadPDBlite(pdbid, cb, async, soup)`</b>: Loads a PDB entry in lower quality mode (also tries to download a simplified representation of the entry if availalbe)

<b>`molmil.loadCC(comp_id, cb, async, soup)`</b>
- `comp_id`: chem_comp id
- `cb`: callback (soup, struc) to be called after loading has completed
- `async`: Indicates whether the file should be loaded asynchronously (boolean)
- `soup`: molmil.viewer object to load the data into (optional in command-line mode)

### Styling
<b>`molmil.displayEntry(obj, dm, rebuildGeometry, soup)`</b>
- `obj`: One of `object types` described above
- `dm`: One of `dm` described below
- `rebuildGeometry`: Indicates whether to rebuild the geometry after the style has been set (boolean)
- `soup`: molmil.viewer object associated with the structure (optional in command-line mode)

<b>dm</b>
- `molmil.displayMode_None`: Hides the object
- `molmil.displayMode_Default`: Cartoon rendering for protein/dna/rna, stick for het-groups and waters are hidden
- `molmil.displayMode_Spacefill`: Spacefill rendering with 100% van der Waals radius
- `molmil.displayMode_Spacefill_SC`: Spacefill rendering, only for sidechains
- `molmil.displayMode_BallStick`: Ball (0.33A) and stick (0.15A) rendering
- `molmil.displayMode_BallStick_SC`: Ball (0.33A) and stick (0.15A) rendering, only for sidechains
- `molmil.displayMode_Stick`: Stick (0.15A) rendering
- `molmil.displayMode_Stick_SC`: Stick (0.15A) rendering, only for sidechains
- `molmil.displayMode_Wireframe`: Wireframe rendering
- `molmil.displayMode_Wireframe_SC`: Wireframe rendering, only for sidechains
- `molmil.displayMode_CaTrace`: C-alpha trace rendering (similar to ball-and-stick rendering, only displaying Ca-atoms and bonds between Ca-atoms)
- `molmil.displayMode_Tube`: Tube rendering (smoothly interpolated tube between Ca-atoms)
- `molmil.displayMode_Cartoon`: Cartoon rendering (helices and sheets have special rendering, others are rendered as a regular tube)
- `molmil.displayMode_CartoonRocket`: Alternate rendering for helices (as a rocket)
- `molmil.displayMode_ChainSurfaceCG`: Low detail approximation of the surface of the molecule (similar to Chimera's multiscale surface)

<b>`molmil.colorEntry(obj, cm, setting, rebuildGeometry, soup)`</b>
- `obj`: One of `object types` described above
- `cm`: One of `cm` described below
- `setting`: rgba value in case cm = `molmil.molmil.colorEntry_Custom`
- `rebuildGeometry`: Indicates whether to rebuild the geometry after the style has been set (boolean)
- `soup`: molmil.viewer object associated with the structure (optional in command-line mode)

<b>cm</b>
- `molmil.colorEntry_Default`: Protein/dna/rna is colored by secondary structure element, het-groups and waters are colored by CPK
- `molmil.colorEntry_Structure`: Helices are colored magenta, sheets yellow, turns blue and the rest is white
- `molmil.colorEntry_CPK`: Atoms are colored by CPK
- `molmil.colorEntry_Group`: Chains are colored by a blue-to-red gradient from N- to C-terminal
- `molmil.colorEntry_Chain`: Chains are colored individually
- `molmil.colorEntry_ChainAlt`: Alternate chain coloring (to be more similar to Chimera's color scheme)
- `molmil.colorEntry_ABEGO`: Ramachandran based coloring scheme called ABEGO as described in http://dx.doi.org/10.1073/pnas.1509508112
- `molmil.colorEntry_Custom`: Custom color ([r,g,b,a] value needs to be supplied as `setting`)


<b>`molmil.toggleBU(assembly_id, displayMode, colorMode, struct, soup)`</b>
- `assyembly_id`: PDBx assembly id, select `-1` to disable the BU
- `displayMode`: One of `displayModes` described below
- `colorMode`: One of `colorModes` described below
- `struct`: struct object to apply to (optional, defaults to first structure in soup)
- `soup`: molmil.viewer object associated with the structure (optional in command-line mode)

<b>displayModes</b>:
 - 1: Backbone (wireframe)
 - 2: C-alpha trace (wireframe)
 - 3: Tube
 - 4: Cartoon
 - 5: Coarse surface
 
<b>colorModes</b>:
 - 1: CPK (only for displayModes 1/2)
 - 2: Asymmetric chain
 - 3: Chain
 - 4: Secondary structure
 - []: custom list of colors (each element in the array is an array of [r, g, b, a])

### General

<b>molmil.createViewer(canvas)</b>
 - `canvas`: target canvas

<b>`molmil.animationObj(soup)`</b>
 - `soup`: molmil.viewer object associated with the structure
 - `renderer`: Reference to render object associated with the canvas
 - `frameNo`: Current frame index (in `molmil.chainObject.modelsXYZ`)
 - `motionMode`: Motion mode; 1: forward; 2: backward; 3: swing
 - `init`: Check whether the `this.initialise()` function has been called
 - `delay`: Delay in ms between frames
 - `frameAction`: Extra action to do after generating the new frame (e.g. the MP4 movie builder uses this function to generate a PNG image and send it the to the movie builder)
 - `detail_or`: Detail modifier (by default set to -1 to reduce the quality in animation mode)
 - `infoBox`: Reference to the info box part of the control panel

Methods:
 - `initialise(infoBox)`: Initializes animation object
 - `updateInfoBox()`: Updates the infoBox content (e.g. time in MD simulation)
 - `beginning()`: Moves animation to the beginning
 - `go2Frame(fid)`: Selects and renders a specific frame (fid is the frame index)
 - `previous()`: Moves animation to the previous frame
 - `pause()`: Pauses the animation
 - `play()`: Plays the animation
 - `next()`: Moves animation to the next frame
 - `end()`: Moves animation to the end
 - `forwardRenderer()`: Iterates the animation forward
 - `backwardRenderer()`: Iterates the animation backwards
 
<b>`molmil.viewer(canvas)`</b>: also refereed to as the SOUP object (WHATIF nomenclature http://swift.cmbi.ru.nl/whatif/)
 - `canvas`: The canvas object to bind the viewer to
 
Methods:
 - `clear`: Clears (=deletes) all the molecules part of the 
 - `gotoMol(mol)`: Jumps (selects and focusses) on a specific molecule, where `mol` is a `molmil.molObject`
 - `waterToggle(show)`: Shows (show=true) or hides (show=false) waters
 - `hydrogenToggle(show)`: Shows (show=true) or hides (show=false) hydrogens
 - `restoreDefaultCanvas(canvas)`: _Maybe this function can be deprecated?_
 - `selectObject(x, y, event)`: Picks a object from the screen based on x+y coordinates (from mouse) and the mouse event
 - `loadStructure(loc, format, ondone, settings)`: Loads a structure into the SOUP
   - `loc`: URL of the file to load
   - `format`: Format of the file to load (see IO/formats for more information about accepted formats)
   - `ondone`: Callback function to call after loading has completed
   - `settings`: Associative array with optional settings
 - `loadGromacsXTC(buffer)`: Loads a Gromacs XTC file (MD trajectory) from a buffer object (ArrayBuffer)
 - `loadGromacsTRR(buffer)`: Loads a Gromacs TRR file (MD trajectory) from a buffer object (ArrayBuffer)
 - `loadMyPrestoTrj(buffer, fxcell)`: Loads a MyPresto file (MD trajectory) from a buffer object (ArrayBuffer) with an optional fxcell describing the size of the box in 3 dimensions
 - `loadStructureData(data, format, filename, ondone, settings)`: Loads a file in a similar manner as `loadStructure`, but accepts a data object (either in ASCII or ArrayBuffer depending on the format to load) instead of a URL
 - `buildAminoChain(chain)`: Builds the amino-chain (connects N-C atoms and sets the `molmil.molObject.previous`/`molmil.molObject.next` values)
 - `buildBondList(chain, rebuild)`: Builds the list of connected atoms for a given chain
 - `getChain(struc, cid)`: Gets the `molmil.chainObject` given a chain id (against `molmil.chainObject.name`) and struc (`molmil.entryObject`)
 - `getChainAuth(struc, cid)`: Gets the `molmil.chainObject` given a chain id (against `molmil.chainObject.authName`) and struc (`molmil.entryObject`)
 - `getMolObject4Chain(chain, id)`: Gets the `molmil.molObject` with a given id (against `molmil.molObject.id`) for a given chain (`molmil.chainObject`)
 - `getMolObject4ChainAlt(chain, RSID)`: Gets the `molmil.molObject` with a given id (against `molmil.molObject.RSID`) for a given chain (`molmil.chainObject`)
 - `load_obj(data, filename, settings)`: Loads a OBJ polygon file (where `data` is an ArrayBuffer)
 - `load_ccp4(buffer, filename, settings)`: Loads a CCP4 file
    - `buffer`: ArrayBuffer containing the data
    - `filename`: Name of the file (optional)
    - `setting`: Associative array with optional parameters:
      - `sigma`: Sigma value for the isosurface cutoff
      - `solid`: Whether to render a solid surface or a wireframe surface (boolean)
      - `skipNormalization`: Whether to skip normalization (i.e. set mean to 0.0 and std to 1.0)
 - `load_MPBF(buffer, filename)`: Loads a Molmil Polygon Binary Format file (where `buffer` is an ArrayBuffer)
 - `load_mol2(data, filename)`: Loads a MOL2 file (where `data` is an ASCII formatted string containing the contents)
 - `load_mdl(data, filename)`: Loads a MDL MOL file (where `data` is an ASCII formatted string containing the contents)
 - `load_GRO(data, filename)`: Loads a Gromacs GRO file (where `data` is an ASCII formatted string containing the contents)
 - `load_PDB(data, filename)`: Loads a PDB flat file (where `data` is an ASCII formatted string containing the contents)
 - `calcZ(geomRanges)`: Calculates and returns the optimal Z value for the camera to include the full structure (geomRanges is an array containing min & max values for x, y, z)
 - `load_polygonJSON(jso, filename, settings)`: Loads a JSON formatted polygon file (where `jso` is a JavaScript object (so after parsing a JSON file))
 - `processPolygon3D(struct, vertices, nov_l, noi_l, lineVertices, lines_lists, nov_t, noi_t, triangleVertices, triangle_lists, settings)`: Builds a mesh from JSON/XML polygon data
 - `load_polygonXML(xml, filename, settings)`: Loads a XML formatted polygon file (where `xml` is a pre-parsed XML DOM object)
 - `load_mmCIF(data)`: Loads a PDBx/mmCIF file (where data is an ASCII formatted string)
 - `load_PDBML(xml)`: Loads a PDBML file (where data is a pre-parsed XML DOM object)
 - `load_PDBx(mmjso)`: Loads a PDBx formatted JavaScript Object
 - `calculateCOG`: Calculates the COG of the models loaded in the SOUP
 - `ssAssign(chainObj)`: Estimates secondary structure elements using the DSSP algorithm when the backbone heavy atoms are present, otherwise a Ca-torsion angle based method (http://dx.doi.org/10.1016/0022-2836(77)90207-8)
 - `setCOR(selection)`: Sets the Center Of Rotation to a specific atom (centers the atom and rotation will happen around this atom)
 - `resetCOR()`: Sets COR back to the default (i.e. center of the SOUP)
 
<b>`molmil.geometry`</b>: Object which assists in generating geometry
 - `getSphere(r, detail_lv)`: Retrieves a sphere mesh template of radius `r` for a specific `detail_lv`
 - `getCylinder(detail_lv)`: Retrieves a cylinder mesh template for a specific `detail_lv`
 - `generateCylinder()`: Generats a cylinder mesh
 - `generate(structures, render, detail_or)`: Generates the mesh for the protein structure
 - `build_simple_render_program(vertices_, indices_, renderer, settings)`: Builds a render program using `vertices_` (Float32Array), `indices_` (Uint32Array), `molmil.render` reference and a `settings` object, which is a associative array with the values `uniform_color` (boolean), `slab` (boolean), `slabNear` (float), `slabFar` (float), `lines_render` (boolean), `has_ID` (boolean), `multiMatrix` (boolean), `solid` (boolean)
 - `registerPrograms(renderer)`: Registers programs for rendering protein structures with the render engine
 - `reset()`: Resets all geometry temporary data
 - `initChains(chains, render, detail_or)`: Pre-calculates requirements for chains
 - `initCartoon(chains)`: Pre-calculates requirements for cartoon representation
 - `generateAtoms()`: Generates atoms (spheres)
 - `generateBonds()`: Generates bonds (cylinders)
 - `generateWireframe()`: Generates wireframe representation
 - `generateSurfaces(chains)`: Generates coarse surface
 - `generateCartoon()`: Generates cartoon (and rockets)
 - `buildLoopNcap(t, P, T, N, B, rgba, aid)`: Generates the N-terminal cap of a loop
 - `buildLoopCcap(t, P, T, N, B, rgba, aid)`: Generates the C-terminal cap of a loop
 - `buildLoop(t, t_next, P, T, N, B, rgba, aid)`: Generates a loop segment
 - `buildRocket(t, t_next, P, T, N, B, rgba, aid, isLast)`: Generates a rocket segment
 - `buildHelix(t, t_next, P, T, N, B, rgba, aid, currentBlock)`: Generates a helix segment
 - `buildSheet(t, t_next, P, T, N, B, rgba, aid, isFirst, isLast)`: Generates a sheet segment
 - `priestle_smoothing(points, from, to, skip, steps)`: Applies Priestle smoothing to a set of points (e.g. C-alpha coordinates)

<b>`molmil.polynomialFit(x, y, order)`</b>: Parameterizes a polynomial function
<b>`molmil.polynomialCalc(x, polynomial)`</b>: Calculates the y value given a polynomial function and x value

<b>`molmil.prepare2DRepr(chain, mdl)`</b>: Calculates data required for PTF (tangents, normals, binormals)

<b>`molmil.render(soup)`</b>
 - `clear()`: Clears buffers
 - `reloadSettings()`: Reloads settings from localStorage
 - `selectDefaultContext()`:
 - `initGL(canvas, width, height)`: Initializes WebGL (with width & height)
 - `initRenderer()`: 
 - `updateSelection()`: Generates the mesh for the selected atoms
 - `selectFrame(i, detail_or)`: Selects a frame within an animation
 - `initBuffers()`
 - `renderPicking()`: Renders the scene in picking mode, outputting Atom ID instead of graphics (to identify which atom the user clicked on)
 - `render()`: Renders the scene using the render programs
 - `initFBOs()`
 - `resizeViewPort()`: Resizes the viewport
 - `renderAtomSelection(modelViewMatrix, COR)`: Renders the markers for the selected atoms

<b>molmil.shaderEngine</b>: Handles shader loading & compilation
 - `recompile(renderer)`
 - `initShaders(programs)`

<b>`molmil.setupShader(gl, name, program, src, type)`</b>: Builds a shader

<b>`molmil.FBO(gl, width, height)`</b>
 - `addTexture(textureID, internalFormat, format)`
 - `setup()`
 - `rebindTextures(unbind)`
 - `bindTextureToUniform(textureID, uniformLocation, bindLocation)`
 - `resize(width, height)`
 - `bind()`
 - `unbind()`

<b>`molmil.glCamera()`</b>: Handles camera transformations
 - `reset()`
 - `generateMatrix()`
 - `positionCamera()`
 
<b>`molmil.exportPLY(soup)`</b>: Exports the SOUP to a PLY formatted polgyon file

<b>`molmil.exportSTL(soup)`</b>: Exports the SOUP to a STL formatted polgyon file
 
<b>`molmil.UI(soup)`</b>: Functions for graphical user interface (point-and-click)
  - <b>`init()`</b>
  - <b>`deleteEntry(entry)`</b>
  - <b>`displayEntry(entry, dm))`</b>
  - <b>`colorEntry(entry, cm)`</b>
  - <b>`showColorMenu(ref, entry)`</b>
  - <b>`showDisplayMenu(ref)`</b>
  - <b>`showColorMenuCM(ref)`</b>
  - <b>`showDisplayMenu(ref, entry)`</b>
  - <b>`showContextMenuAtom(x, y, pageX)`</b>
  - <b>`showCM(e, entry)`</b>
  - <b>`showRM(icon)`</b>
  - <b>`showChains(target, payload)`</b>
  - <b>`showResidues(target, payload)`</b>
  - <b>`showLM(icon)`</b>
  - <b>`settings()`</b>
  - <b>`toggleWaters(show)`</b>
  - <b>`toggleHydrogens(show)`</b>
  - <b>`animationPopUp()`</b>
  - <b>`resetRM()`</b>
  - <b>`toggleCLI()`</b>
  - <b>`clear()`</b>
  - <b>`open(name, format, ondone, oncancel, binary)`</b>
  - <b>`openPMEID()`</b>
  - <b>`openID(dbid)`</b>
  - <b>`savePNG()`</b>
  - <b>`videoRenderer()`</b>

<b>`molmil.toggleEntry(obj, dm, rebuildGeometry, soup)`</b>: Enables/disables (=hides) a structure or part of it

<b>`molmil.resetColors(struc, soup)`</b>: Resets colors to default settings

<b>`molmil.fetchFrom(obj, what)`</b>: Fetch all atoms/molecules/chains/structures from `obj`

<b>`molmil.getProteinChains(obj)`</b>

<b>`molmil.setCanvas(soupObject, canvas)`</b>

<b>`molmil.initTexture(src)`</b>

<b>`molmil.handleLoadedTexture(texture)`</b>

<b>`molmil.safeStartViewer(canvas)`</b>

<b>`molmil.animate_molmilViewers()`</b>

<b>`molmil.unproject(dx, dy, dz, mat)`</b>

<b>`molmil.hermiteInterpolate(a1, a2, T1, T2, nop, line, tangents, post2)`</b>

<b>`molmil.octaSphereBuilder(recursionLevel)`</b>: Builds a octahedron based sphere with recursion level `recursionLevel`

<b>`molmil.buildOctaDome(t, side)`</b>

<b>`molmil.isBlackListed()`</b>

<b>`molmil.addEnableMolmilButton(canvas)`</b>

<b>`molmil.createViewer(target, width, height, soupObject, noUI)`</b>: Initializes a Molmil viewer for canvas `target`

<b>`molmil.selectQLV(renderer, QLV, rebuildGeometry)`</b>: Sets the quality level `QLV`

<b>`molmil.interpolateBR(length)`</b>: Generates a list of rgba colors interpolated between blue and red of length `length`

<b>`molmil.resetCOG(canvas, recalc)`</b>: Resets the Center Of Gravity

<b>`molmil.clear(canvas)`</b>: Clears the `canvas`

<b>`molmil.coarseSurface(chain, res, probeR)`</b>: Builds a course surface representation for a `chain`

<b>`molmil.taubinSmoothing(vertices, faces, lambda, mu, iter)`</b>: Applies Taubin smoothing on a mesh

<b>`molmil.surfaceNets2(dims, potentialFunction, bounds)`</b>: Uses Surface Nets to build an iso-surface (based on https://github.com/mikolalysenko/isosurface/blob/master/lib/surfacenets.js)

<b>`molmil.lighterRGB(rgbIn, factor, nR)`</b>

<b>`molmil.redistributeRGB(rgb)`</b>

<b>`molmil.buCheck(assembly_id, displayMode, colorMode, struct, soup)`</b>

<b>`molmil.calcMMDistance(a1, a2, soup)`</b>: Calculates the distance between 2 atoms

<b>`molmil.calcMMAngle(a1, a2, a3, soup)`</b>: Calculates the angle between 3 atoms

<b>`molmil.calcMMTorsion(a1, a2, a3, a4, soup)`</b>: Calculates the torsion between 4 atoms

<b>`molmil.calculateBBTorsions(chain, soup)`</b>: Calculates the phi, psi and omega angles of a chain

<b>`molmil.linkCanvases(canvases)`</b>

<b>`molmil.__webglNotSupported__(canvas)`</b>

<b>`molmil.calcRMSD(atoms1, atoms2, transform)`</b>: Calculates the minimal RMSD between two atom lists

<b>`molmil.EVpowerMethod(v, A, maxIter)`</b>

<b>`molmil.commandLine(canvas)`</b>
 - <b>`buildGUI()`</b>
 - <b>`eval(command)`</b>
 - <b>`runCommand(command)`</b>
 - <b>`bindNullInterface()`</b>
 - <b>`bindPymolInterface()`</b>
 - <b>`commandLines.pyMol()`</b>
   - <b>`tryExecute(env, command)`</b>
   - <b>`selectCommand(env, command)`</b>
   - <b>`colorCommand(env, command)`</b>
   - <b>`colorCommand(env, command)`</b>
   - <b>`showCommand(env, command)`</b>
   - <b>`pymolSelectEngine(expr, soup)`</b>
   - <b>`pyMol.color(clr, atoms, quiet)`</b>
   - <b>`set_color(name, rgba)`</b>
   - <b>`pyMol.show(repr, atoms, quiet)`</b>

<b>`molmil.isBalancedStatement(string)`</b>

<b>`molmil.bindCanvasInputs(canvas)`</b>

<b>`molmil.initVideo(UI)`</b>
 
### Selecting

<b>`molmil.quickSelect(expr)`</b>: pointer to molmil.commandLines.pyMol.pymolSelectEngine

<b>`molmil.getSelectedAtom(n, soup)`</b>
 - `n`: Index of the selected atom to return
 - `soup`: molmil.viewer object associated with the structure
 
<b>`molmil.getAtomFromMolecule(molecule, atomName)`</b>

 
<b>`molmil.setSlab(near, far, soup)`</b>: Hides everything outside the near & far region

<b>`molmil.selectAtoms(atoms, append, soup)`</b>: Selects atoms

<b>`molmil.selectionFocus(soup)`</b>: Focusses on the selected atoms(moves the camera to the selection)

<b>`molmil.selectSequence(seq, soup)`</b>: Selects residues based on sequence `seq`
 
### Other

<b>`molmil.handle_molmilViewer_mouseDown(event)`</b>

<b>`molmil.disableContextMenu(e)`</b>

<b>`molmil.getOffset(evt)`</b>

<b>`molmil.handle_molmilViewer_mouseUp(event)`</b>

<b>`molmil.handle_molmilViewer_mouseMove(event)`</b>

<b>`molmil.handle_molmilViewer_mouseScroll(event)`</b>

<b>`molmil.onDocumentMouseMove(event)`</b>

<b>`molmil.handle_molmilViewer_touchStart(event)`</b>

<b>`molmil.handle_molmilViewer_touchHold()`</b>

<b>`molmil.handle_molmilViewer_touchMove(event)`</b>

<b>`molmil.handle_molmilViewer_touchEnd()`</b>

<b>`molmil.setOnContextMenu(obj, func)`</b>

<b>`molmil.handle_contextMenu_touchStart(event)`</b>

<b>`molmil.handle_contextMenu_touchHold()`</b>

<b>`molmil.handle_contextMenu_touchEnd(event)`</b>