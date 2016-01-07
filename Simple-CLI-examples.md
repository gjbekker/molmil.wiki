#### Select atoms

Select backbone atoms (c, o, n, ca):
```javascript
var bb = molmil.quickSelect("name c+o+n+ca");
````

Select residue:
```javascript
var res1 = molmil.quickSelect("resi 1");
```

Select chain:
```javascript
var chainA = molmil.quickSelect("chain A");
```

Select residues:
```javascript
var res1_2 = molmil.quickSelect("resi 1+2");
```

Select residue range:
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

#### Related pages
https://github.com/gjbekker/molmil/wiki/Molmil-API


