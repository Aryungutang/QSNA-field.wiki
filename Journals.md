## Two-mode network WJ
```
==============================================================================
Info on 2-Mode Network 1. C:\Users\Admin\Desktop\Rabota\QSNA\bibliodata\WJ.net [2-Mode] (776161)
==============================================================================
Number of vertices (n): 776161
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                731258              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines               2320              0
----------------------------------------------------------

2-Mode Network: Rows=728638, Cols=47523
Density [2-Mode] = 0.00002112
Average Degree = 1.88429462
```
Multiple lines to single lines

```
==============================================================================
Info on 2-Mode Network 2. Simplification (Single Line) of N1 (776161)
==============================================================================
Number of vertices (n): 776161
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                728938              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=728638, Cols=47523
Density [2-Mode] = 0.00002105
Average Degree = 1.87831648
```
Rows=728638, Cols=47523

Works - 728638 and Journals - 47523

Make constant partition (47523), constsnt 1

Open DC.clu

Partitions - Fuse partitions (1-DC.clu, 2-constant partition)

```
3. Fusion of C2 and C1 (776161)
==============================================================================
Dimension: 776161
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    706815   91.0655    706815   91.0655 ARNOLD_E(2014)16:710
         1     21823    2.8117    728638   93.8772 CAMPBELL_C(2013)25:S114
         2     47523    6.1228    776161  100.0000 *****
 ----------------------------------------------------------------
       Sum    776161  100.0000
```
0 - cited only works
1 - hits
2 - journals

