## Network preparation

Open _Cite.net_

It is directed and has 728638 nodes and 1053721 arcs

We see 43 loops and 6334 multiple lines

```
1. C:\Users\Admin\Desktop\Rabota\QSNA\bibliodata\Cite.net (728638)
==============================================================================
Number of vertices (n): 728638
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines               1053721              0
----------------------------------------------------------
Number of loops                          43              0
Number of multiple lines               6334              0
----------------------------------------------------------

Density [loops allowed] = 0.00000198
Average Degree = 2.89230317
```
Removed loops and set multiple lines to single line

```
4. Simplification (Single Line) of N2 (728638)
==============================================================================
Number of vertices (n): 728638
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines               1047346              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00000197
Density2 [no loops allowed] = 0.00000197
Average Degree = 2.87480477
```
Open _DC.clu_
* 706815 - cited only   
* 21823 - hits
 
```
1. C:\Users\Admin\Desktop\Rabota\QSNA\bibliodata\DC.clu (728638)
==============================================================================
Dimension: 728638
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    706815   97.0050    706815   97.0050 ARNOLD_E(2014)16:710
         1     21823    2.9950    728638  100.0000 CAMPBELL_C(2013)25:S114
 ----------------------------------------------------------------
       Sum    728638  100.0000
```
Most cited works - top 100

No title captured works and anonymous 

