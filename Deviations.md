


**Function Name**: mydeviate

**Details**      : mydeviate('file path',list of columns,0,1,0)

This functions addresses Deviation, MAD & MSD.
Three numeric parameters Parameter 1: It is a column of a Data Frame,Parameter 2: If the second parameter = 1, it then displays DEVIATIONS for each observation,Parameter 3: If the third parameter = 1, it then displays column required to compute MAD,Parameter 4: If the fourth parameter = 1, it then displays column required to compute MSD
return Displays the computed columns

**Example**

INPUT :mydeviate('/iris.csv',['Sepal.Length'],0,1,0)

OUTPUT:deviations of given columns

     Sepal.Length
0        0.552544
1        0.889878
2        1.307211
3        1.545878
4        0.711211
5        0.196544


