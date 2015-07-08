


**Function Name** : boxcoxtrans

**Details**       : boxcoxtrans('file path',list of columns)

description  Box-Cox Power Transformations from Non-Normal to Normality
details Box-Cox transformation is usually applied in order to achieve modeling assumptions.  As stated earlier techniques such as Simple Linear Regression, Multiple Linear Regression, Logistic Regression and other Classification Techniques like Discriminant Analysis, DT, NN, etc., also requires data to be normally distributed.(E.g.) In ENERGY model building, the usage of ENERGY in any house, district or state will be right-skewed.  Using Box-Cox when the same is transformed into ‘NORMAL’ the assumption is met, at the same time after transformation that particular units will lose its original UNIT OF MEASUREMENT.


**Example**

INPUT : boxcoxtrans('/iris.csv',['Sepal.Length'])

OUTPUT: box-cox transformation of given columns

optimal lembda=0.2
            0
0    7.801137
1    7.801137
2    7.378459
3    7.801137
4    9.046807
5    7.682587

shapiro test=(0.9712131023406982, 0.5335444211959839)