```
1. Input Degree of N4 (728638)
==============================================================================
Dimension: 728638
The lowest value:                         0.0000
The highest value:                     2569.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1       106                   2569.0000   [No title captured]
         2         3                   1448.0000   BRAUN_V(2006)3:77
         3       298                    743.0000   GRANOVET_M(1973)78:1360
         4       484                    718.0000   MILES_M(1994):
         5       152                    660.0000   GLASER_B(1967)12:27
         6      1655                    554.0000   WASSERMA_S(1994):
         7       286                    481.0000   COLEMAN_J(1988)94:S95
         8      3314                    469.0000   PATTON_M(2015)4TH ED.:
         9      3196                    444.0000   STRAUSS_A(1998)2ND:
        10       476                    422.0000   LINCOLN_Y(1985):
        11      9076                    421.0000   STRAUSS_A(1990):
        12       830                    417.0000   HSIEH_H(2005)15:1277
        13       517                    391.0000   CHARMAZ_K(2006):
        14       751                    390.0000   PUTNAM_R(2000):0
        15       676                    371.0000   TONG_A(2007)19:349
        16         2                    353.0000   BOURDIEU_P(1986):241
        17      1740                    346.0000   GRANOVET_M(1985)91:481
        18      1114                    336.0000   BOYD_D(2007)13:210
        19       511                    326.0000   BORGATTI_S(2002):
        20      1055                    317.0000   BURT_R(1992):
        21     18218                    310.0000   EISENHAR_K(1989)14:532
        22       982                    307.0000   [ANONYMO(2015):
        23     23755                    298.0000   [ANONYMO(2016):
        24     12814                    293.0000   [ANONYMO(2017):
        25      7789                    285.0000   [ANONYMO(2014):
        26      1344                    275.0000   [ANONYMO(2018):
        27       750                    266.0000   PORTES_A(1998)24:1
        28      5908                    254.0000   FREEMAN_L(1979)1:215
        29      1469                    254.0000   [ANONYMO(2011):
        30       738                    246.0000   MCPHERSO_M(2001)27:415
        31      1343                    245.0000   [ANONYMO(2013):
        32      5165                    242.0000   [ANONYMO(2012):
        33       159                    236.0000   KAPLAN_A(2010)53:59
        34      1970                    229.0000   NAHAPIET_J(1998)23:242
        35      1472                    220.0000   [ANONYMO(2019):
        36       211                    219.0000   PATTON_M(1990)2ND ED.:
        37      1567                    215.0000   CORBIN_J(2008):9781452230153
        38       585                    207.0000   GUEST_G(2006)18:59
        39      2047                    202.0000   GRANEHEI_U(2004)24:105
        40      1628                    201.0000   LAVE_J(1991):
        41       722                    197.0000   COLEMAN_J(1990):
        42     16254                    195.0000   ROGERS_E(1962):
        43       139                    193.0000   YIN_R(2017):
        44      1200                    191.0000   ELO_S(2008)62:107
        45       960                    188.0000   PUTNAM_R(1993):
        46     20371                    185.0000   YIN_R(2003):
        47      7001                    183.0000   UZZI_B(1997)42:35
        48      3387                    183.0000   [ANONYMO(2010):
        49      1373                    183.0000   WENGER_E(1998):
        50      6952                    180.0000   ADLER_P(2002)27:17
        51        20                    180.0000   LIN_N(2001):
        52      3996                    177.0000   GOFFMAN_E(1959):
        53      4529                    175.0000   SANDELOW_M(2000)23:334
        54      1926                    172.0000   ELLISON_N(2007)12:1143
        55      1601                    172.0000   BOYATZIS_R(1998):
        56       553                    170.0000   SCOTT_J(2000):
        57      1470                    165.0000   [ANONYMO(2020):
        58      5174                    164.0000   CRESWELL_J(2009)3RD:
        59      2097                    164.0000   CRESWELL_J(1998):
        60       198                    161.0000   GRANOVET_M(1982):105
        61       330                    159.0000   PUTNAM_R(1995)0006:
        62      7623                    155.0000   WATTS_D(1998)393:440
        63      3954                    152.0000   HANNEMAN_R(2005):
        64      6094                    147.0000   EISENHAR_K(2007)50:25
        65      2268                    145.0000   LATOUR_B(2005):
        66      1064                    145.0000   GOFFMAN_E(1963):
        67      2344                    142.0000   MILES_M(2014):
        68      4984                    134.0000   YIN_R(1994):
        69      2419                    134.0000   BARABASI_A(1999)286:509
        70     12518                    130.0000   ATTRIDE-_J(2001)1:385
        71      3002                    129.0000   CRESWELL_J(2017):
        72     19742                    129.0000   [ANONYMO(2008):
        73      2013                    128.0000   BOURDIEU_P(1984):
        74       571                    128.0000   BERKMAN_L(2000)51:843
        75      7179                    127.0000   AJZEN_I(1991)50:179
        76       493                    126.0000   POTH(2017):
        77      3935                    126.0000   BORGATTI_S(2009)323:892
        78      3224                    126.0000   [ANONYMO(2009):
        79      1403                    126.0000   CRESWELL_J(2017)3RD:
        80      8372                    126.0000   WORLD_H(2015):
        81      2696                    124.0000   COHEN_S(1985)98:310
        82      1289                    123.0000   CRESWELL_J(2016):
        83      1530                    121.0000   RITCHIE_J(1994):173
        84      5204                    118.0000   SALDANA_J(2012):
        85       640                    118.0000   GALE_N(2013)13:117
        86      8924                    115.0000   STAKE_R(1995):
        87     12025                    114.0000   LAZARUS_R(1984):
        88      3413                    112.0000   VYGOTSKY_L(1978):
        89      6314                    112.0000   KVALE_S(1996):
        90      1345                    112.0000   BOURDIEU_P(1992):
        91      9873                    112.0000   BLONDEL_V(2008):P10008
        92      9341                    112.0000   LIN_N(1999)22:28
        93       363                    111.0000   GIDDENS_A(1984):
        94     41607                    111.0000   WORLD_H(2016):
        95      7002                    110.0000   UZZI_B(1996)61:674
        96      4411                    110.0000   BOURDIEU_P(1977):
        97       786                    109.0000   FORNELL_C(1981)18:39
        98     17923                    109.0000   WORLD_H(2008):
        99      5989                    108.0000   ROGERS_E(1995)4TH:
       100      7113                    107.0000   KRIPPEND_K(2004):
--------------------------------------------------------
Sum (all values):                   1047346.0000

Arithmetic mean:                          1.4374
Standard deviation:                       5.0378

       Vector Values                                 Frequency       Freq%     CumFreq  CumFreq%
------------------------------------------------------------------------------------------------
 (                       ...                0.0000]      17580      2.4127       17580    2.4127
 (                0.0000 ...              856.3333]     711056     97.5870      728636   99.9997
 (              856.3333 ...             1712.6667]          1      0.0001      728637   99.9999
 (             1712.6667 ...             2569.0000]          1      0.0001      728638  100.0000
------------------------------------------------------------------------------------------------
  Total                                                 728638    100.0000
```
## Cleaning from anonymous

