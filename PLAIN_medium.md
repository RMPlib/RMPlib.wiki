This work is currently undergoing a double-blind review process. Therefore, all information linking to persons or organizations are anonymized at present, but will be updated at the end of the review process.

***

### PLAIN_medium instances

The PLAIN_medium Benchmark instances are created based on UA and PA matrices, that have 500 users and range from 150 to 250 roles and from 500 to 1000 permissions. An overview on the specific instances, the underlying UA and PA densities and the actual density of the resulting UPA matrix are given in the following Table:

| Benchmark Instance     |      #Users| #Permissions | #Roles  |  rho_UA  | rho_PA | rho_UPA |  
| ---------------------- |:----------:|:------------:|:-------:|:--------:|:------:|:-------:|
| **PLAIN_medium_01.rmp** |       500 |          500 |     150 |    0.02  |   0.02 |   0.062 |
| **PLAIN_medium_02.rmp** |       500 |          500 |     150 |    0.05  |   0.02 |   0.136 |
| **PLAIN_medium_03.rmp** |       500 |          500 |     200 |    0.05  |   0.01 |   0.009 |
| **PLAIN_medium_04.rmp** |       500 |         1000 |     200 |    0.025 |   0.01 |   0.048 |
| **PLAIN_medium_05.rmp** |       500 |         1000 |     200 |    0.025 |   0.02 |   0.095 |
| **PLAIN_medium_06.rmp** |       500 |         1000 |     250 |    0.04  |   0.01 |   0.096 |


***

### Results after Pre-Processing

To evaluate the created benchmark instances, four pre-processing steps, in which redundant information is removed from the UPA matrix of the benchmark instance, are conducted to reduce the problem size. Subsequently, the optimization gap Delta, which denotes the difference between the minimum of the two trivial solutions of the Role Mining Problem (which equal the number of roles and the number of permissions after reduction) and the role bound (given by the underlying number of roles used for the creation of the benchmark instance, which serves as an natural upper bound to the minimum number of roles), is calculated. The results are presented in this Table:

| Benchmark Instance     |     #Users| #Permissions | rho_UPA | Role Bound | Delta |    
| ---------------------- |:---------:|:------------:|:-------:|:----------:|:-----:|
| **PLAIN_medium_01.rmp** |      467 |          460 |   0.068 |        150 |   310 |
| **PLAIN_medium_02.rmp** |      500 |          453 |   0.148 |        150 |   303 |
| **PLAIN_medium_03.rmp** |      500 |          388 |   0.114 |        200 |   188 |
| **PLAIN_medium_04.rmp** |      498 |          744 |   0.060 |        200 |   298 |
| **PLAIN_medium_05.rmp** |      497 |          965 |   0.099 |        200 |   297 |
| **PLAIN_medium_06.rmp** |      500 |          861 |   0.109 |        250 |   250 |


***
### Best Solutions found
This Table presents the currently best known solution qualities for each benchmark for the Basic Role Mining Problem.   
It is continuously updated, whenever new best solutions are reported:

| Benchmark Instance      | Role Bound | Best* | Solution Method | Link to Solution |   
| ----------------------- |:----------:|:-----:|:---------------:|:----------------:| 
| **PLAIN_medium_01.rmp** |        150 |   151 | addRole-EA [1]  |  _[UA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_medium/PLAIN_medium_01/PLAIN_medium_01_UA)_, _[PA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_medium/PLAIN_medium_01/PLAIN_medium_01_PA)_  |
| **PLAIN_medium_02.rmp** |        150 |   416 | addRole-EA [1]  | _[UA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_medium/PLAIN_medium_02/PLAIN_medium_02_UA)_, _[PA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_medium/PLAIN_medium_02/PLAIN_medium_02_PA)_  |
| **PLAIN_medium_03.rmp** |        200 |   309 | addRole-EA [1]  | _[UA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_medium/PLAIN_medium_03/PLAIN_medium_03_UA)_, _[PA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_medium/PLAIN_medium_03/PLAIN_medium_03_PA)_  |
| **PLAIN_medium_04.rmp** |        200 |   218 | addRole-EA [1]  | _[UA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_medium/PLAIN_medium_04/PLAIN_medium_04_UA)_, _[PA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_medium/PLAIN_medium_04/PLAIN_medium_04_PA)_  |
| **PLAIN_medium_05.rmp** |        200 |   497 | addRole-EA [1]  | _[UA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_medium/PLAIN_medium_05/PLAIN_medium_05_UA)_, _[PA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_medium/PLAIN_medium_05/PLAIN_medium_05_PA)_  |
| **PLAIN_medium_06.rmp** |        250 |   500 | addRole-EA [1]  | _[UA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_medium/PLAIN_medium_06/PLAIN_medium_06_UA)_, _[PA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_medium/PLAIN_medium_06/PLAIN_medium_06_PA)_  |


*Minimum number of roles (best solution quality found so far).




***


This work is currently undergoing a double-blind review process. Therefore, all information linking to persons or organizations are anonymized at present, but will be updated at the end of the review process.

***

**[1] The addRole-EA: A New Evolutionary Algorithm for the Role Mining Problem.**    
Simon Anderer, Daniel Kreppein, Bernd Scheuermann, and Sanaz Mostaghim. 2020.   
_In Proceedings of the 12th International Joint Conference on Computational Intelligence, IJCCI 2020,_   
_Budapest, Hungary, November 2-4, 2020, SCITEPRESS, 155–166._   
_[https://doi.org/10.5220/0010025401550166](https://doi.org/10.5220/0010025401550166)_
