



**Function Name**: proptrans

**Details**      : proptrans('file path',list of columns)

Freeman Tukey Arcsin Transformation For Proportions
This technique is widely used to Stabilize Variance during model building.The proportion should be arrived from a COUNT data only.It should not be applied under scenarios like where the Proportion is arrived from Continuous Data. Should not be applied for Profit Margins.
return Returns transformed column vector as numpy array 


**Example**

INPUT : proptrans('/iris.csv',['Sepal.Length'])

OUTPUT: proportion data transformation of given columns as numpy array

[[ 0.        ]
 [ 0.        ]
 [ 1.57079633]
 [ 1.57079633]
 [ 0.        ]
 [ 1.57079633]]

