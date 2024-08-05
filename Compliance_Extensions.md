One main aim of real-world role mining is to provide the means for access control and to foster compliance in IT systems. Therefore, the permission set of each user should only contain the exact amount of permissions needed to execute the user’s given tasks. Critical combinations of permissions, which would allow for known patterns of erroneous or fraudulent behavior, are identified a priori and summarized in a set of compliance conflicts. For this, Li   et al. [1] define Separation of Duty (SoD) policies as 𝑠𝑜𝑑⟨𝑃˜, 𝑚˜⟩, where 𝑃˜ ⊆ 𝑃 is the set of permissions, required to perform a sensitive task, while 𝑚˜ is the minimum number of users needed to cover all permissions contained in 𝑃˜. Based on this definition of SoD conflicts, Sanara et al. introduce the concept of Statically Mutually Exclusive Roles, resulting in so-called 𝑡-𝑚 SMER constraints. At this, a 𝑡-𝑚 SMER constraint specifies a set of 𝑚 roles, of which only less that 𝑡 roles can be assigned to the same user. In addition, approaches for the generation of such SMER-constraints and for SoD-aware role mining are presented [2]. However, in the typical SAP use cases considered, 𝑚˜ = 2 holds, such that all SoD-conflicts can be represented as set of permissions, which should not all be contained in a single user’s permission set. Furthermore, the concept of roles being mutually exclusive is weakened by the introduction of so-called severeness classes, which specify the severeness of SoD-conflicts by assigning a weight to each conflict.  Based on the definition of the RMP as matrix decomposition problem in the introduction, an SoD-conflict matrix 𝐶 ∈ {0, 1}<sup>Lxn</sup> can be introduced. At this, 𝐿 equals the total amount of SoD-conflicts and each row in 𝐶 represents one SoD-conflict, where 𝐶<sub>lj</sub> = 1 implies, that the 𝑙-th SoD-conflict contains permission 𝑝<sub>j</sub>. To further differentiate the level of severeness of SoD-conflicts, an additional weight vector 𝑤 ∈ IR<sup>L</sup> is introduced. An example of a conflict matrix 𝐶 and a corresponding weight vector 𝑤 is given in the following illustration:

