This repository shows how to make a row-major matrix

![](http://yagi.jreap.org/~misumi/github/151218/rm.png)

in netcdf format by different languages.

The obtained netcdf files are shown by ncview like below (by applying "Inv P", because ncview displays array upside-down in the vertical direction).

![](http://yagi.jreap.org/~misumi/github/151218/array.png)

Summary of major and indexing base in each languages are below.

| Languages     | Major              | Indexing Base |
| ------------- |--------------------| --------------|
| FORTRAN       | Column (left most) | 1             |
| Matlab        | Column (left most) | 1             |
| Python        | Row (right most)   | 0             |
| NCL           | Row (right most)   | 0             |

In FORTRAN and Matlab, reshaping 1D array to 2D matrix yields a column-major matrix 

![](http://yagi.jreap.org/~misumi/github/151218/cm.png)

, and does not being the target matrix. An easy way to avoid this is: first, create a column-major matrix by reshaping having (ncol, nrow) dimensions

![](http://yagi.jreap.org/~misumi/github/151218/tr0.png)

; then transpose it.

When write this matrix into a netcdf file (row-major format), write it with **(ncol, nrow)** order as FORTRAN and Matlab change leftmost subscript rapidly.

In python and ncl, reshaping 1D array to 2D matrix yields the target matrix, as they are row-major languages. When write this matrix with netcdf format, write it with **(nrow, ncol)** order. Python and ncl change index in the right side faster; thue it results in row-major matrix.


Note that **column number** (in this case 4) corresponds to **dimension of X direction**, and **row number** (in this case 3) corresponds to **dimension of Y direction**.