1. Remove vertex 106 - [No title captured]
2. Clean anonymous from the list 
```
‘‘[ANONYMO’’,
‘‘[ANON’’,
‘‘WORLD_’’, OK 
‘‘INSTITUT_’’, OK
‘‘U_S’’, OK
‘‘*US’’, OK
‘‘WHO_’’, OK
‘‘*WHO’’, OK
‘‘WHO(’’. 
‘‘AMERICAN_’’, OK 
‘‘DEPARTME_’’, OK 
‘‘*DEP’’, OK 
‘‘NATIONAL_’’, OK 
‘‘UNITED_’’, ‘‘CENTERS_’’, OK 
‘‘INTERNAT_’’, OK 
‘‘EUROPEAN_’’.OK 
```
3. Create Partition - Mathcing regular expression - ANONYMO

```
2. Vertex Labels Matching Regular Expression "ANONYMO" in N4 (728638)
==============================================================================
Dimension: 728638
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    727136   99.7939    727136   99.7939 ARNOLD_E(2014)16:710
         1      1502    0.2061    728638  100.0000 [ANONYMO(2005)13:13
 ----------------------------------------------------------------
       Sum    728638  100.0000
```

4.Binarize partition [0]

```
4. Binarized C2 [0] (728638)
==============================================================================
Dimension: 728638
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      1502    0.2061      1502    0.2061 [ANONYMO(2005)13:13
         1    727136   99.7939    728638  100.0000 ARNOLD_E(2014)16:710
 ----------------------------------------------------------------
       Sum    728638  100.0000
```
5. Extract subnetwork 1 without anonymous

```
6. Extracting N4 according to C4 [1] (727136)
==============================================================================
Number of vertices (n): 727136
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines               1041911              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00000197
Density2 [no loops allowed] = 0.00000197
Average Degree = 2.86579402
```
7. Repeat with all keywords
8. Save _cite_clean.net_ with 724282 nodes

```
5. C:\Users\Admin\Desktop\Rabota\QSNA\bibliodata\Cite_clean.net (724282)
==============================================================================
Number of vertices (n): 724282
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines               1028754              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00000196
Density2 [no loops allowed] = 0.00000196
Average Degree = 2.84075540
```
9. Top-100 citations

(All 100 works are not hits, but cited only)

