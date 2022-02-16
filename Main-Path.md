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
Save network _Cite_red_preprint.net_

## Search path count

Network - Acyclic Network - Create Weighted Network + Vector - Traversal Weights - Search Path Count (SPC) 

```
1. Citation weights SPC [flow] of N10 (70582)
==============================================================================
Number of vertices (n): 70582
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1         302989              0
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
Line values [10]
```
11. Citation weights SPC [flow] of N10 (70582)
==============================================================================
Lowest value of line:               0.00000057
Highest value of line:              0.13353576

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.0000]            0      0.0000            0    0.0000
 (                0.0000 ...                0.0148]       302954     99.9884       302954   99.9884
 (                0.0148 ...                0.0297]           21      0.0069       302975   99.9954
 (                0.0297 ...                0.0445]            8      0.0026       302983   99.9980
 (                0.0445 ...                0.0594]            2      0.0007       302985   99.9987
 (                0.0594 ...                0.0742]            2      0.0007       302987   99.9993
 (                0.0742 ...                0.0890]            0      0.0000       302987   99.9993
 (                0.0890 ...                0.1039]            0      0.0000       302987   99.9993
 (                0.1039 ...                0.1187]            0      0.0000       302987   99.9993
 (                0.1187 ...                0.1335]            2      0.0007       302989  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                   302989    100.0000
```
## Main Path

Network - Acyclic Network - Create (Sub)network - Main Path - Global Search - Standard

```
12. Standard Global Main Path of N11 (50)
==============================================================================
Number of vertices (n): 50
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1             49              0
----------------------------------------------------------
Total number of lines                    49              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.01960000
Density2 [no loops allowed] = 0.02000000
Average Degree = 1.96000000
```

### Visualisation of Main Path

Macro - Play - LAYERS2.MCR 

Draw - Network + First Partition

## Key Routes

Back to _11. Citation weights SPC [flow] of N10 (70582)_

Network - Acyclic Network - Create (Sub)network - Main Path - Global Search - Key Routes [1-30]

```
17. Key-Route Global Main Path [1-30] of N11 (153)
==============================================================================
Number of vertices (n): 153
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1            164              0
----------------------------------------------------------
Total number of lines                   164              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00700585
Density2 [no loops allowed] = 0.00705194
Average Degree = 2.14379085
```

### Visualisation of Key Routes

Macro - Play - LAYERS2.MCR 

Draw - Network + First Partition