Extract subnetwork (1-*)
```
4. Extracting from C3 vertices determined by C3 [1-*] (69346)
==============================================================================
Dimension: 69346
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1     21823   31.4697     21823   31.4697 CAMPBELL_C(2013)25:S114
         2     47523   68.5303     69346  100.0000 *****
 ----------------------------------------------------------------
       Sum     69346  100.0000


==============================================================================
Info on 2-Mode Network 3. Extracting N2 according to C3 [1-*] (69346)
==============================================================================
Number of vertices (n): 69346
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 22123              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=21823, Cols=47523
Density [2-Mode] = 0.00002133
Average Degree = 0.63804690
```
Network - 2-mode network - partition into 2 modes
```
5. 2-Mode partition of N3 (69346)
==============================================================================
Dimension: 69346
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1     21823   31.4697     21823   31.4697 CAMPBELL_C(2013)25:S114
         2     47523   68.5303     69346  100.0000 *****
 ----------------------------------------------------------------
       Sum     69346  100.0000
```
Binarize Partition (1)
```
6. Binarized C5 [1] (69346)
==============================================================================
Dimension: 69346
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     47523   68.5303     47523   68.5303 *****
         1     21823   31.4697     69346  100.0000 CAMPBELL_C(2013)25:S114
 ----------------------------------------------------------------
       Sum     69346  100.0000
```
Input degree partition
0 cluster we don't need
```
7. Input Degree Partition of N3 (69346)
==============================================================================
Dimension: 69346
The lowest value:     0
The highest value: 1240

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     63874   92.1091     63874   92.1091 CAMPBELL_C(2013)25:S114
         1      2577    3.7161     66451   95.8253 ETHICS SOC WELF
         2      1010    1.4565     67461   97.2817 CURR HIV-AIDS REP
         3       516    0.7441     67977   98.0258 INT MIGR REV
         4       338    0.4874     68315   98.5133 QUAL RES PSYCHOL
         5       234    0.3374     68549   98.8507 INT J AGING HUM DEV
         6       138    0.1990     68687   99.0497 INT J URBAN REGIONAL
         7       104    0.1500     68791   99.1997 J SEX RES
         8        87    0.1255     68878   99.3251 HEALTH EDUC RES
         9        63    0.0908     68941   99.4160 SOC FORCES
        10        51    0.0735     68992   99.4895 J URBAN HEALTH
        11        47    0.0678     69039   99.5573 ANN AM ACAD POLIT SS
        12        35    0.0505     69074   99.6078 J ASSOC NURSE AIDS C
        13        29    0.0418     69103   99.6496 SOC NATUR RESOUR
        14        23    0.0332     69126   99.6828 PATIENT EDUC COUNS
        15        21    0.0303     69147   99.7130 SOCIOLOGY
        16        31    0.0447     69178   99.7577 AIDS PATIENT CARE ST
        17        22    0.0317     69200   99.7895 AM J PUBLIC HEALTH
        18        14    0.0202     69214   99.8097 AM J COMMUN PSYCHOL
        19        10    0.0144     69224   99.8241 AM BEHAV SCI
        20         5    0.0072     69229   99.8313 HEALTH TECHNOL ASSES
        21         9    0.0130     69238   99.8443 INT J SOC RES METHOD
        22         6    0.0087     69244   99.8529 HEALTH PROMOT INT
        23         7    0.0101     69251   99.8630 SOCIOL HEALTH ILL
        24         5    0.0072     69256   99.8702 DRUG ALCOHOL DEPEN
        25         7    0.0101     69263   99.8803 WORLD DEV
        26         3    0.0043     69266   99.8846 L N INST COMP SCI SO
        27         3    0.0043     69269   99.8890 ENERGY RES SOC SCI
        28         2    0.0029     69271   99.8918 DRUG-EDUC PREV POLIC
        29         2    0.0029     69273   99.8947 GLOB PUBLIC HEALTH
        30         4    0.0058     69277   99.9005 MIDWIFERY
        31         4    0.0058     69281   99.9063 GERONTOLOGIST
        32         5    0.0072     69286   99.9135 SUBST USE MISUSE
        33         5    0.0072     69291   99.9207 AIDS BEHAV
        34         5    0.0072     69296   99.9279 CYBERPSYCH BEH SOC N
        35         2    0.0029     69298   99.9308 FRONT PUBLIC HEALTH
        36         2    0.0029     69300   99.9337 CULT HEALTH SEX
        37         1    0.0014     69301   99.9351 JMIR MHEALTH UHEALTH
        39         1    0.0014     69302   99.9366 INT J EQUITY HEALTH
        40         3    0.0043     69305   99.9409 SOC NETWORKS
        41         1    0.0014     69306   99.9423 INFORM COMMUN SOC
        42         2    0.0029     69308   99.9452 AGEING SOC
        43         1    0.0014     69309   99.9466 IOP C SER EARTH ENV
        44         3    0.0043     69312   99.9510 AIDS CARE
        45         2    0.0029     69314   99.9539 HEALTH EXPECT
        46         3    0.0043     69317   99.9582 QUAL REP
        47         1    0.0014     69318   99.9596 IMPLEMENT SCI
        48         1    0.0014     69319   99.9611 J BUS RES
        49         2    0.0029     69321   99.9639 JMIR RES PROTOC
        52         1    0.0014     69322   99.9654 TECHNOL FORECAST SOC
        53         1    0.0014     69323   99.9668 J ADV NURS
        55         1    0.0014     69324   99.9683 TRIALS
        56         1    0.0014     69325   99.9697 CIENC SAUDE COLETIVA
        57         2    0.0029     69327   99.9726 J CLEAN PROD
        58         1    0.0014     69328   99.9740 CHILD YOUTH SERV REV
        59         1    0.0014     69329   99.9755 FRONT PSYCHOL
        68         2    0.0029     69331   99.9784 INT J DRUG POLICY
        70         1    0.0014     69332   99.9798 J CLIN NURS
        81         1    0.0014     69333   99.9813 COMPUT HUM BEHAV
        88         1    0.0014     69334   99.9827 LECT NOTES COMPUT SC
        91         1    0.0014     69335   99.9841 PROCD SOC BEHV
       107         1    0.0014     69336   99.9856 QUAL HEALTH RES
       116         1    0.0014     69337   99.9870 HEALTH SOC CARE COMM
       146         1    0.0014     69338   99.9885 INT J ENV RES PUB HE
       148         1    0.0014     69339   99.9899 J MED INTERNET RES
       151         1    0.0014     69340   99.9913 BMC HEALTH SERV RES
       189         1    0.0014     69341   99.9928 SUSTAINABILITY-BASEL
       194         1    0.0014     69342   99.9942 SOC SCI MED
       211         1    0.0014     69343   99.9957 BMC PUBLIC HEALTH
       245         1    0.0014     69344   99.9971 BMJ OPEN
       256         1    0.0014     69345   99.9986 PLOS ONE
      1240         1    0.0014     69346  100.0000 *****
 ----------------------------------------------------------------
       Sum     69346  100.0000
```
Binarized partition[1-*]
```
8. Binarized C7 [1-*] (69346)
==============================================================================
Dimension: 69346
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     63874   92.1091     63874   92.1091 CAMPBELL_C(2013)25:S114
         1      5472    7.8909     69346  100.0000 *****
 ----------------------------------------------------------------
       Sum     69346  100.0000
```
(1)Binarized (two steps ago) and (2)this binarized partitions

Partitions - Max of 2 partitions

```
9. Max of C6 and C8 (69346)
==============================================================================
Dimension: 69346
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     42051   60.6394     42051   60.6394 NEW ENGL J MED
         1     27295   39.3606     69346  100.0000 CAMPBELL_C(2013)25:S114
 ----------------------------------------------------------------
       Sum     69346  100.0000
```
Extract subnetwork [1-*]

```
Info on 2-Mode Network 4. Extracting N3 according to C9 [1-*] (27295)
==============================================================================
Number of vertices (n): 27295
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 22123              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=21823, Cols=5472
Density [2-Mode] = 0.00018526
Average Degree = 1.62102949
```
Save network _WJ_reduced.net_