```
3. Input Degree of N5 (724282)
==============================================================================
Dimension: 724282
The lowest value:                         0.0000
The highest value:                     1448.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1         3                   1448.0000   BRAUN_V(2006)3:77
         2       294                    743.0000   GRANOVET_M(1973)78:1360
         3       479                    718.0000   MILES_M(1994):
         4       149                    660.0000   GLASER_B(1967)12:27
         5      1621                    554.0000   WASSERMA_S(1994):
         6       282                    481.0000   COLEMAN_J(1988)94:S95
         7      3271                    469.0000   PATTON_M(2015)4TH ED.:
         8      3154                    444.0000   STRAUSS_A(1998)2ND:
         9       471                    422.0000   LINCOLN_Y(1985):
        10      8981                    421.0000   STRAUSS_A(1990):
        11       817                    417.0000   HSIEH_H(2005)15:1277
        12       512                    391.0000   CHARMAZ_K(2006):
        13       738                    390.0000   PUTNAM_R(2000):0
        14       664                    371.0000   TONG_A(2007)19:349
        15         2                    353.0000   BOURDIEU_P(1986):241
        16      1706                    346.0000   GRANOVET_M(1985)91:481
        17      1095                    336.0000   BOYD_D(2007)13:210
        18       506                    326.0000   BORGATTI_S(2002):
        19      1037                    317.0000   BURT_R(1992):
        20     18055                    310.0000   EISENHAR_K(1989)14:532
        21       737                    266.0000   PORTES_A(1998)24:1
        22      5846                    254.0000   FREEMAN_L(1979)1:215
        23       726                    246.0000   MCPHERSO_M(2001)27:415
        24       156                    236.0000   KAPLAN_A(2010)53:59
        25      1936                    229.0000   NAHAPIET_J(1998)23:242
        26       208                    219.0000   PATTON_M(1990)2ND ED.:
        27      1533                    215.0000   CORBIN_J(2008):9781452230153
        28       580                    207.0000   GUEST_G(2006)18:59
        29      2012                    202.0000   GRANEHEI_U(2004)24:105
        30      1594                    201.0000   LAVE_J(1991):
        31       710                    197.0000   COLEMAN_J(1990):
        32     16107                    195.0000   ROGERS_E(1962):
        33       136                    193.0000   YIN_R(2017):
        34      1181                    191.0000   ELO_S(2008)62:107
        35       943                    188.0000   PUTNAM_R(1993):
        36     20192                    185.0000   YIN_R(2003):
        37      6933                    183.0000   UZZI_B(1997)42:35
        38      1348                    183.0000   WENGER_E(1998):
        39      6884                    180.0000   ADLER_P(2002)27:17
        40        19                    180.0000   LIN_N(2001):
        41      3947                    177.0000   GOFFMAN_E(1959):
        42      4475                    175.0000   SANDELOW_M(2000)23:334
        43      1892                    172.0000   ELLISON_N(2007)12:1143
        44      1567                    172.0000   BOYATZIS_R(1998):
        45       548                    170.0000   SCOTT_J(2000):
        46      5114                    164.0000   CRESWELL_J(2009)3RD:
        47      2062                    164.0000   CRESWELL_J(1998):
        48       195                    161.0000   GRANOVET_M(1982):105
        49       326                    159.0000   PUTNAM_R(1995)0006:
        50      7548                    155.0000   WATTS_D(1998)393:440
        51      3905                    152.0000   HANNEMAN_R(2005):
        52      6032                    147.0000   EISENHAR_K(2007)50:25
        53      2233                    145.0000   LATOUR_B(2005):
        54      1046                    145.0000   GOFFMAN_E(1963):
        55      2308                    142.0000   MILES_M(2014):
        56      4929                    134.0000   YIN_R(1994):
        57      2382                    134.0000   BARABASI_A(1999)286:509
        58     12401                    130.0000   ATTRIDE-_J(2001)1:385
        59      2961                    129.0000   CRESWELL_J(2017):
        60      1979                    128.0000   BOURDIEU_P(1984):
        61       566                    128.0000   BERKMAN_L(2000)51:843
        62      7109                    127.0000   AJZEN_I(1991)50:179
        63       488                    126.0000   POTH(2017):
        64      3888                    126.0000   BORGATTI_S(2009)323:892
        65      1373                    126.0000   CRESWELL_J(2017)3RD:
        66      2658                    124.0000   COHEN_S(1985)98:310
        67      1269                    123.0000   CRESWELL_J(2016):
        68      1496                    121.0000   RITCHIE_J(1994):173
        69      5143                    118.0000   SALDANA_J(2012):
        70       633                    118.0000   GALE_N(2013)13:117
        71      8832                    115.0000   STAKE_R(1995):
        72     11911                    114.0000   LAZARUS_R(1984):
        73      3369                    112.0000   VYGOTSKY_L(1978):
        74      6252                    112.0000   KVALE_S(1996):
        75      1320                    112.0000   BOURDIEU_P(1992):
        76      9768                    112.0000   BLONDEL_V(2008):P10008
        77      9243                    112.0000   LIN_N(1999)22:28
        78       359                    111.0000   GIDDENS_A(1984):
        79      6934                    110.0000   UZZI_B(1996)61:674
        80      4358                    110.0000   BOURDIEU_P(1977):
        81       773                    109.0000   FORNELL_C(1981)18:39
        82      5927                    108.0000   ROGERS_E(1995)4TH:
        83      7044                    107.0000   KRIPPEND_K(2004):
        84      3381                    107.0000   DAVIS_F(1989)13:319
        85       967                    106.0000   BANDURA_A(1986):
        86      2384                    106.0000   BLEI_D(2003)3:993
        87     12445                    105.0000   BOURDIEU_P(1990):
        88      6324                    104.0000   POPE_C(2000)320:114
        89      1315                    104.0000   THOMAS_D(2006)27:237
        90      9647                    104.0000   BURT_R(2000)22:345
        91       276                    104.0000   BORGATTI_S(2013):
        92      3460                    103.0000   BORGATTI_S(2003)29:991
        93      8100                    102.0000   CORBIN_J(1990)19:418
        94      7955                    102.0000   DAMSCHRO_L(2009)4:50
        95      4538                    101.0000   BURT_R(2004)110:349
        96     15357                     99.0000   FEREDAY_J(2006)5:80
        97      9906                     99.0000   BRONFENB_U(1979):
        98      9006                     99.0000   GIOIA_D(2013)16:15
        99     13126                     98.0000   DIMAGGIO_P(1983)48:147
       100     10376                     98.0000   CRESWELL_J(2018)3RD ED.:
--------------------------------------------------------
Sum (all values):                   1028754.0000

Arithmetic mean:                          1.4204
Standard deviation:                       3.8700

       Vector Values                                 Frequency       Freq%     CumFreq  CumFreq%
------------------------------------------------------------------------------------------------
 (                       ...                0.0000]      17613      2.4318       17613    2.4318
 (                0.0000 ...              482.6667]     706664     97.5675      724277   99.9993
 (              482.6667 ...              965.3333]          4      0.0006      724281   99.9999
 (              965.3333 ...             1448.0000]          1      0.0001      724282  100.0000
------------------------------------------------------------------------------------------------
  Total                                                 724282    100.0000
```

