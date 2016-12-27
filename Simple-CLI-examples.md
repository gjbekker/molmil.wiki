#### Select atoms

Select backbone atoms (c, o, n, ca):
```javascript
var bb = molmil.quickSelect("name c+o+n+ca");
````

Select a residue:
```javascript
var res1 = molmil.quickSelect("resi 1");
```

Select a chain:
```javascript
var chainA = molmil.quickSelect("chain A");
```

Select multiple residues:
```javascript
var res1_2 = molmil.quickSelect("resi 1+2");
```

Select a residue range:
```javascript
var res12345 = molmil.quickSelect("resi 1-5");
```

#### Styling and coloring

Color residues (res12345) white (rgba):
```javascript
molmil.colorEntry(res12345,molmil.colorEntry_Custom,[255,0,0,255], true);
```

Style residues (res12345) as ball & stick:
```javascript
molmil.displayEntry(res12345,molmil.displayMode_BallStick,true);
```

#### Pymol-like commands
It is also possible to execute Pymol commands, given the following restrictions:
- the Pymol commands can not be integrated in a webapp (they can only be executed via the command line or embedded into the URL)
- the command must not contain any braces `{``}`
- in case multiple commands are to be issued simultaneously (e.g. when embedded into the URL), split them by using a semi-colon `;`

Select backbone atoms (c, o, n, ca):
```
select bb, name c+o+n+ca
````

Select a residue:
```
select res1, resi 1
```

Select a chain:
```
select chainA, chain A
```

Select multiple residues:
```
select res1_2, resi 1+2
```

Select a residue range:
```
select res12345, resi 1-5
```

Color residues (res12345) white (rgba):
```
color red, res12345
```

Style residues (res12345) as ball & stick:
```
show ball_stick, res12345
```

#### Related pages
https://github.com/gjbekker/molmil/wiki/Molmil-API
