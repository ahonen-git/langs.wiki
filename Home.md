This repository shows how to make an example array in a netcdf file by different languages.

The obtained results are the same, they are seen by ncview like below (applying "Bi-lin" and "Inv P").

![](http://yagi.jreap.org/~misumi/github/151218/array.png)

These codes make a 3x4 matrix.

| Languages     | Major              | Indexing Base |
| ------------- |--------------------| --------------|
| FORTRAN       | Column (left most) | 1             |
| Matlab        | Column (left most) | 1             |
| Python        | Row (right most)   | 0             |
| NCL           | Row (right most)   | 0             |