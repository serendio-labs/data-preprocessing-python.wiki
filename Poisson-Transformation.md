


**Function Name** : poitrans

**Details**      : poitrans('file path',list of columns)

Freeman Tukey Variance Stabilization transformation for POISSON DISTRIBUTION DATA
details This technique widely used to Stabilize Variance during model building.if the COUNT data follows Poisson Distribution, this transformation is then applied.
return Returns transformed column vector

**Example**

INPUT :poitrans('/iris.csv',['Sepal.Length'])

OUTPUT:poisson data transformation of given columns as numpy array

 [[10.51187112]
 [ 10.51187112]
 [  9.66950524]
 [ 10.51187112]
 [ 13.24762786]
 [ 10.27129045]]



