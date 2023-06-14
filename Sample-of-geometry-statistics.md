# Statistical analysis 

One of the most important challenges in the dimensional reduction of the parameters describing an orbifold is the matching of the statistics of the characteristics (cardinalities) representing each group of space corresponding to each orbifold.

In this section, we present a statistical review of the differences between the cardinality distributions for two particular geometries, $Z_{8}$-I_1_1 and $Z_{12}$-I_1_1.

## $Z_{12}$ geometry

We present the analysis of the five numbers for all features 

|      |   count |   mean |   std |   min |   25% |   50% |   75% |   max |
|:-----|--------:|-------:|------:|------:|------:|------:|------:|------:|
| U1   |  300000 |   8.9  |  1.48 |     1 |     8 |     9 |    10 |    15 |
| N1   |  300000 |   9    |  6.7  |     0 |     4 |     8 |    12 |   126 |
| N2   |  300000 |   9.01 |  6.73 |     0 |     4 |     8 |    12 |   126 |
| N111 |  300000 |  23.3  | 12.11 |     6 |    14 |    20 |    28 |   126 |
| N112 |  300000 |  23.33 | 12.18 |     6 |    14 |    20 |    28 |   126 |
| N121 |  300000 |   7.4  |  6.18 |     0 |     4 |     6 |    10 |   126 |
| N122 |  300000 |   7.41 |  6.19 |     0 |     4 |     6 |    10 |   126 |
| N131 |  300000 |   8.74 |  6.6  |     0 |     4 |     8 |    12 |   126 |
| N132 |  300000 |   8.74 |  6.62 |     0 |     4 |     8 |    12 |   126 |
| N211 |  300000 |  23.3  | 12.11 |     6 |    14 |    20 |    28 |   126 |
| N212 |  300000 |  23.33 | 12.18 |     6 |    14 |    20 |    28 |   126 |
| N221 |  300000 |   9.04 |  6.84 |     0 |     4 |     8 |    12 |   126 |
| N222 |  300000 |   9.04 |  6.87 |     0 |     4 |     8 |    12 |   126 |
| N231 |  300000 |   9.89 |  7.16 |     0 |     6 |     8 |    12 |   128 |
| N232 |  300000 |   9.9  |  7.17 |     0 |     6 |     8 |    12 |   128 |
| N311 |  300000 |   7.92 |  6.09 |     0 |     4 |     6 |    10 |   126 |
| N312 |  300000 |   7.93 |  6.12 |     0 |     4 |     6 |    10 |   126 |
| N321 |  300000 |  18.89 | 11.05 |     0 |    12 |    16 |    22 |   128 |
| N322 |  300000 |  18.9  | 11.07 |     0 |    12 |    16 |    22 |   128 |


![](https://github.com/enriqueescalante/makedataset/blob/master/Statistics/count_mean_z12.png)
![](https://github.com/enriqueescalante/makedataset/blob/master/Statistics/count_median_z12.png)
![](https://github.com/enriqueescalante/makedataset/blob/master/Statistics/count_std_z12.png)



If we analyze by characteristics

![](https://github.com/enriqueescalante/makedataset/blob/master/Statistics/count_mean_feature_z12.png)
![](https://github.com/enriqueescalante/makedataset/blob/master/Statistics/count_median_feature_z12.png)


Continuing with the analysis, the correlation matrix is presented, where the Person coefficient is calculated for all pairs of characteristics. In this graph we can notice the presence of highly correlated variables.


![](https://github.com/enriqueescalante/makedataset/blob/master/Statistics/correlation_z12.png)


|      |    |    |    |
|:-----|--------:|------:|------:|
|![](https://github.com/enriqueescalante/makedataset/blob/master/Statistics/joinplot_z12818.png)|![](https://github.com/enriqueescalante/makedataset/blob/master/Statistics/joinplot_z1289.png) |![](https://github.com/enriqueescalante/makedataset/blob/master/Statistics/joinplot_z12910.png) |![](https://github.com/enriqueescalante/makedataset/blob/master/Statistics/joinplot_z12911.png)|



## $Z_8$ geometry

Now we will analyze the Z8 geometry, where we will visualize the statistical differences with respect to the Z12 geometry.


