### object types
molmil.atomObject
molmil.molObject 
molmil.chainObject
molmil.entryObject 
molmil.polygonObject

### settings

Settable via molmil.settings_default.<br />
Default value for important settings:
 - src --> source location for molmil
 - pdb_url --> URL for mmjson files (PDB)
 - comp_url --> URL for mmjson files (chem_comp)
 - promodeE_check_url --> URL for promode entry status
 - promodeE_base_structure_url --> URL for promode base structures (pdb)
 - promodeE_mode_vectors_url --> URL for promode modes (polygon-XML)
 - promodeE_animation_url --> URL for promode animation (pdb)
 - molmil_video_url --> URL for molmil mp4 service

### io
molmil.loadFile(loc, format, cb, async, soup);
- loc = url
- format = one of /formats/
- cb = callback (soup, struc)
- async = true/false
- soup = main data object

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
- mdl
- mol2
- gromacs-trr
- gromacs-xtc
- psygene-traj


molmil.loadPDB(pdbid, cb, async, soup)
- pdbid = PDB id
- cb = callback (soup, struc)
- async = true/false
- soup = main data object

molmil.loadCC(comp_id, cb, async, soup)
- comp_id = chem_comp id
- cb = callback (soup, struc)
- async = true/false
- soup = main data object

### styling
molmil.displayEntry = function (obj, dm, rebuildGeometry, soup)
- obj = one of /object types/
- dm = one of /dm/
- rebuildGeometry = true / false (whether or not to rebuild the geometry after the style has been set)
- soup = main data object

<b>dm</b>
- molmil.displayMode_None
- molmil.displayMode_Default
- molmil.displayMode_Spacefill
- molmil.displayMode_Spacefill_SC
- molmil.displayMode_BallStick
- molmil.displayMode_BallStick_SC
- molmil.displayMode_Stick
- molmil.displayMode_Stick_SC
- molmil.displayMode_Wireframe
- molmil.displayMode_Wireframe_SC
- molmil.displayMode_CaTrace
- molmil.displayMode_Tube
- molmil.displayMode_Cartoon
- molmil.displayMode_ChainSurfaceCG


molmil.colorEntry = function (obj, cm, setting, rebuildGeometry, soup)
- obj = one of /object types/
- cm = one of /cm/
- setting = rgba value in case cm = molmil.molmil.colorEntry_Custom
- rebuildGeometry = true / false (whether or not to rebuild the geometry after the style has been set)
- soup = main data object

<b>cm</b>
- molmil.colorEntry_Default
- molmil.colorEntry_Structure
- molmil.colorEntry_CPK
- molmil.colorEntry_Group
- molmil.colorEntry_Chain
- molmil.colorEntry_Custom
- molmil.colorEntry_ChainAlt
- molmil.molmil.colorEntry_Custom


molmil.toggleBU = function(assembly_id, displayMode, colorMode, struct, soup)
- assyembly_id = PDBx assembly id
- displayMode = one of [1, 2, 3, 4, 5]
- colorMode = one of [1, 2, 3, 4, [r, g, b, a]]
- struct = struct object to apply to (optional, defaults to first structure in soup)
- soup = main data object  (optional in command-line mode)

<b>displayModes:</b>
 - 1 --> backbone (wireframe)
 - 2 --> ca (wireframe)
 - 3 --> tube
 - 4 --> cartoon
 - 5 --> coarse grained surface (maybe in the future also add highres surface?) <-- now implement this one...
colorModes:
 - 1 --> cpk (only for displayModes 1/2)
 - 2 --> asym chain
 - 3 --> chain
 - 4 --> structure
 - list --> custom list of colors

### general

molmil.createViewer = function(canvas)
- canvas = target canvas

### selecting

molmil.quickSelect(expr)
- expr = pymol select expression (returns list of atoms)