![Compl_SoD-Matrix](https://user-images.githubusercontent.com/79702835/116828086-cbf4d480-ab9c-11eb-8d9f-949b9f1234f7.JPG)

Here, for example, SoD-conflict 𝑆𝑜𝐷<sub>0</sub>, which corresponds to the first line of the matrix, includes permission 𝑝<sub>0</sub>, 𝑝<sub>4</sub> and 𝑝<sub>6</sub> and is assigned a weight value of 8.  It can easily be verified whether the permission set of a user contains a given SoD-conflict, simply
by comparing the user’s permissions obtained from the 𝐷𝑈𝑃𝐴 matrix and the permissions contained in the permission set of the SoD-conflict. From this, matrix 𝛿 (𝜋) ∈ {0, 1}<sup>mxL</sup>, representing the conflicts of each user considering an RMP solution candidate 𝜋, is defined in the following:

![Matrix representing the conflicts](https://user-images.githubusercontent.com/79702835/117294231-b02a5080-ae72-11eb-8dc1-73d9c8a4e364.JPG)


From this, 𝐶𝑆 (𝜋), the so-called Compliance Score, of an RMP solution candidate 𝜋, can easily be derived and included as further objective criteria in the role mining process:

![RMP solution candidate](https://user-images.githubusercontent.com/79702835/117293995-66416a80-ae72-11eb-9b81-1854a1a39fca.JPG), 

where 1I𝐿 := (1, 1, 1, ..., 1)<sup>L</sup> is the 𝐿-dimensional all-ones vector.


***
### Description of all Compliance extension files.  

***
### CMPL_50_1.cmpl

Compatible Benchmark Instances: _PLAIN_small_01.rmp_, _PLAIN_small_02.rmp_

Number of SoD-Conflicts: 50   
Number of Permissions: 50    
Number of Severeness Classes: 5   

  
**Distribution of Length of SoD-Conflicts:**   

| Severeness Class      |   1   |   2   |   3   |   4   |   5   |   6   |   7   |   8   |   9   |   10   |  
| --------------------- |:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:------:|
|  _Non-critical_        |   0   |   1   |   1   |   0   |   0   |   0   |   0   |   0   |   0   |    0   |
|  _Low_                |   0   |   1   |   1   |   1   |   1   |   2   |   1   |   1   |   0   |    0   |
|  _Medium_             |   0   |   2   |   1   |   1   |   2   |   4   |   3   |   1   |   0   |    0   |
|  _Severe_             |   1   |   1   |   1   |   2   |   4   |   6   |   4   |   2   |   0   |    0   |
|  _Very Severe_        |   0   |   1   |   0   |   0   |   1   |   2   |   1   |   0   |   0   |    0   |
   
   
**Compatible Benchmark Instances and Compliance Score of corresponding _UPA_ matrix:**

| Benchmark Instance        |  Compliance Score   |
| ------------------------- |:-------------------:|
|  **PLAIN_small_01.rmp**   |                740  |
|  **PLAIN_small_02.rmp**   |                1876  |


***
### CMPL_50_2.cmpl

Compatible Benchmark Instances: _PLAIN_small_01.rmp_, _PLAIN_small_02.rmp_

Number of SoD-Conflicts: 50   
Number of Permissions: 50    
Number of Severeness Classes: 5


**Distribution of Length of SoD-Conflicts:** 

| Severeness Class      |   1   |   2   |   3   |   4   |   5   |   6   |   7   |   8   |   9   |   10   |  
| --------------------- |:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:------:|
|  _Non-critical_        |   1   |   1   |   1   |   1   |   1   |   1   |   1   |   1   |   1   |    1   |
|  _Low_                |   1   |   1   |   1   |   1   |   1   |   1   |   1   |   1   |   1   |    1   |
|  _Medium_             |   1   |   1   |   1   |   1   |   1   |   1   |   1   |   1   |   1   |    1   |
|  _Severe_             |   1   |   1   |   1   |   1   |   1   |   1   |   1   |   1   |   1   |    1   |
|  _Very Severe_        |   1   |   1   |   1   |   1   |   1   |   1   |   1   |   1   |   1   |    1   |


**Compatible Benchmark Instances and Compliance Score of corresponding _UPA_ matrix:**

| Benchmark Instance        |  Compliance Score   |
| ------------------------- |:-------------------:|
|  **PLAIN_small_01.rmp**   |                593  |
|  **PLAIN_small_02.rmp**   |                1729  |


***

### CMPL_100_1.cmpl

Compatible Benchmark Instances: _PLAIN_small_03.rmp_, _PLAIN_small_04.rmp_, _PLAIN_small_05.rmp_, _PLAIN_small_06.rmp_

Number of SoD-Conflicts: 50   
Number of Permissions: 100    
Number of Severeness Classes: 5


**Distribution of Length of SoD-Conflicts:** 

| Severeness Class      |   1   |   2   |   3   |   4   |   5   |   6   |   7   |   8   |   9   |   10   |  
| --------------------- |:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:------:|
|  _Non-critical_        |   0   |   1   |   1   |   0   |   0   |   0   |   0   |   0   |   0   |    0   |
|  _Low_                |   0   |   1   |   1   |   1   |   1   |   2   |   1   |   1   |   0   |    0   |
|  _Medium_             |   0   |   2   |   1   |   1   |   2   |   4   |   3   |   1   |   0   |    0   |
|  _Severe_             |   1   |   1   |   1   |   2   |   4   |   6   |   4   |   2   |   0   |    0   |
|  _Very Severe_        |   0   |   1   |   0   |   0   |   1   |   2   |   1   |   0   |   0   |    0   |


**Compatible Benchmark Instances and Compliance Score of corresponding _UPA_ matrix:**

| Benchmark Instance        |  Compliance Score   |
| ------------------------- |:-------------------:|
|  **PLAIN_small_03.rmp**   |                410  |
|  **PLAIN_small_04.rmp**   |                545  |
|  **PLAIN_small_05.rmp**   |                469  |
|  **PLAIN_small_06.rmp**   |                511  |


***


### CMPL_100_2.cmpl

Compatible Benchmark Instances: _PLAIN_small_03.rmp_, _PLAIN_small_04.rmp_, _PLAIN_small_05.rmp_, _PLAIN_small_06.rmp_

Number of SoD-Conflicts: 50   
Number of Permissions: 100    
Number of Severeness Classes: 5


**Distribution of Length of SoD-Conflicts:** 

| Severeness Class      |   1   |   2   |   3   |   4   |   5   |   6   |   7   |   8   |   9   |   10   |  
| --------------------- |:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:------:|
|  _Non-critical_        |   1   |   1   |   1   |   1   |   1   |   1   |   1   |   1   |   1   |    1   |
|  _Low_                |   1   |   1   |   1   |   1   |   1   |   1   |   1   |   1   |   1   |    1   |
|  _Medium_             |   1   |   1   |   1   |   1   |   1   |   1   |   1   |   1   |   1   |    1   |
|  _Severe_             |   1   |   1   |   1   |   1   |   1   |   1   |   1   |   1   |   1   |    1   |
|  _Very Severe_        |   1   |   1   |   1   |   1   |   1   |   1   |   1   |   1   |   1   |    1   |


**Compatible Benchmark Instances and Compliance Score of corresponding _UPA_ matrix:**

| Benchmark Instance        |  Compliance Score   |
| ------------------------- |:-------------------:|
|  **PLAIN_small_03.rmp**   |                541  |
|  **PLAIN_small_04.rmp**   |                491  |
|  **PLAIN_small_05.rmp**   |                667  |
|  **PLAIN_small_06.rmp**   |                1456  |


***


### CMPL_200_1.cmpl

Compatible Benchmark Instances: _PLAIN_small_07.rmp_, _PLAIN_small_08.rmp_

Number of SoD-Conflicts: 100   
Number of Permissions: 200    
Number of Severeness Classes: 5


**Distribution of Length of SoD-Conflicts:** 

| Severeness Class      |   1   |   2   |   3   |   4   |   5   |   6   |   7   |   8   |   9   |   10   |  
| --------------------- |:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:------:|
|  _Non-critical_        |   0   |   2   |   2   |   0   |   0   |   0   |   0   |   0   |   0   |    0   |
|  _Low_                |   0   |   2   |   2   |   2   |   2   |   4   |   2   |   2   |   0   |    0   |
|  _Medium_             |   0   |   4   |   2   |   2   |   4   |   8   |   6   |   2   |   0   |    0   |
|  _Severe_             |   2   |   2   |   2   |   4   |   8   |   12   |   8   |   4   |   0   |    0   |
|  _Very Severe_        |   0   |   2   |   0   |   0   |   2   |   4   |   2   |   0   |   0   |    0   |


**Compatible Benchmark Instances and Compliance Score of corresponding _UPA_ matrix:**

| Benchmark Instance        |  Compliance Score   |
| ------------------------- |:-------------------:|
|  **PLAIN_small_07.rmp**   |                5431  |
|  **PLAIN_small_08.rmp**   |                1647  |



***


### CMPL_200_2.cmpl

Compatible Benchmark Instances: _PLAIN_small_07.rmp_, _PLAIN_small_08.rmp_

Number of SoD-Conflicts: 100   
Number of Permissions: 200    
Number of Severeness Classes: 5


**Distribution of Length of SoD-Conflicts:** 

| Severeness Class      |   1   |   2   |   3   |   4   |   5   |   6   |   7   |   8   |   9   |   10   |  
| --------------------- |:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:------:|
|  _Non-critical_        |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |    2   |
|  _Low_                |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |    2   |
|  _Medium_             |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |    2   |
|  _Severe_             |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |    2   |
|  _Very Severe_        |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |    2   |


**Compatible Benchmark Instances and Compliance Score of corresponding _UPA_ matrix:**

| Benchmark Instance        |  Compliance Score   |
| ------------------------- |:-------------------:|
|  **PLAIN_small_07.rmp**   |                5347  |
|  **PLAIN_small_08.rmp**   |                2270  |



***


### CMPL_500_1.cmpl

Compatible Benchmark Instances: _PLAIN_medium_01.rmp_, _PLAIN_medium_02.rmp_, _PLAIN_medium_03.rmp_

Number of SoD-Conflicts: 150   
Number of Permissions: 500    
Number of Severeness Classes: 5


**Distribution of Length of SoD-Conflicts:** 

| Severeness Class      |   1   |   2   |   3   |   4   |   5   |   6   |   7   |   8   |   9   |   10   |  
| --------------------- |:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:------:|
|  _Non-critical_        |   0   |   3   |   3   |   0   |   0   |   0   |   0   |   0   |   0   |    0   |
|  _Low_                |   0   |   3   |   3   |   3   |   3   |   6   |   3   |   3   |   0   |    0   |
|  _Medium_             |   0   |   6   |   3   |   3   |   6   |   12   |   9   |   3   |   0   |    0   |
|  _Severe_             |   3   |   3   |   3   |   6   |   12   |   18   |   12   |   6   |   0   |    0   |
|  _Very Severe_        |   0   |   3   |   0   |   0   |   3   |   6   |   3   |   0   |   0   |    0   |


**Compatible Benchmark Instances and Compliance Score of corresponding _UPA_ matrix:**

| Benchmark Instance        |  Compliance Score   |
| ------------------------- |:-------------------:|
|  **PLAIN_medium_01.rmp**   |                1199  |
|  **PLAIN_medium_02.rmp**   |                2745  |
|  **PLAIN_medium_03.rmp**   |                1093  |



***


### CMPL_500_2.cmpl

Compatible Benchmark Instances: _PLAIN_medium_01.rmp_, _PLAIN_medium_02.rmp_, _PLAIN_medium_03.rmp_

Number of SoD-Conflicts: 150   
Number of Permissions: 500    
Number of Severeness Classes: 5


**Distribution of Length of SoD-Conflicts:** 

| Severeness Class      |   1   |   2   |   3   |   4   |   5   |   6   |   7   |   8   |   9   |   10   |  
| --------------------- |:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:------:|
|  _Non-critical_        |   3   |   3   |   3   |   3   |   3   |   3   |   3   |   3   |   3   |    3   |
|  _Low_                |   3   |   3   |   3   |   3   |   3   |   3   |   3   |   3   |   3   |    3   |
|  _Medium_             |   3   |   3   |   3   |   3   |   3   |   3   |   3   |   3   |   3   |    3   |
|  _Severe_             |   3   |   3   |   3   |   3   |   3   |   3   |   3   |   3   |   3   |    3   |
|  _Very Severe_        |   3   |   3   |   3   |   3   |   3   |   3   |   3   |   3   |   3   |    3   |


**Compatible Benchmark Instances and Compliance Score of corresponding _UPA_ matrix:**

| Benchmark Instance        |  Compliance Score   |
| ------------------------- |:-------------------:|
|  **PLAIN_medium_01.rmp**   |                4525  |
|  **PLAIN_medium_02.rmp**   |                8181  |
|  **PLAIN_medium_03.rmp**   |                4667  |



***


### CMPL_1000_1.cmpl

Compatible Benchmark Instances: _PLAIN_medium_04.rmp_, _PLAIN_medium_05.rmp_, _PLAIN_medium_06.rmp_, _PLAIN_large_01.rmp_, _PLAIN_large_02.rmp_, _PLAIN_large_03.rmp_

Number of SoD-Conflicts: 300   
Number of Permissions: 1000    
Number of Severeness Classes: 5


**Distribution of Length of SoD-Conflicts:** 

| Severeness Class      |   1   |   2   |   3   |   4   |   5   |   6   |   7   |   8   |   9   |   10   |  
| --------------------- |:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:------:|
|  _Non-critical_        |   0   |   6   |   6   |   0   |   0   |   0   |   0   |   0   |   0   |    0   |
|  _Low_                |   0   |   6   |   6   |   6   |   6   |   12   |   6   |   6   |   0   |    0   |
|  _Medium_             |   0   |   12   |   6   |   6   |   12   |   24   |   18   |   6   |   0   |    0   |
|  _Severe_             |   6   |   6   |   6   |   12   |   24   |   36   |   24   |   12   |   0   |    0   |
|  _Very Severe_        |   0   |   6   |   0   |   0   |   6   |   12   |   6   |   0   |   0   |    0   |


**Compatible Benchmark Instances and Compliance Score of corresponding _UPA_ matrix:**

| Benchmark Instance        |  Compliance Score   |
| ------------------------- |:-------------------:|
|  **PLAIN_medium_04.rmp**   |                2257  |
|  **PLAIN_medium_05.rmp**   |                3688  |
|  **PLAIN_medium_06.rmp**   |                3265  |
|  **PLAIN_large_01.rmp**   |                5821  |
|  **PLAIN_large_02.rmp**   |                3547  |
|  **PLAIN_large_03.rmp**   |                839  |



***


### CMPL_1000_2.cmpl

Compatible Benchmark Instances: _PLAIN_medium_04.rmp_, _PLAIN_medium_05.rmp_, _PLAIN_medium_06.rmp_, _PLAIN_large_01.rmp_, _PLAIN_large_02.rmp_, _PLAIN_large_03.rmp_

Number of SoD-Conflicts: 300   
Number of Permissions: 1000    
Number of Severeness Classes: 5


**Distribution of Length of SoD-Conflicts:** 

| Severeness Class      |   1   |   2   |   3   |   4   |   5   |   6   |   7   |   8   |   9   |   10   |  
| --------------------- |:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:------:|
|  _Non-critical_        |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |    6   |
|  _Low_                |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |    6   |
|  _Medium_             |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |    6   |
|  _Severe_             |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |    6   |
|  _Very Severe_        |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |    6   |


**Compatible Benchmark Instances and Compliance Score of corresponding _UPA_ matrix:**

| Benchmark Instance        |  Compliance Score   |
| ------------------------- |:-------------------:|
|  **PLAIN_medium_04.rmp**   |                6664  |
|  **PLAIN_medium_05.rmp**   |                10914  |
|  **PLAIN_medium_06.rmp**   |                10396  |
|  **PLAIN_large_01.rmp**   |                13209  |
|  **PLAIN_large_02.rmp**   |                8972  |
|  **PLAIN_large_03.rmp**   |                5183  |



***


### CMPL_2000_1.cmpl

Compatible Benchmark Instances: _COMP.01.1.rmp_, _COMP.01.2.rmp_, _COMP.01.3.rmp_, _COMP.01.4.rmp_

Number of SoD-Conflicts: 400   
Number of Permissions: 2000    
Number of Severeness Classes: 5


**Distribution of Length of SoD-Conflicts:** 

| Severeness Class      |   1   |   2   |   3   |   4   |   5   |   6   |   7   |   8   |   9   |   10   |  
| --------------------- |:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:------:|
|  _Non-critical_        |   0   |   8   |   4   |   0   |   0   |   0   |   0   |   0   |   0   |    0   |
|  _Low_                |   0   |   4   |   12   |   4   |   12   |   12   |   8   |   4   |   4   |    0   |
|  _Medium_             |   0   |   12   |   8   |   8   |   16   |   36   |   20   |   8   |   4   |    0   |
|  _Severe_             |   4   |   8   |   4   |   12   |   40   |   48   |   40   |   16   |   4   |    0   |
|  _Very Severe_        |   0   |   4   |   4   |   0   |   12   |   12   |   8   |   0   |   0   |    0   |


**Compatible Benchmark Instances and Compliance Score of corresponding _UPA_ matrix:**

| Benchmark Instance        |  Compliance Score   |
| ------------------------- |:-------------------:|
|  **COMP.01.1.rmp**   |                2521  |
|  **COMP.01.2.rmp**   |                2557  |
|  **COMP.01.3.rmp**   |                3461  |
|  **COMP.01.4.rmp**   |                4040  |


***


### CMPL_2000_2.cmpl

Compatible Benchmark Instances: _COMP.01.1.rmp_, _COMP.01.2.rmp_, _COMP.01.3.rmp_, _COMP.01.4.rmp_

Number of SoD-Conflicts: 400   
Number of Permissions: 2000    
Number of Severeness Classes: 5


**Distribution of Length of SoD-Conflicts:** 

| Severeness Class      |   1   |   2   |   3   |   4   |   5   |   6   |   7   |   8   |   9   |   10   |  
| --------------------- |:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:------:|
|  _Non-critical_        |   8   |   8   |   8   |   8   |   8   |   8   |   8   |   8   |   8   |    8   |
|  _Low_                |   8   |   8   |   8   |   8   |   8   |   8   |   8   |   8   |   8   |    8   |
|  _Medium_             |   8   |   8   |   8   |   8   |   8   |   8   |   8   |   8   |   8   |    8   |
|  _Severe_             |   8   |   8   |   8   |   8   |   8   |   8   |   8   |   8   |   8   |    8   |
|  _Very Severe_        |   8   |   8   |   8   |   8   |   8   |   8   |   8   |   8   |   8   |    8   |


**Compatible Benchmark Instances and Compliance Score of corresponding _UPA_ matrix:**

| Benchmark Instance        |  Compliance Score   |
| ------------------------- |:-------------------:|
|  **COMP.01.1.rmp**   |                7938  |
|  **COMP.01.2.rmp**   |                7628  |
|  **COMP.01.3.rmp**   |                7534  |
|  **COMP.01.4.rmp**   |                10692  |


***


### CMPL_5000_1.cmpl

Compatible Benchmark Instances: _PLAIN_large_04.rmp_, _PLAIN_large_05.rmp_, _PLAIN_large_06.rmp_

Number of SoD-Conflicts: 300   
Number of Permissions: 5000    
Number of Severeness Classes: 5


**Distribution of Length of SoD-Conflicts:** 

| Severeness Class      |   1   |   2   |   3   |   4   |   5   |   6   |   7   |   8   |   9   |   10   |  
| --------------------- |:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:------:|
|  _Non-critical_        |   0   |   6   |   3   |   0   |   0   |   0   |   0   |   0   |   0   |    0   |
|  _Low_                |   0   |   3   |   9   |   3   |   9   |   9   |   6   |   3   |   3   |    0   |
|  _Medium_             |   0   |   9   |   6   |   6   |   12   |   27   |   15   |   6   |   3   |    0   |
|  _Severe_             |   3   |   6   |   3   |   9   |   30   |   36   |   30   |   12   |   3   |    0   |
|  _Very Severe_        |   0   |   3   |   3   |   0   |   9   |   9   |   6   |   0   |   0   |    0   |


**Compatible Benchmark Instances and Compliance Score of corresponding _UPA_ matrix:**

| Benchmark Instance        |  Compliance Score   |
| ------------------------- |:-------------------:|
|  **PLAIN_large_04.rmp**   |                1093  |
|  **PLAIN_large_05.rmp**   |                761  |
|  **PLAIN_large_06.rmp**   |                1008  |



***


### CMPL_5000_2.cmpl

Compatible Benchmark Instances: _PLAIN_large_04.rmp_, _PLAIN_large_05.rmp_, _PLAIN_large_06.rmp_

Number of SoD-Conflicts: 300   
Number of Permissions: 5000    
Number of Severeness Classes: 5


**Distribution of Length of SoD-Conflicts:** 

| Severeness Class      |   1   |   2   |   3   |   4   |   5   |   6   |   7   |   8   |   9   |   10   |  
| --------------------- |:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:------:|
|  _Non-critical_        |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |    6   |
|  _Low_                |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |    6   |
|  _Medium_             |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |    6   |
|  _Severe_             |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |    6   |
|  _Very Severe_        |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |    6   |


**Compatible Benchmark Instances and Compliance Score of corresponding _UPA_ matrix:**

| Benchmark Instance        |  Compliance Score   |
| ------------------------- |:-------------------:|
|  **PLAIN_large_04.rmp**   |                3484  |
|  **PLAIN_large_05.rmp**   |                8345  |
|  **PLAIN_large_06.rmp**   |                3940  |



***


### CMPL_10000_1.cmpl

Compatible Benchmark Instances: _COMP.02.1.rmp_, _COMP.02.2.rmp_, _COMP.02.3.rmp_, _COMP.02.4.rmp_, _COMP.03.1.rmp_, _COMP.03.2.rmp_, _COMP.03.3.rmp_, _COMP.03.4.rmp_


Number of SoD-Conflicts: 800   
Number of Permissions: 10000    
Number of Severeness Classes: 5


**Distribution of Length of SoD-Conflicts:** 

| Severeness Class      |   1   |   2   |   3   |   4   |   5   |   6   |   7   |   8   |   9   |   10   |  
| --------------------- |:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:------:|
|  _Non-critical_        |   0   |   16   |   8   |   0   |   0   |   0   |   0   |   0   |   0   |    0   |
|  _Low_                |   0   |   8   |   24   |   8   |   24   |   24   |   16   |   8   |   8   |    0   |
|  _Medium_             |   0   |   24   |   16   |   16   |   32   |   72   |   40   |   16   |   8   |    0   |
|  _Severe_             |   8   |   16   |   8   |   24   |   80   |   96   |   80   |   32   |   8   |    0   |
|  _Very Severe_        |   0   |   8   |   8   |   0   |   24   |   24   |   16   |   0   |   0   |    0   |


**Compatible Benchmark Instances and Compliance Score of corresponding _UPA_ matrix:**

| Benchmark Instance        |  Compliance Score   |
| ------------------------- |:-------------------:|
|  **COMP.02.1.rmp**   |                4321  |
|  **COMP.02.2.rmp**   |                5385  |
|  **COMP.02.3.rmp**   |                10046  |
|  **COMP.02.4.rmp**   |                7723  |
|  **COMP.03.1.rmp**   |                12322  |
|  **COMP.03.2.rmp**   |                16981  |
|  **COMP.03.3.rmp**   |                28419  |
|  **COMP.03.4.rmp**   |                27423  |

***


### CMPL_10000_2.cmpl

Compatible Benchmark Instances: _COMP.02.1.rmp_, _COMP.02.2.rmp_, _COMP.02.3.rmp_, _COMP.02.4.rmp_, _COMP.03.1.rmp_, _COMP.03.2.rmp_, _COMP.03.3.rmp_, _COMP.03.4.rmp_


Number of SoD-Conflicts: 800   
Number of Permissions: 10000    
Number of Severeness Classes: 5


**Distribution of Length of SoD-Conflicts:** 

| Severeness Class      |   1   |   2   |   3   |   4   |   5   |   6   |   7   |   8   |   9   |   10   |  
| --------------------- |:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:------:|
|  _Non-critical_        |   16   |   16   |   16   |   16   |   16   |   16   |   16   |   16   |   16   |    16   |
|  _Low_                |   16   |   16   |   16   |   16   |   16   |   16   |   16   |   16   |   16   |    16   |
|  _Medium_             |   16   |   16   |   16   |   16   |   16   |   16   |   16   |   16   |   16   |    16   |
|  _Severe_             |   16   |   16   |   16   |   16   |   16   |   16   |   16   |   16   |   16   |    16   |
|  _Very Severe_        |   16   |   16   |   16   |   16   |   16   |   16   |   16   |   16   |   16   |    16   |


**Compatible Benchmark Instances and Compliance Score of corresponding _UPA_ matrix:**

| Benchmark Instance        |  Compliance Score   |
| ------------------------- |:-------------------:|
|  **COMP.02.1.rmp**   |                16333  |
|  **COMP.02.2.rmp**   |                22842  |
|  **COMP.02.3.rmp**   |                26908  |
|  **COMP.02.4.rmp**   |                30128  |
|  **COMP.03.1.rmp**   |                44479  |
|  **COMP.03.2.rmp**   |                51750  |
|  **COMP.03.3.rmp**   |                71420  |
|  **COMP.03.4.rmp**   |                96242  |

***


### CMPL_20000_1.cmpl

Compatible Benchmark Instances: _COMP.04.1.rmp_, _COMP.04.2.rmp_, _COMP.04.3.rmp_, _COMP.04.4.rmp_

Number of SoD-Conflicts: 1200   
Number of Permissions: 20000    
Number of Severeness Classes: 5


**Distribution of Length of SoD-Conflicts:** 

| Severeness Class      |   1   |   2   |   3   |   4   |   5   |   6   |   7   |   8   |   9   |   10   |  
| --------------------- |:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:------:|
|  _Non-critical_        |   0   |   20   |   12   |   4   |   4   |   0   |   0   |   0   |   0   |    0   |
|  _Low_                |   0   |   16   |   32   |   16   |   36   |   40   |   20   |   16   |   12   |    4   |
|  _Medium_             |   4   |   40   |   24   |   20   |   48   |   108   |   64   |   20   |   8   |    0   |
|  _Severe_             |   16   |   20   |   16   |   40   |   108   |   140   |   108   |   44   |   12   |    0   |
|  _Very Severe_        |   4   |   16   |   8   |   4   |   32   |   40   |   20   |   4   |   0   |    0   |


**Compatible Benchmark Instances and Compliance Score of corresponding _UPA_ matrix:**

| Benchmark Instance        |  Compliance Score   |
| ------------------------- |:-------------------:|
|  **COMP.04.1.rmp**   |                9233  |
|  **COMP.04.2.rmp**   |                8767  |
|  **COMP.04.3.rmp**   |                11480  |
|  **COMP.04.4.rmp**   |                13312  |


***


### CMPL_20000_2.cmpl

Compatible Benchmark Instances: _COMP.04.1.rmp_, _COMP.04.2.rmp_, _COMP.04.3.rmp_, _COMP.04.4.rmp_

Number of SoD-Conflicts: 1200   
Number of Permissions: 20000    
Number of Severeness Classes: 5


**Distribution of Length of SoD-Conflicts:** 

| Severeness Class      |   1   |   2   |   3   |   4   |   5   |   6   |   7   |   8   |   9   |   10   |  
| --------------------- |:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:------:|
|  _Non-critical_        |   24   |   24   |   24   |   24   |   24   |   24   |   24   |   24   |   24   |    24   |
|  _Low_                |   24   |   24   |   24   |   24   |   24   |   24   |   24   |   24   |   24   |    24   |
|  _Medium_             |   24   |   24   |   24   |   24   |   24   |   24   |   24   |   24   |   24   |    24   |
|  _Severe_             |   24   |   24   |   24   |   24   |   24   |   24   |   24   |   24   |   24   |    24   |
|  _Very Severe_        |   24   |   24   |   24   |   24   |   24   |   24   |   24   |   24   |   24   |    24   |


**Compatible Benchmark Instances and Compliance Score of corresponding _UPA_ matrix:**

| Benchmark Instance        |  Compliance Score   |
| ------------------------- |:-------------------:|
|  **COMP.04.1.rmp**   |                29179  |
|  **COMP.04.2.rmp**   |                30215  |
|  **COMP.04.3.rmp**   |                39943  |
|  **COMP.04.4.rmp**   |                48640  |




***


[1] Ninghui Li, Mahesh V. Tripunitara, and Ziad Bizri. 2007.    
**On Mutually Exclusive Roles and Separation-of-Duty.**    
_In: ACM Trans. Inf. Syst. Secur. 10, 2 (May 2007), 5–es._   
_https://doi.org/10.1145/1237500.1237501_   

[2] Prasuna Sarana, Arindam Roy, Shamik Sural, Jaideep Vaidya, and Vijayalakshmi Atluri. 2015.    
**Role Mining in the Presence of Separation of Duty Constraints.**   
_In: Proceedings of the 11th International Conference on Information Systems Security - Volume 9478 (Kolkata, India) (ICISS 2015)._    
_Springer-Verlag, Berlin, Heidelberg, 98–117._   
_https://doi.org/10.1007/978-3-319-26961-0_7_   
***