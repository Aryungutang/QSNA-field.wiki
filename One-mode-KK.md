## Open WK_reduced.net
```
Info on 2-Mode Network 6. C:\Users\Admin\Desktop\Rabota\QSNA\bibliodata\WK_reduced.net [2-Mode] (42033)
==============================================================================
Number of vertices (n): 42033
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                428459              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                 64              0
----------------------------------------------------------

2-Mode Network: Rows=21823, Cols=20210
Density [2-Mode] = 0.00097147
Average Degree = 20.38679133
```
Multiple lines to single line

WK
```
Info on 2-Mode Network 7. Simplification (Single Line) of N6 (42033)
==============================================================================
Number of vertices (n): 42033
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                428395              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=21823, Cols=20210
Density [2-Mode] = 0.00097132
Average Degree = 20.38374610
```
Network - 2-mode network - Transpose 2-mode

KW
```
Info on 2-Mode Network 8. Transpose of N7 [2-Mode] (42033)
==============================================================================
Number of vertices (n): 42033
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                428395              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=20210, Cols=21823
Density [2-Mode] = 0.00097132
Average Degree = 20.38374610
```
KW + WK 

Networks - Multiply networks 
```
9. Multiplying N8 * N7 [1-Mode] (20210)
==============================================================================
Number of vertices (n): 20210
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1        2275127              0
Number of lines with value#1         986505              0
----------------------------------------------------------
Total number of lines               3261632              0
----------------------------------------------------------
Number of loops                       20210              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.00798550
Average Degree = 322.77407224
```
Remove loops
```
10. Deleted loops in N9 (20210)
==============================================================================
Number of vertices (n): 20210
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1        2265160              0
Number of lines with value#1         976262              0
----------------------------------------------------------
Total number of lines               3241422              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00793602
Density2 [no loops allowed] = 0.00793642
Average Degree = 320.77407224
```
Save _KK.net_

## Normalized network

If some works have many keywords, some have less, we should normalize network

Open WK_reduced.net
```
Info on 2-Mode Network 12. C:\Users\Admin\Desktop\Rabota\QSNA\bibliodata\WK_reduced.net [2-Mode] (42033)
==============================================================================
Number of vertices (n): 42033
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                428459              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                 64              0
----------------------------------------------------------

2-Mode Network: Rows=21823, Cols=20210
Density [2-Mode] = 0.00097147
Average Degree = 20.38679133
```
21823 - hits
20210 - key words

Play macro norm2.mcr (21823)

```
Info on 2-Mode Network 13. Normalized network N (42033)
==============================================================================
Number of vertices (n): 42033
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1         428459              0
----------------------------------------------------------
Total number of lines                428459              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                 64              0
----------------------------------------------------------

2-Mode Network: Rows=21823, Cols=20210
Density [2-Mode] = 0.00097147
Average Degree = 20.38679133
```
Transpose 2-mode network and multiply 
```
15. Multiplying N14 * N13 [1-Mode] (20210)
==============================================================================
Number of vertices (n): 20210
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1        3261632              0
----------------------------------------------------------
Total number of lines               3261632              0
----------------------------------------------------------
Number of loops                       20210              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.00798550
Average Degree = 322.77407224
```
Save as _KK_norm.net_


