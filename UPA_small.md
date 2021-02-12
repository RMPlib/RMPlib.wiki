### The UPA_small instances

The UPA_small Benchmark instances are created based on UA and PA matrices, that range from 50 to 100 users and from 50 to 200 permissions. An overview on the specific instances is given in Table 1.

| Benchmarks            |      Users| Permissions | Roles | rho_UA | rho_PA | rho_UPA |  
| --------------------- |:---------:|:-----------:|:-----:|:------:|:------:|:-------:|
| **UPA_small_1.rmp**   |        50 |          50 |    25 |    0.1 |    0.1 |   0.240 |
| **UPA_small_2.rmp**   |        50 |          50 |    25 |    0.2 |    0.1 |   0.433 |
| **UPA_small_3.rmp**   |        50 |         100 |    25 |    0.1 |    0.1 |   0.274 |
| **UPA_small_4.rmp**   |        50 |         100 |    25 |    0.2 |    0.1 |   0.386 |
| **UPA_small_5.rmp**   |       100 |         100 |    50 |   0.05 |   0.05 |   0.137 |
| **UPA_small_6.rmp**   |       100 |         100 |    50 |    0.1 |   0.05 |   0.216 |
| **UPA_small_7.rmp**   |       100 |         200 |    30 |    0.3 |    0.1 |   0.469 |
| **UPA_small_8.rmp**   |       100 |         200 |    50 |    0.1 |   0.05 |   0.221 |
Table 1

***

### Results after Pre-Processing

To evaluate the Benchmark instances, four Pre-Processing steps are conducted, ich which redundant information is removed from the UPA matrix of the benchmark instance. Subsequently, the optimization gap Delta, which denotes the difference between the two trivial solutions of the Role minig Problem and the Role Bound given by the underlying number of roles used for the creation of the benchmark is calculated. The results are presented in table 2


The results obtained from the four Pre-Processing steps, as well as the optimization gap... is presented in Table 2:


| Benchmarks            |      Users| Permissions | rho_UPA | Role bound | Delta |    
| --------------------- |:---------:|:-----------:|:-------:|:----------:|:-----:|
| **UPA_small_1.rmp**   |        46 |          41 |   0.282 |         25 |    16 |
| **UPA_small_2.rmp**   |        50 |          47 |   0.458 |         25 |    22 |
| **UPA_small_3.rmp**   |        45 |          89 |   0.310 |         25 |    20 |
| **UPA_small_4.rmp**   |        49 |          78 |   0.457 |         25 |    24 |
| **UPA_small_5.rmp**   |        95 |          90 |   0.153 |         50 |    40 |
| **UPA_small_6.rmp**   |       100 |          88 |   0.241 |         50 |    38 |
| **UPA_small_7.rmp**   |        99 |         177 |   0.512 |         30 |    69 |
| **UPA_small_8.rmp**   |       100 |         173 |   0.249 |         50 |    50 |
Table 2

***
### Best Solutions found
This Table presents the current best solutions found for the Basic Role Mining Problem and is continuously updated:

| Benchmarks            | Role Bound | Best Solution found |    
| --------------------- |:----------:|:-------------------:|
| **UPA_small_1.rmp**   |         25 |                  24 |
| **UPA_small_2.rmp**   |         25 |                  29 |
| **UPA_small_3.rmp**   |         25 |                  31 |
| **UPA_small_4.rmp**   |         25 |                  34 |
| **UPA_small_5.rmp**   |         50 |                  51 |
| **UPA_small_6.rmp**   |         50 |                  63 |
| **UPA_small_7.rmp**   |         30 |                  84 |
| **UPA_small_8.rmp**   |         50 |                  65 |