## Network boundary problem
Again _Cite.net_

Partition - indegree

```
6. Input Degree Partition of N4 (728638)
==============================================================================
Dimension: 728638
The lowest value:     0
The highest value: 2569

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     17580    2.4127     17580    2.4127 HUSSEN_S(0):1974561
         1    587755   80.6649    605335   83.0776 CAREY_J(2018)32:191
         2     72803    9.9917    678138   93.0693 FONNER_V(2014)9:0087527
         3     22528    3.0918    700666   96.1611 MATTHEWS_D(2016)20:7
         4      9797    1.3446    710463   97.5056 CHEN_X(2009)24:306
         5      5203    0.7141    715666   98.2197 KRAUSE_N(1990)30:37
         6      3131    0.4297    718797   98.6494 ARNOLD_E(2014)16:710
         7      2137    0.2933    720934   98.9427 MURRILL_C(2008)98:1074
         8      1427    0.1958    722361   99.1385 CAMPBELL_C(2013)25:S114
         9      1053    0.1445    723414   99.2830 KUBICEK_K(2013)17:1524
        10       781    0.1072    724195   99.3902 LIEBERMA_E(2005)99:435
```

We want to have the dataset with 2 and more citation of the paper

Treshhold = 2

Partition - Binarize partition [3-*]

```
7. Binarized C6 [3-*] (728638)
==============================================================================
Dimension: 728638
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    678138   93.0693    678138   93.0693 CAREY_J(2018)32:191
         1     50500    6.9307    728638  100.0000 ARNOLD_E(2014)16:710
 ----------------------------------------------------------------
       Sum    728638  100.0000
```

We want to have the dataset with hits and with 2 and more citation of the paper

So, we combine two partitions - DC.clu and binarized

* Partition 1 - DC.clu
* Partition 2 - Binarized [3-*]

Partitions - Max(First, Second)

So, we have 71318 nodes, which we want   

```
8. Max of C1 and C7 (728638)
==============================================================================
Dimension: 728638
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    657320   90.2121    657320   90.2121 CAREY_J(2018)32:191
         1     71318    9.7879    728638  100.0000 ARNOLD_E(2014)16:710
 ----------------------------------------------------------------
       Sum    728638  100.0000
```
Extract subnetwork [1]

```
7. Extracting N4 according to C8 [1] (71318)
==============================================================================
Number of vertices (n): 71318
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                318060              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00006253
Density2 [no loops allowed] = 0.00006253
Average Degree = 8.91948737
```
Then, we need to reduce anonymous

Come back to stage **Cleaning from anonymous**

After cleaning from anonymous, save network _Cite_reduced.net_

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




