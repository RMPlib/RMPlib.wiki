This work is currently undergoing a double-blind review process. Therefore, all information linking to persons or organizations are anonymized at present, but will be updated at the end of the review process.

***

### PLAIN_large instances

The PLAIN_large Benchmark instances are created based on UA and PA matrices, that have 1000 users and range from 250 to 500 roles and from 1000 to 5000 permissions. An overview on the specific instances, the underlying UA and PA densities and the actual density of the resulting UPA matrix are given in the following Table:

| Benchmark Instance     |      #Users| #Permissions | #Roles  |  rho_UA  |  rho_PA  | rho_UPA |  
| ---------------------- |:----------:|:------------:|:-------:|:--------:|:--------:|:-------:|
| **PLAIN_large_01.rmp** |       1000 |         1000 |     250 |    0.025 |   0.01   |   0.060 |
| **PLAIN_large_02.rmp** |       1000 |         1000 |     500 |    0.01  |   0.01   |   0.050 |
| **PLAIN_large_03.rmp** |       1000 |         1000 |     500 |    0.01  |   0.005  |   0.024 |
| **PLAIN_large_04.rmp** |       1000 |         5000 |     400 |    0.0125|   0.003  |   0.015 |
| **PLAIN_large_05.rmp** |       1000 |         5000 |     400 |    0.025 |   0.003  |   0.030 |
| **PLAIN_large_06.rmp** |       1000 |         5000 |     500 |    0.01  |   0.0025 |   0.013 |


***

### Results after Pre-Processing

To evaluate the created benchmark instances, four pre-processing steps, in which redundant information is removed from the UPA matrix of the benchmark instance, are conducted to reduce the problem size. Subsequently, the optimization gap Delta, which denotes the difference between the minimum of the two trivial solutions of the Role Mining Problem (which equal the number of roles and the number of permissions after reduction) and the role bound (given by the underlying number of roles used for the creation of the benchmark instance, which serves as an natural upper bound to the minimum number of roles), is calculated. The results are presented in this Table:

| Benchmark Instance     |     #Users| #Permissions | rho_UPA | Role Bound | Delta |    
| ---------------------- |:---------:|:------------:|:-------:|:----------:|:-----:|
| **PLAIN_large_01.rmp** |       999 |          843 |   0.070 |        250 |   593 |
| **PLAIN_large_02.rmp** |       998 |          993 |   0.050 |        500 |   493 |
| **PLAIN_large_03.rmp** |       999 |          865 |   0.027 |        500 |   365 |
| **PLAIN_large_04.rmp** |       999 |         2029 |   0.028 |        400 |   599 |
| **PLAIN_large_05.rmp** |      1000 |         2108 |   0.053 |        400 |   600 |
| **PLAIN_large_06.rmp** |       999 |         2229 |   0.022 |        500 |   499 |


***
### Best Solutions found
This Table presents the currently best known solution qualities for each benchmark for the Basic Role Mining Problem.   
It is continuously updated, whenever new best solutions are reported:

| Benchmark Instance     | Role Bound | Best* | Solution Method | Link to Solution |   
| ---------------------- |:----------:|:-----:|:---------------:|:----------------:| 
| **PLAIN_large_01.rmp** |        250 |   527 | addRole-EA [1]  | _[UA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_large/PLAIN_large_01/PLAIN_large_01_UA)_, _[PA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_large/PLAIN_large_01/PLAIN_large_01_PA)_  |
| **PLAIN_large_02.rmp** |        500 |   993 | addRole-EA [1]  | _[UA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_large/PLAIN_large_02/PLAIN_large_02_UA)_, _[PA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_large/PLAIN_large_02/PLAIN_large_02_PA)_  |
| **PLAIN_large_03.rmp** |        500 |   789 | addRole-EA [1]  | _[UA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_large/PLAIN_large_03/PLAIN_large_03_UA)_, _[PA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_large/PLAIN_large_03/PLAIN_large_03_PA)_  |
| **PLAIN_large_04.rmp** |        400 |   433 | addRole-EA [1]  | _[UA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_large/PLAIN_large_04/PLAIN_large_04_UA)_, _[PA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_large/PLAIN_large_04/PLAIN_large_04_PA)_  |
| **PLAIN_large_05.rmp** |        400 | 1,000 | addRole-EA [1]  | _[UA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_large/PLAIN_large_05/PLAIN_large_05_UA)_, _[PA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_large/PLAIN_large_05/PLAIN_large_05_PA)_  |
| **PLAIN_large_06.rmp** |        500 |   529 | addRole-EA [1]  | _[UA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_large/PLAIN_large_06/PLAIN_large_06_UA)_, _[PA](https://github.com/RMPlib/RMPlib/blob/main/misc/Solution/PLAIN_large/PLAIN_large_06/PLAIN_large_06_PA)_  |


*Minimum number of roles (best solution quality found so far).




***


This work is currently undergoing a double-blind review process. Therefore, all information linking to persons or organizations are anonymized at present, but will be updated at the end of the review process.

***

**[1] The addRole-EA: A New Evolutionary Algorithm for the Role Mining Problem.**    
Simon Anderer, Daniel Kreppein, Bernd Scheuermann, and Sanaz Mostaghim. 2020.   
_In Proceedings of the 12th International Joint Conference on Computational Intelligence, IJCCI 2020,_   
_Budapest, Hungary, November 2-4, 2020, SCITEPRESS, 155–166._   
_[https://doi.org/10.5220/0010025401550166](https://doi.org/10.5220/0010025401550166)_
