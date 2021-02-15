### The UPA_small instances

The UPA_small Benchmark instances are created based on UA and PA matrices, that range from 50 to 100 users, 25 to 50 roles and from 50 to 200 permissions. An overview on the specific instances, the underlying UA and PA densities and the actual density of the resulting UPA matrix is given in Table 1:

| Benchmarks            |      Users| Permissions | Roles | rho_UA | rho_PA | rho_UPA |  
| --------------------- |:---------:|:-----------:|:-----:|:------:|:------:|:-------:|
| **UPA_small_01.rmp**   |        50 |          50 |    25 |    0.1 |    0.1 |   0.240 |
| **UPA_small_02.rmp**   |        50 |          50 |    25 |    0.2 |    0.1 |   0.433 |
| **UPA_small_03.rmp**   |        50 |         100 |    25 |    0.1 |    0.1 |   0.274 |
| **UPA_small_04.rmp**   |        50 |         100 |    25 |    0.2 |    0.1 |   0.386 |
| **UPA_small_05.rmp**   |       100 |         100 |    50 |   0.05 |   0.05 |   0.137 |
| **UPA_small_06.rmp**   |       100 |         100 |    50 |    0.1 |   0.05 |   0.216 |
| **UPA_small_07.rmp**   |       100 |         200 |    30 |    0.3 |    0.1 |   0.469 |
| **UPA_small_08.rmp**   |       100 |         200 |    50 |    0.1 |   0.05 |   0.221 |


***

### Results after Pre-Processing

To evaluate the created Benchmark instances, four Pre-Processing steps, in which redundant information is removed from the UPA matrix of the benchmark instance, are conducted to reduce the problem size. Subsequently, the optimization gap Delta, which denotes the difference between the minimum of the two trivial solutions of the Role Mining Problem (which equal the number of roles and the number of permissions after reduction) and the Role Bound (given by the underlying number of roles used for the creation of the benchmark instance, which serves as an natural upper bound to the minimum number of roles), is calculated. The results are presented in Table 2:

| Benchmarks            |      Users| Permissions | rho_UPA | Role Bound | Delta |    
| --------------------- |:---------:|:-----------:|:-------:|:----------:|:-----:|
| **UPA_small_01.rmp**   |        46 |          41 |   0.282 |         25 |    16 |
| **UPA_small_02.rmp**   |        50 |          47 |   0.458 |         25 |    22 |
| **UPA_small_03.rmp**   |        45 |          89 |   0.310 |         25 |    20 |
| **UPA_small_04.rmp**   |        49 |          78 |   0.457 |         25 |    24 |
| **UPA_small_05.rmp**   |        95 |          90 |   0.153 |         50 |    40 |
| **UPA_small_06.rmp**   |       100 |          88 |   0.241 |         50 |    38 |
| **UPA_small_07.rmp**   |        99 |         177 |   0.512 |         30 |    69 |
| **UPA_small_08.rmp**   |       100 |         173 |   0.249 |         50 |    50 |


***
### Best Solutions found
Table 3 presents the current best solutions of each benchmark found for the Basic Role Mining Problem.   
It is continuously updated, whenever new best solutions are reported:

| Benchmarks            | Role Bound | Best Solution found |    
| --------------------- |:----------:|:-------------------:|
| **UPA_small_01.rmp**   |         25 |                  24 |
| **UPA_small_02.rmp**   |         25 |                  29 |
| **UPA_small_03.rmp**   |         25 |                  31 |
| **UPA_small_04.rmp**   |         25 |                  34 |
| **UPA_small_05.rmp**   |         50 |                  51 |
| **UPA_small_06.rmp**   |         50 |                  63 |
| **UPA_small_07.rmp**   |         30 |                  84 |
| **UPA_small_08.rmp**   |         50 |                  65 |

***
