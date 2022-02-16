Open _Cite_reduced.net_

```
8. C:\Users\Admin\Desktop\Rabota\QSNA\bibliodata\Cite_reduced.net (70573)
==============================================================================
Number of vertices (n): 70573
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                302978              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00006083
Density2 [no loops allowed] = 0.00006083
Average Degree = 8.58622986
```

## Strong components

In order to check the cycles, we look to the strong components min 2

Network - Create Partition - Components - Strong [2]

We have 4 components

```
10. Strong Components of N8 [>=2] (70573, comp.=4)
==============================================================================
Dimension: 70573
The lowest value:  0
The highest value: 4

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     70564   99.9872     70564   99.9872 ARNOLD_E(2014)16:710
         1         2    0.0028     70566   99.9901 CELLA_D(2007)45:S3
         2         3    0.0043     70569   99.9943 NOACK_A(2015)40:185
         3         2    0.0028     70571   99.9972 LADITKA_J(2009)49:gnp085
         4         2    0.0028     70573  100.0000 HILL_B(2020)9:16384
 ----------------------------------------------------------------
       Sum     70573  100.0000
```
Extract subnetwork more than 1

We have network of 9 nodes
```
9. Extracting N8 according to C10 [1-*] (9)
==============================================================================
Number of vertices (n): 9
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                    10              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.12345679
Density2 [no loops allowed] = 0.13888889
Average Degree = 2.22222222
```
Visualize the network and check the papers

In our case, those papers are published in the same issue of journal and they cite each other

## Preprint transformation

Come back to _Cite_reduced.net_

Network - Acyclic Network - Transform - Preprint Transformation

```
10. Preprint Transformation of N8 (70582)
==============================================================================
Number of vertices (n): 70582
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                302989              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00006082
Density2 [no loops allowed] = 0.00006082
Average Degree = 8.58544671
```




