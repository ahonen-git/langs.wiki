This repository shows how to make a row-major matrix

![](http://yagi.jreap.org/~misumi/github/151218/rm.png)

in a netcdf file by different languages.

They are shown by ncview like below (by applying "Inv P", because ncview displays array upside-down in the vertical direction).

![](http://yagi.jreap.org/~misumi/github/151218/array.png)

Note that **column number** (in this case 4) corresponds to **dimension of X direction**, and **row number** (in this case 3) corresponds to **dimension of Y direction**.

Summary of major and indexing base in each languages are below. Difference of major is matter when output data to a file. When output data to a file, all data are stored one dimensionally.

| Languages     | Major              | Indexing Base |
| ------------- |--------------------| --------------|
| FORTRAN       | Column (left most) | 1             |
| Matlab        | Column (left most) | 1             |
| Python        | Row (right most)   | 0             |
| NCL           | Row (right most)   | 0             |


In FORTRAN and Matlab, reshaping 1D array to 2D matrix yields a column-major matrix 

![](http://yagi.jreap.org/~misumi/github/151218/cm.png)

, and does not correspond to the target matrix. The easy way to avoid it is: first, create a column-major matrix having ncol, nrow

![](http://yagi.jreap.org/~misumi/github/151218/tr0.png)

; then transpose it.

If an array

![](http://yagi.jreap.org/~misumi/github/151218/rm.png)

is stored into a file with mathematical indexing (i,j)=(ncol, nrow), FORTRAN and Matlab store it as expected,

![](http://yagi.jreap.org/~misumi/github/151218/cm-1d.png)

while Python and NCL store it as

![](http://yagi.jreap.org/~misumi/github/151218/rm-1d.png)

In case **Column (left most)** major, dimensions to output should be an order of **nlon (ncol)**, **nlat (nrow)**, .... In **case Row (right most)** major, dimensions should be set as ..., **nlat (nrow)**, **nlon (ncol)**. If the data are correctly saved, the data are shown by netcdf as row (right most) major because netcdf adapts Row major.

![](http://yagi.jreap.org/~misumi/github/151218/rm.png)
![](http://yagi.jreap.org/~misumi/github/151218/cm.png)


To output matlab matrices as they look like, define output variables with the matlab format **(nlon (ncol), nlat (nrow))**, and output variables with **transpose**. We can see them ncveiw with **Inv P**. Ncview shows 1, 1 component at left bottom by default. The Inv P option shows the matrices upside-down, which results in 1, 1 component at left top that we see in matlab and ncdump.