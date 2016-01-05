#### Molmil Polygon Binary Format

The MPBF format was designed to efficiently pack polygon data, as well as quickly load it into WebGL based applications. In the implementation of Molmil, the vertices and indices can be directly loaded into the GPU memory without requiring any data conversion.

#### Format
Metadata:
<table>
  <tr><td>int32</td><td>format type (3: triangle mode) `FT`</td></tr>
  <tr><td>int32</td><td>number of vertices `NOV`</td></tr>
  <tr><td>int32</td><td>number of primitives `NOP`</td></tr>
  <tr><td>int32</td><td>number of characters for the text string `NOC`</td></tr>
  <tr><td>char8</td><td>`NOC` characters (name/custom content) ***</td></tr>
</table>
Polygon data:
<table>
  <tr><td>float32-array</td><td>NOV*7 for `FT` triangle mode (x, y, z, nx, ny, nz, rgba)</td></tr>
  <tr><td>int32-array</td><td>NOP*3 for `FT` triangle mode</td></tr>
</table>

This block of metadata and polygon data can be repeated indefinitely, enabling multiple meshes to be stored.

***) Note that due to the implementation of the ArrayBuffer, the start of the polygon data must be a multiple of 4 bytes (32 bits). In case `NOC` is not a multiple of 4, Molmil will assume implicit padding and will align the offset properly (so padding should be added to the file).
