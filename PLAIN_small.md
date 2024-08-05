### PLAIN_small instances

The PLAIN_small Benchmark instances are created based on UA and PA matrices, that range from 50 to 100 users, 25 to 50 roles and from 50 to 200 permissions. An overview on the specific instances, the underlying UA and PA densities and the actual density of the resulting UPA matrix are given in the following Table:

| Benchmark Instance     |     #Users| #Permissions | #Roles | rho_UA | rho_PA | rho_UPA |  
| ---------------------- |:---------:|:------------:|:------:|:------:|:------:|:-------:|
| **PLAIN_small_01.rmp** |        50 |           50 |     25 |    0.1 |    0.1 |   0.240 |
| **PLAIN_small_02.rmp** |        50 |           50 |     25 |    0.2 |    0.1 |   0.433 |
| **PLAIN_small_03.rmp** |        50 |          100 |     25 |    0.1 |    0.1 |   0.274 |
| **PLAIN_small_04.rmp** |        50 |          100 |     25 |    0.2 |    0.1 |   0.386 |
| **PLAIN_small_05.rmp** |       100 |          100 |     50 |   0.05 |   0.05 |   0.137 |
| **PLAIN_small_06.rmp** |       100 |          100 |     50 |    0.1 |   0.05 |   0.216 |
| **PLAIN_small_07.rmp** |       100 |          200 |     30 |    0.3 |    0.1 |   0.469 |
| **PLAIN_small_08.rmp** |       100 |          200 |     50 |    0.1 |   0.05 |   0.221 |


***

### Results after Pre-Processing

To evaluate the created benchmark instances, four pre-processing steps, in which redundant information is removed from the UPA matrix of the benchmark instance, are conducted to reduce the problem size. Subsequently, the optimization gap Delta, which denotes the difference between the minimum of the two trivial solutions of the Role Mining Problem (which equal the number of roles and the number of permissions after reduction) and the role bound (given by the underlying number of roles used for the creation of the benchmark instance, which serves as an natural upper bound to the minimum number of roles), is calculated. The results are presented in this Table:

| Benchmark Instance     |     #Users| #Permissions | rho_UPA | Role Bound | Delta |    
| ---------------------- |:---------:|:------------:|:-------:|:----------:|:-----:|
| **PLAIN_small_01.rmp** |        46 |           41 |   0.282 |         25 |    16 |
| **PLAIN_small_02.rmp** |        50 |           47 |   0.458 |         25 |    22 |
| **PLAIN_small_03.rmp** |        45 |           89 |   0.310 |         25 |    20 |
| **PLAIN_small_04.rmp** |        49 |           78 |   0.457 |         25 |    24 |
| **PLAIN_small_05.rmp** |        95 |           90 |   0.153 |         50 |    40 |
| **PLAIN_small_06.rmp** |       100 |           88 |   0.241 |         50 |    38 |
| **PLAIN_small_07.rmp** |        99 |          177 |   0.512 |         30 |    69 |
| **PLAIN_small_08.rmp** |       100 |          173 |   0.249 |         50 |    50 |


***
### Best Solutions found
This Table presents the currently best known solution qualities for each benchmark for the Basic RMP.   
It is continuously updated, whenever new best solutions are reported:

| Benchmark Instance     | Role Bound | Best* | Solution Method | Link to Solution |   
| ---------------------- |:----------:|:-----:|:---------------:|:----------------:| 
| **PLAIN_small_01.rmp** |         25 |    24 | addRole-EA [1]  |   _[UA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_small/PLAIN_small_01/PLAIN_small_01_UA)_, _[PA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_small/PLAIN_small_01/PLAIN_small_01_PA)_  |
| **PLAIN_small_02.rmp** |         25 |    27 | advanced-addRole-EA [2]  |   _[UA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_small/PLAIN_small_02/PLAIN_small_02_UA)_, _[PA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_small/PLAIN_small_02/PLAIN_small_02_PA)_  |
| **PLAIN_small_03.rmp** |         25 |    31 | addRole-EA [1]  |   _[UA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_small/PLAIN_small_03/PLAIN_small_03_UA)_, _[PA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_small/PLAIN_small_03/PLAIN_small_03_PA)_  |
| **PLAIN_small_04.rmp** |         25 |    34 | addRole-EA [1]  |   _[UA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_small/PLAIN_small_04/PLAIN_small_04_UA)_, _[PA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_small/PLAIN_small_04/PLAIN_small_04_PA)_  |
| **PLAIN_small_05.rmp** |         50 |    49 | advanced-addRole-EA [2]  |   _[UA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_small/PLAIN_small_05/PLAIN_small_05_UA)_, _[PA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_small/PLAIN_small_05/PLAIN_small_05_PA)_  |
| **PLAIN_small_06.rmp** |         50 |    63 | addRole-EA [1]  |   _[UA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_small/PLAIN_small_06/PLAIN_small_06_UA)_, _[PA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_small/PLAIN_small_06/PLAIN_small_06_PA)_  |
| **PLAIN_small_07.rmp** |         30 |    84 | addRole-EA [1]  |   _[UA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_small/PLAIN_small_07/PLAIN_small_07_UA)_, _[PA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_small/PLAIN_small_07/PLAIN_small_07_PA)_  |
| **PLAIN_small_08.rmp** |         50 |    65 | addRole-EA [1]  |   _[UA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_small/PLAIN_small_08/PLAIN_small_08_UA)_, _[PA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_small/PLAIN_small_08/PLAIN_small_08_PA)_  |


*Minimum number of roles (best solution quality found so far).


***

[1] Simon Anderer, Daniel Kreppein, Bernd Scheuermann, and Sanaz Mostaghim. 2020.     
**The addRole-EA: A New Evolutionary Algorithm for the Role Mining Problem.**    
_In: Proceedings of the 12th International Joint Conference on Computational Intelligence, IJCCI 2020,_   
_Budapest, Hungary, November 2-4, 2020, SCITEPRESS, 155–166._   
_[https://doi.org/10.5220/0010025401550166](https://doi.org/10.5220/0010025401550166)_


[2] Simon Anderer, Bernd Scheuermann, and Sanaz Mostaghim. 2023.   
**Evolutionary Optimization of Roles for Access Control in Enterprise Resource Planning Systems.**      
_In: Computational Intelligence. IJCCI 2021. Studies in Computational Intelligence, vol 1119. Springer, Cham._   
_[https://doi.org/10.1007/978-3-031-46221-4_1](https://doi.org/10.1007/978-3-031-46221-4_1)_

