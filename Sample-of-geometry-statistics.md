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

If we analyze by characteristics, [in this link.](https://github.com/enriqueescalante/makedataset/wiki/Z_12-histograms-and-hexplot#univariant-analysis)


Continuing with the analysis, the correlation matrix is presented, where the Person coefficient is calculated for all pairs of characteristics. In this graph we can notice the presence of highly correlated variables.


![](https://github.com/enriqueescalante/makedataset/blob/master/Statistics/correlation_z12.png)

We can see bivariate analysis for each pair of characteristics, [in this link](https://github.com/enriqueescalante/makedataset/wiki/Z_12-histograms-and-hexplot)

## $Z_8$ geometry

Now we will analyze the Z8 geometry, where we will visualize the statistical differences with respect to the Z12 geometry.
|      |   count |   mean |   std |   min |   25% |   50% |   75% |   max |
|:-----|--------:|-------:|------:|------:|------:|------:|------:|------:|
| U1   |  292053 |   6.97 |  1.83 |     1 |     6 |     7 |     8 |    15 |
| N1   |  292053 |  16.26 | 10.85 |     0 |    10 |    14 |    20 |   126 |
| N2   |  292053 |  16.26 | 10.84 |     0 |    10 |    14 |    20 |   126 |
| N111 |  292053 |  42.85 | 18.35 |    22 |    30 |    42 |    52 |   126 |
| N112 |  292053 |  42.78 | 18.27 |    22 |    30 |    42 |    52 |   126 |
| N121 |  292053 |  37.38 | 14.65 |    22 |    26 |    32 |    42 |   126 |
| N122 |  292053 |  37.33 | 14.6  |    22 |    26 |    32 |    42 |   126 |
| N131 |  292053 |  37.27 | 14.52 |    22 |    26 |    32 |    42 |   126 |
| N132 |  292053 |  37.24 | 14.46 |    22 |    26 |    32 |    42 |   126 |
| N211 |  292053 |  37.26 | 14.41 |    22 |    26 |    32 |    42 |   126 |
| N212 |  292053 |  37.21 | 14.37 |    22 |    26 |    32 |    42 |   126 |
| N221 |  292053 |  42.85 | 18.35 |    22 |    30 |    42 |    52 |   126 |
| N222 |  292053 |  42.78 | 18.27 |    22 |    30 |    42 |    52 |   126 |
| N231 |  292053 |  37.38 | 14.65 |    22 |    26 |    32 |    42 |   126 |
| N232 |  292053 |  37.33 | 14.6  |    22 |    26 |    32 |    42 |   126 |
| N311 |  292053 |  37.27 | 14.52 |    22 |    26 |    32 |    42 |   126 |
| N312 |  292053 |  37.24 | 14.46 |    22 |    26 |    32 |    42 |   126 |
| N321 |  292053 |  37.26 | 14.41 |    22 |    26 |    32 |    42 |   126 |
| N322 |  292053 |  37.21 | 14.37 |    22 |    26 |    32 |    42 |   126 |


![](https://github.com/enriqueescalante/makedataset/blob/master/Statistics/count_mean_z8.png)
![](https://github.com/enriqueescalante/makedataset/blob/master/Statistics/count_median_z8.png)
![](https://github.com/enriqueescalante/makedataset/blob/master/Statistics/count_std_z8.png)

The correlation map for $Z_8$ is as follows



![](https://github.com/enriqueescalante/makedataset/blob/master/Statistics/correlation_z8.png)