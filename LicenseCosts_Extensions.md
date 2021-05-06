# License Costs Extensions

***

Another real-world aspect, especially in the case of SAP systems,consists in the consideration of license costs. Usually, each permission is assigned to one license category, which determines the corresponding license costs. In this context, permissions that allow for the creation or modification of data are more expensive than permissions that only allow for the viewing of data. In the case of SAP, there are typically four main classes: Developer, Professional, Limited Professional and Employee. Furthermore, there are several specialized license categories e.g. for administrators or self-service. The license costs for one user equal the costs of the license category containing the user’s most expensive permission. Since there is a large price difference between the different license categories, it may be worthwhile to reconsider a company’s authorization structure and optimize it in terms of license costs. To reflect this, the license costs can be included as further objective criteria in the role mining process. Thus, the following measure 𝐿𝐶(𝜋), describing the license costs for a RMP solution candidate 𝜋 can be defined:

![license costs](https://user-images.githubusercontent.com/79702835/117311567-96920480-ae84-11eb-9795-c55e2c324474.JPG)

where 𝑐<sub>𝜋</sub> : 𝑈 ↦→ [0, ∞) maps each user to the costs of the license category containing the user’s most expensive permission provided through the underlying RMP solution candidate 𝜋.

In the following can be found detailed analysis, including the license costs of the original UPA matrices of all compatible PLAIN_x and COMP_x benchmark instances as well as the underlying prices and the distribution of users to license categories

***

This table gives an overview of the different prices for each license costs category. They represent a simplified version of SAP's license costs model.


| License Category    |         LC0|         LC1|         LC2|         LC3|         LC4|  
| ------------------- |:----------:|:----------:|:----------:|:----------:|:----------:|
| **Price**           |          0 |        400 |      1,800 |      3,200 |      6,000 |
 

***

In the following, all license costs extension files are described and analyzed.

So far, the analysis of LIC_50_1.lic is below given as an example. The inclusion of all other _.lic_ files is currently being prepared.

***

### LIC_50_1.lic

Compatible Benchmark Instances: _PLAIN_small_01.rmp_, _PLAIN_small_02.rmp_   

Number of Permissions: 50   
Number of License Costs Categories: 5

**Prices and Distribution of Permissions wrt. License Categories:**


| License Costs Extension     |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |
| --------------------------- |:----------:|:----------:|:----------:|:----------:|:----------:|
| **Price**                   |          0 |        400 |      1,800 |      3,200 |      6,000 |
| **#Permissions**            |         20 |         20 |          5 |          3 |          2 |


**Compatible Benchmark Instances and Distribution of Users wrt. License Categories as well as License Costs of corresponding _UPA_ matrix:**

| Benchmark Instance       |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |     License Costs|
| ------------------------ |:----------:|:----------:|:----------:|:----------:|:----------:|:----------------:|
| **PLAIN_small_01.rmp**   |          2 |          5 |          4 |         25 |         14 |          173,200 | 
| **PLAIN_small_02.rmp**   |          0 |          3 |          7 |         10 |         30 |          225,800 |   





***

### LIC_50_2.lic

Compatible Benchmark Instances: _PLAIN_small_01.rmp_, _PLAIN_small_02.rmp_   

Number of Permissions: 50   
Number of License Costs Categories: 5

**Prices and Distribution of Permissions wrt. License Categories:**


| License Costs Extension     |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |
| --------------------------- |:----------:|:----------:|:----------:|:----------:|:----------:|
| **Price**                   |          0 |        400 |      1,800 |      3,200 |      6,000 |
| **#Permissions**            |         40 |         5 |          2 |          2 |          1 |


**Compatible Benchmark Instances and Distribution of Users wrt. License Categories as well as License Costs of corresponding _UPA_ matrix:**

| Benchmark Instance       |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |     License Costs|
| ------------------------ |:----------:|:----------:|:----------:|:----------:|:----------:|:----------------:|
| **PLAIN_small_01.rmp**   |          8 |          10 |          9 |         8 |         15 |          135,800 | 
| **PLAIN_small_02.rmp**   |          1 |          1 |          3 |         40 |         5 |          163,800 |   





***

### LIC_100_1.lic

Compatible Benchmark Instances: _PLAIN_small_03.rmp_, _PLAIN_small_04.rmp_, _PLAIN_small_05.rmp_, _PLAIN_small_06.rmp_

Number of Permissions: 100   
Number of License Costs Categories: 5

**Prices and Distribution of Permissions wrt. License Categories:**


| License Costs Extension     |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |
| --------------------------- |:----------:|:----------:|:----------:|:----------:|:----------:|
| **Price**                   |          0 |        400 |      1,800 |      3,200 |      6,000 |
| **#Permissions**            |         50 |         30 |         15 |          3 |          2 |


**Compatible Benchmark Instances and Distribution of Users wrt. License Categories as well as License Costs of corresponding _UPA_ matrix:**

| Benchmark Instance       |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |     License Costs|
| ------------------------ |:----------:|:----------:|:----------:|:----------:|:----------:|:----------------:|
| **PLAIN_small_03.rmp**   |         1 |          1 |          26 |         10 |         12 |          151,200 | 
| **PLAIN_small_04.rmp**   |          0 |          0 |          2 |         17 |         31 |          244,000 |  
| **PLAIN_small_05.rmp**   |         3 |          4 |          31 |         42 |         20 |          311,800 | 
| **PLAIN_small_06.rmp**   |          3 |          6 |          44 |         21 |         26 |          304,800 |  





***

### LIC_100_2.lic

Compatible Benchmark Instances: _PLAIN_small_03.rmp_, _PLAIN_small_04.rmp_, _PLAIN_small_05.rmp_, _PLAIN_small_06.rmp_

Number of Permissions: 100   
Number of License Costs Categories: 5

**Prices and Distribution of Permissions wrt. License Categories:**


| License Costs Extension     |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |
| --------------------------- |:----------:|:----------:|:----------:|:----------:|:----------:|
| **Price**                   |          0 |        400 |      1,800 |      3,200 |      6,000 |
| **#Permissions**            |         85 |         10 |         2 |          2 |          1 |


**Compatible Benchmark Instances and Distribution of Users wrt. License Categories as well as License Costs of corresponding _UPA_ matrix:**

| Benchmark Instance       |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |     License Costs|
| ------------------------ |:----------:|:----------:|:----------:|:----------:|:----------:|:----------------:|
| **PLAIN_small_03.rmp**   |          4 |          6 |          1 |         10 |         29 |          210,200 | 
| **PLAIN_small_04.rmp**   |          1 |         16 |          8 |         16 |          9 |          126,000 |  
| **PLAIN_small_05.rmp**   |         17 |         47 |          9 |         14 |         13 |          157,800 | 
| **PLAIN_small_06.rmp**   |         11 |         17 |         27 |         16 |         29 |          280,600 |  





***

### LIC_200_1.lic

Compatible Benchmark Instances: _PLAIN_small_07.rmp_, _PLAIN_small_08.rmp_   

Number of Permissions: 200   
Number of License Costs Categories: 5

**Prices and Distribution of Permissions wrt. License Categories:**


| License Costs Extension     |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |
| --------------------------- |:----------:|:----------:|:----------:|:----------:|:----------:|
| **Price**                   |          0 |        400 |      1,800 |      3,200 |      6,000 |
| **#Permissions**            |        180 |         10 |          7 |          2 |          1 |


**Compatible Benchmark Instances and Distribution of Users wrt. License Categories as well as License Costs of corresponding _UPA_ matrix:**

| Benchmark Instance       |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |     License Costs|
| ------------------------ |:----------:|:----------:|:----------:|:----------:|:----------:|:----------------:|
| **PLAIN_small_07.rmp**   |          1 |          2 |          46|         25 |         26 |          319,600 | 
| **PLAIN_small_08.rmp**   |          3 |         13 |          52|         20 |         12 |          234,800 |   





***

### LIC_200_2.lic

Compatible Benchmark Instances: _PLAIN_small_07.rmp_, _PLAIN_small_08.rmp_   

Number of Permissions: 200   
Number of License Costs Categories: 5

**Prices and Distribution of Permissions wrt. License Categories:**


| License Costs Extension     |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |
| --------------------------- |:----------:|:----------:|:----------:|:----------:|:----------:|
| **Price**                   |          0 |        400 |      1,800 |      3,200 |      6,000 |
| **#Permissions**            |        190 |          5 |          2 |          2 |          1 |


**Compatible Benchmark Instances and Distribution of Users wrt. License Categories as well as License Costs of corresponding _UPA_ matrix:**

| Benchmark Instance       |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |     License Costs|
| ------------------------ |:----------:|:----------:|:----------:|:----------:|:----------:|:----------------:|
| **PLAIN_small_07.rmp**   |          1 |          2 |           9|         67 |         21 |          357,400 | 
| **PLAIN_small_08.rmp**   |         11 |         31 |          26|         23 |          9 |          186,800 |   





***

### LIC_500_1.lic

Compatible Benchmark Instances: _PLAIN_medium_01.rmp_, _PLAIN_medium_02.rmp_, _PLAIN_medium_03.rmp_      

Number of Permissions: 500   
Number of License Costs Categories: 5

**Prices and Distribution of Permissions wrt. License Categories:**


| License Costs Extension     |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |
| --------------------------- |:----------:|:----------:|:----------:|:----------:|:----------:|
| **Price**                   |          0 |        400 |      1,800 |      3,200 |      6,000 |
| **#Permissions**            |        490 |          5 |          2 |          2 |          1 |


**Compatible Benchmark Instances and Distribution of Users wrt. License Categories as well as License Costs of corresponding _UPA_ matrix:**

| Benchmark Instance       |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |     License Costs|
| ------------------------ |:----------:|:----------:|:----------:|:----------:|:----------:|:----------------:|
| **PLAIN_medium_01.rmp**  |        339 |         54 |          25|         57 |         25 |          399,000 | 
| **PLAIN_medium_02.rmp**  |        163 |         95 |         101|        110 |         31 |          757,800 | 
| **PLAIN_medium_03.rmp**  |        174 |        143 |          36|        125 |         22 |          654,000 | 





***

### LIC_500_2.lic

Compatible Benchmark Instances: _PLAIN_medium_01.rmp_, _PLAIN_medium_02.rmp_, _PLAIN_medium_03.rmp_      

Number of Permissions: 500   
Number of License Costs Categories: 5

**Prices and Distribution of Permissions wrt. License Categories:**


| License Costs Extension     |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |
| --------------------------- |:----------:|:----------:|:----------:|:----------:|:----------:|
| **Price**                   |          0 |        400 |      1,800 |      3,200 |      6,000 |
| **#Permissions**            |        450 |         30 |         10 |          5 |          5 |


**Compatible Benchmark Instances and Distribution of Users wrt. License Categories as well as License Costs of corresponding _UPA_ matrix:**

| Benchmark Instance       |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |     License Costs|
| ------------------------ |:----------:|:----------:|:----------:|:----------:|:----------:|:----------------:|
| **PLAIN_medium_01.rmp**  |         36 |        145 |          83|        117 |        119 |        1,295,800 | 
| **PLAIN_medium_02.rmp**  |          3 |         35 |         122|        128 |        212 |        1,915,200 | 
| **PLAIN_medium_03.rmp**  |         12 |         58 |          65|         64 |        301 |        2,151,000 | 





***

### LIC_1000_1.lic

Compatible Benchmark Instances: _PLAIN_medium_04.rmp_, _PLAIN_medium_05.rmp_, _PLAIN_medium_06.rmp_, _PLAIN_large_01.rmp_, _PLAIN_large_02.rmp_, _PLAIN_large_03.rmp_

Number of Permissions: 1000   
Number of License Costs Categories: 5

**Prices and Distribution of Permissions wrt. License Categories:**


| License Costs Extension     |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |
| --------------------------- |:----------:|:----------:|:----------:|:----------:|:----------:|
| **Price**                   |          0 |        400 |      1,800 |      3,200 |      6,000 |
| **#Permissions**            |        950 |         30 |         10 |          5 |          5 |


**Compatible Benchmark Instances and Distribution of Users wrt. License Categories as well as License Costs of corresponding _UPA_ matrix:**

| Benchmark Instance       |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |     License Costs|
| ------------------------ |:----------:|:----------:|:----------:|:----------:|:----------:|:----------------:|
| **PLAIN_medium_04.rmp**  |         58 |        106 |        138 |        105 |         93 |        1,184,800 | 
| **PLAIN_medium_05.rmp**  |         30 |         68 |        110 |        139 |        153 |        1,588,000 |  
| **PLAIN_medium_06.rmp**  |          2 |         39 |         87 |         69 |        303 |        2,211,000 | 
| **PLAIN_large_01.rmp**   |         73 |        224 |        183 |        148 |        372 |        3,124,600 |  
| **PLAIN_large_02.rmp**   |        149 |        383 |        198 |         88 |        182 |        1,883,200 |
| **PLAIN_large_03.rmp**   |        369 |        320 |        161 |         51 |         99 |        1,175,000 |





***

### LIC_1000_2.lic

Compatible Benchmark Instances: _PLAIN_medium_04.rmp_, _PLAIN_medium_05.rmp_, _PLAIN_medium_06.rmp_, _PLAIN_large_01.rmp_, _PLAIN_large_02.rmp_, _PLAIN_large_03.rmp_

Number of Permissions: 1000   
Number of License Costs Categories: 5

**Prices and Distribution of Permissions wrt. License Categories:**


| License Costs Extension     |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |
| --------------------------- |:----------:|:----------:|:----------:|:----------:|:----------:|
| **Price**                   |          0 |        400 |      1,800 |      3,200 |      6,000 |
| **#Permissions**            |        800 |        150 |         20 |         20 |         10 |


**Compatible Benchmark Instances and Distribution of Users wrt. License Categories as well as License Costs of corresponding _UPA_ matrix:**

| Benchmark Instance       |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |     License Costs|
| ------------------------ |:----------:|:----------:|:----------:|:----------:|:----------:|:----------------:|
| **PLAIN_medium_04.rmp**  |          1 |         70 |         42 |        186 |        201 |        1,904,800 | 
| **PLAIN_medium_05.rmp**  |          2 |         21 |         21 |        132 |        324 |        2,412,600 |  
| **PLAIN_medium_06.rmp**  |          0 |         12 |         33 |        132 |        323 |        2,424,600 | 
| **PLAIN_large_01.rmp**   |          4 |         56 |         79 |        404 |        457 |        4,199,400 |  
| **PLAIN_large_02.rmp**   |          6 |        128 |        123 |        379 |        364 |        3,669,400 |
| **PLAIN_large_03.rmp**   |         38 |        303 |        220 |        262 |        177 |        2,417,600 |





***

### LIC_2000_1.lic

Compatible Benchmark Instances: _COMP_01.1.rmp_, _COMP_01.2.rmp_, _COMP_01.3.rmp_, _COMP_01.4.rmp_

Number of Permissions: 2000   
Number of License Costs Categories: 5

**Prices and Distribution of Permissions wrt. License Categories:**


| License Costs Extension     |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |
| --------------------------- |:----------:|:----------:|:----------:|:----------:|:----------:|
| **Price**                   |          0 |        400 |      1,800 |      3,200 |      6,000 |
| **#Permissions**            |       1800 |        150 |         30 |         15 |          5 |


**Compatible Benchmark Instances and Distribution of Users wrt. License Categories as well as License Costs of corresponding _UPA_ matrix:**

| Benchmark Instance       |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |     License Costs|
| ------------------------ |:----------:|:----------:|:----------:|:----------:|:----------:|:----------------:|
| **COMP_01.1.rmp**        |         42 |        283 |        248 |        287 |        140 |        2,318,000 | 
| **COMP_01.2.rmp**        |         17 |        285 |        337 |        254 |        107 |        2,175,400 |  
| **COMP_01.3.rmp**        |         31 |        346 |        314 |        276 |         33 |        1,784,800 | 
| **COMP_01.4.rmp**        |         14 |        209 |        345 |        243 |        189 |        2,616,200 | 





***

### LIC_2000_2.lic

Compatible Benchmark Instances: _COMP_01.1.rmp_, _COMP_01.2.rmp_, _COMP_01.3.rmp_, _COMP_01.4.rmp_

Number of Permissions: 2000   
Number of License Costs Categories: 5

**Prices and Distribution of Permissions wrt. License Categories:**


| License Costs Extension     |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |
| --------------------------- |:----------:|:----------:|:----------:|:----------:|:----------:|
| **Price**                   |          0 |        400 |      1,800 |      3,200 |      6,000 |
| **#Permissions**            |       1200 |        500 |        170 |         20 |         10 |


**Compatible Benchmark Instances and Distribution of Users wrt. License Categories as well as License Costs of corresponding _UPA_ matrix:**

| Benchmark Instance       |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |     License Costs|
| ------------------------ |:----------:|:----------:|:----------:|:----------:|:----------:|:----------------:|
| **COMP_01.1.rmp**        |          7 |         48 |        488 |        239 |        218 |        2,970,400 | 
| **COMP_01.2.rmp**        |          2 |         29 |        503 |        300 |        166 |        2,873,000 |  
| **COMP_01.3.rmp**        |          5 |         34 |        509 |        201 |        251 |        3,079,000 | 
| **COMP_01.4.rmp**        |          1 |         19 |        392 |        300 |        288 |        3,401,200 | 





***

### LIC_5000_1.lic

Compatible Benchmark Instances: _PLAIN_large_04.rmp_, _PLAIN_large_05.rmp_, _PLAIN_large_06.rmp_

Number of Permissions: 5000   
Number of License Costs Categories: 5

**Prices and Distribution of Permissions wrt. License Categories:**


| License Costs Extension     |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |
| --------------------------- |:----------:|:----------:|:----------:|:----------:|:----------:|
| **Price**                   |          0 |        400 |      1,800 |      3,200 |      6,000 |
| **#Permissions**            |       4800 |        150 |         35 |         10 |          5 |


**Compatible Benchmark Instances and Distribution of Users wrt. License Categories as well as License Costs of corresponding _UPA_ matrix:**

| Benchmark Instance       |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |     License Costs|
| ------------------------ |:----------:|:----------:|:----------:|:----------:|:----------:|:----------------:|
| **PLAIN_large_04.rmp**   |         76 |        352 |        360 |        145 |         67 |        1,654,800 |  
| **PLAIN_large_05.rmp**   |         12 |        221 |        326 |        339 |        102 |        2,372,000 |
| **PLAIN_large_06.rmp**   |        156 |        399 |        325 |         74 |         46 |        1,257,400 |





***

### LIC_5000_2.lic

Compatible Benchmark Instances: _PLAIN_large_04.rmp_, _PLAIN_large_05.rmp_, _PLAIN_large_06.rmp_

Number of Permissions: 5000   
Number of License Costs Categories: 5

**Prices and Distribution of Permissions wrt. License Categories:**


| License Costs Extension     |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |
| --------------------------- |:----------:|:----------:|:----------:|:----------:|:----------:|
| **Price**                   |          0 |        400 |      1,800 |      3,200 |      6,000 |
| **#Permissions**            |      4,000 |        950 |         20 |         20 |         10 |


**Compatible Benchmark Instances and Distribution of Users wrt. License Categories as well as License Costs of corresponding _UPA_ matrix:**

| Benchmark Instance       |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |     License Costs|
| ------------------------ |:----------:|:----------:|:----------:|:----------:|:----------:|:----------------:|
| **PLAIN_large_04.rmp**   |          3 |        435 |        190 |        208 |        164 |        2,165,600 |  
| **PLAIN_large_05.rmp**   |          0 |        353 |        202 |        316 |        129 |        2,290,000 |
| **PLAIN_large_06.rmp**   |          3 |        568 |        131 |        189 |        109 |        1,721,800 |





***

### LIC_10000_1.lic

Compatible Benchmark Instances: _COMP_02.1.rmp_, _COMP_02.2.rmp_, _COMP_02.3.rmp_, _COMP_02.4.rmp_, _COMP_03.1.rmp_, _COMP_03.2.rmp_, _COMP_03.3.rmp_, _COMP_03.4.rmp_

Number of Permissions: 10000   
Number of License Costs Categories: 5

**Prices and Distribution of Permissions wrt. License Categories:**


| License Costs Extension     |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |
| --------------------------- |:----------:|:----------:|:----------:|:----------:|:----------:|
| **Price**                   |          0 |        400 |      1,800 |      3,200 |      6,000 |
| **#Permissions**            |       9500 |        450 |         20 |         20 |         10 |


**Compatible Benchmark Instances and Distribution of Users wrt. License Categories as well as License Costs of corresponding _UPA_ matrix:**

| Benchmark Instance       |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |     License Costs|
| ------------------------ |:----------:|:----------:|:----------:|:----------:|:----------:|:----------------:|
| **COMP_02.1.rmp**        |       1389 |       2898 |        273 |        213 |        227 |        3,694,200 | 
| **COMP_02.2.rmp**        |        914 |       3059 |        441 |        346 |        240 |        4,564,600 |  
| **COMP_02.3.rmp**        |        868 |       3070 |        357 |        404 |        301 |        4,969,400 | 
| **COMP_02.4.rmp**        |        468 |       3037 |        527 |        627 |        341 |        6,215,800 | 
| **COMP_03.1.rmp**        |       2685 |       5822 |        464 |        612 |        417 |        7,624,400 | 
| **COMP_03.2.rmp**        |       1402 |       6125 |        633 |       1319 |        521 |       10,936,200 |  
| **COMP_03.3.rmp**        |       1299 |       6220 |       1062 |        902 |        517 |       10,388,000 | 
| **COMP_03.4.rmp**        |        516 |       6039 |       1169 |       1113 |       1163 |       15,059,400 | 





***

### LIC_10000_2.lic

Compatible Benchmark Instances: _COMP_02.1.rmp_, _COMP_02.2.rmp_, _COMP_02.3.rmp_, _COMP_02.4.rmp_, _COMP_03.1.rmp_, _COMP_03.2.rmp_, _COMP_03.3.rmp_, _COMP_03.4.rmp_

Number of Permissions: 10000   
Number of License Costs Categories: 5

**Prices and Distribution of Permissions wrt. License Categories:**


| License Costs Extension     |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |
| --------------------------- |:----------:|:----------:|:----------:|:----------:|:----------:|
| **Price**                   |          0 |        400 |      1,800 |      3,200 |      6,000 |
| **#Permissions**            |       5000 |       4750 |        100 |        100 |         50 |


**Compatible Benchmark Instances and Distribution of Users wrt. License Categories as well as License Costs of corresponding _UPA_ matrix:**

| Benchmark Instance       |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |     License Costs|
| ------------------------ |:----------:|:----------:|:----------:|:----------:|:----------:|:----------------:|
| **COMP_02.1.rmp**        |         19 |       2438 |        841 |        997 |        705 |        9,909,400 | 
| **COMP_02.2.rmp**        |          2 |       1815 |        838 |       1329 |       1016 |       12,583,200 |  
| **COMP_02.3.rmp**        |         12 |       1697 |        892 |       1405 |        994 |       12,744,400 | 
| **COMP_02.4.rmp**        |          2 |       1233 |        680 |       1683 |       1402 |       15,514,800 | 
| **COMP_03.1.rmp**        |         53 |       4466 |       1313 |       2432 |       1736 |       22,348,200 | 
| **COMP_03.2.rmp**        |          5 |       3128 |       1615 |       2878 |       2374 |       27,611,800 |  
| **COMP_03.3.rmp**        |          7 |       2834 |       1701 |       3010 |       2448 |       28,515,400 | 
| **COMP_03.4.rmp**        |          3 |       1608 |       1417 |       3628 |       3344 |       34,867,400 | 





***

### LIC_20000_1.lic

Compatible Benchmark Instances: _COMP_04.1.rmp_, _COMP_04.2.rmp_, _COMP_04.3.rmp_, _COMP_04.4.rmp_

Number of Permissions: 20000   
Number of License Costs Categories: 5

**Prices and Distribution of Permissions wrt. License Categories:**


| License Costs Extension     |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |
| --------------------------- |:----------:|:----------:|:----------:|:----------:|:----------:|
| **Price**                   |          0 |        400 |      1,800 |      3,200 |      6,000 |
| **#Permissions**            |      19500 |        450 |         20 |         20 |         10 |


**Compatible Benchmark Instances and Distribution of Users wrt. License Categories as well as License Costs of corresponding _UPA_ matrix:**

| Benchmark Instance       |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |     License Costs|
| ------------------------ |:----------:|:----------:|:----------:|:----------:|:----------:|:----------------:|
| **COMP_04.1.rmp**        |       4412 |       4406 |        481 |        395 |        306 |        5,728,200 | 
| **COMP_04.2.rmp**        |       3662 |       5177 |        564 |        354 |        243 |        5,676,800 |  
| **COMP_04.3.rmp**        |       3655 |       5319 |        348 |        356 |        322 |        5,825,200 | 
| **COMP_04.4.rmp**        |       2910 |       5674 |        570 |        545 |        301 |        6,845,600 | 





***

### LIC_20000_2.lic

Compatible Benchmark Instances: _COMP_04.1.rmp_, _COMP_04.2.rmp_, _COMP_04.3.rmp_, _COMP_04.4.rmp_

Number of Permissions: 20000   
Number of License Costs Categories: 5

**Prices and Distribution of Permissions wrt. License Categories:**


| License Costs Extension     |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |
| --------------------------- |:----------:|:----------:|:----------:|:----------:|:----------:|
| **Price**                   |          0 |        400 |      1,800 |      3,200 |      6,000 |
| **#Permissions**            |      15000 |       4750 |        100 |        100 |         50 |


**Compatible Benchmark Instances and Distribution of Users wrt. License Categories as well as License Costs of corresponding _UPA_ matrix:**

| Benchmark Instance       |        LC0 |        LC1 |        LC2 |        LC3 |        LC4 |     License Costs|
| ------------------------ |:----------:|:----------:|:----------:|:----------:|:----------:|:----------------:|
| **COMP_04.1.rmp**        |        181 |       6092 |       1411 |       1327 |        989 |       15,157,000 | 
| **COMP_04.2.rmp**        |         58 |       5980 |       1301 |       1635 |       1026 |       16,121,800 |  
| **COMP_04.3.rmp**        |         65 |       5641 |       1590 |       1473 |       1231 |       17,218,000 | 
| **COMP_04.4.rmp**        |         21 |       4916 |       1514 |       2051 |       1498 |       20,242,800 | 





***



This work is currently undergoing a double-blind review process. Therefore, all information linking to persons or organizations are anonymized at present, but will be updated at the end of the review process.

***