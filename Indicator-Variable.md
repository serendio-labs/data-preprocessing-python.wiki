

**Function Name**: createiv

**details**      : createiv('file path',list of columns,0,1)

Creates two types of indicator variables.Indicator Variables is a method that is widely used in modeling particularly to handle data that are NOMINAL in nature.  It converts NOMINAL data into a meaningful numerical variables knows as ‘Indicator Variables’ (IV).  The other names for Indicator Variables are also known as Dummy Variables (DV).At times, Indicator Variables (IV) were rarely applied even on NOMINAL data, to convert them into meaningful numerical variables.Indicator Variables (IVs) is widely applied in Regression Techniques, Machine Learning Techniques & Multivariate Techniques such as Cluster Analysis, etc.
INPUT contains the type of dummy variables you want to get like matrix and zero based.
return Indicator Variables Columns


**Example**

INPUT : createiv('/iris.csv',['Sepal.Length'],0,1)

OUTPUT: dummy variable columns of the given type and given columns
    0  1
0   1  0
1   1  0
2   0  1
3   0  1
4   1  0



