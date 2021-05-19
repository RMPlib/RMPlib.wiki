The analysis of the permission data provided by SAP ERP customers of a German company indicates, that certain patterns can be identified in industrial 𝑈𝑃𝐴 matrices. Figure 1 shows an example of the 𝑈𝑃𝐴 matrix of a customer with around 10,000 users and over 5 million permissions before the application of a clustering procedure. Each black dot represents a permission 𝑝<sub>j</sub> assigned to user 𝑢<sub>i</sub> , this means 𝑈𝑃𝐴<sub>ij</sub> = 1.

![COMP_Exemplary customer UPA matrix before clustering](https://user-images.githubusercontent.com/79702835/118308823-b365b200-b4ec-11eb-847b-348d574426b4.JPG)

***Figure 1: Exemplary customer UPA matrix before clustering.***


Figure 2 shows the same 𝑈𝑃𝐴 matrix after the reordering of rows and columns during the clustering procedure. While the 𝑈𝑃𝐴 matrix before clustering already suggests the existence of certain patterns underlying its distribution, the clustering procedure reveals a distinct block structure. Closer examination of the nature of this block structure shows, that the majority of permissions can be uniquely assigned to functional areas of the ERP system. This complies with the methodology of SAP, where permissions belong to functional areas - so-called components - of the SAP system (e.g. accounting, sales and distribution, controlling etc.)

![COMP_The same UPA matrix after clustering](https://user-images.githubusercontent.com/79702835/118309392-7cdc6700-b4ed-11eb-9ef7-7d41671925cf.JPG)

***Figure 2: The same UPA matrix after clustering.***
   
RMPlib provides a further set of instances, called the COMP_x benchmark, which allows to mine for roles in component-dependent permissions. On this basis, roles can be created whose permissions are all assigned to the same component. Hence, the resulting role can also be assigned to the corresponding component. Now, if users were only assigned roles that belong to the same component, the resulting matrix would have strict block structure. Since in practice there are usually users with permissions spreading across several areas of the organization (e.g. managers), users can be assigned roles belonging to different components. In order to consider this spread feature in RMPlib, the COMP_x benchmark inserts two parameters 𝜎<sub>UA</sub>, 𝜎<sub>PA</sub> ∈ [0, 1] to allow for noise in permission-to-role-assignments 𝑃𝐴 and role-to-user-assignments 𝑈𝐴. In addition, there are usually a few users, such as administrators, who are assigned permissions across the entire permission spectrum, and therefore cannot be assigned to any specific component (see users at the bottom of Figure 3). For this purpose, the 𝑈𝐴 matrices, underlying the instances of the COMP_x benchmark, are extended by a small number of admin-users whose roles cover all components.

***Creation of the PA Matrix***

In a first step, to generate the 𝑃𝐴 matrix, roles can be created randomly with consideration of the desired 𝑃𝐴 component densities 𝜌<sub>PA</sub>, 𝑐<sub>i</sub> and the given component assignments. This results in roles, that either contain only permissions belonging to exactly one component (𝜎<sub>PA</sub> = 0) or roles, whose permission set is centered in one component with a small amount of outlier permissions belonging to other components (𝜎<sub>PA</sub> > 0). In both cases, each of the resulting roles, which form the 𝑃𝐴 matrix, is assigned to the component, that, in comparison, contains the most of its permissions.

***Creation of the UA Matrix***

In a second step, to generate the 𝑈𝐴 matrix, the same methodology is applied at user level. Each user is assigned random roles basedon the desired 𝑈𝐴 component densities 𝜌<sub>UA</sub>,𝑐<sub>i</sub> . Again, a user is either assigned only roles, that strictly belong to a limited amount of components (𝜎<sub>UA</sub> = 0) or a small amount of roles from other components are admitted (𝜎<sub>UA</sub> > 0) to include noise. Additionally, a small number of admin-users is added to the 𝑈𝐴 matrix. These users are assigned a random selection of all roles in the 𝑃𝐴 matrix based on the desired admin density 𝜌<sub>UA</sub>,𝑎𝑑𝑚𝑖𝑛.

***Creation of the UPA Matrix***

The creation of benchmark instances is again conducted by Boolean matrix multiplication. Depending on the values of the two noise parameters, the obtained benchmark instances can vary from dispersed matrices (𝜎<sub>UA</sub> > 0 ∧ 𝜎<sub>PA</sub> > 0) to partitionable matrices (𝜎<sub>UA</sub> = 0 ∧ 𝜎<sub>PA</sub> = 0). Especially the latter case motivates the use of clustering and partitioning techniques before the actual role mining, as the 𝑈𝑃𝐴 matrix can be partitioned into independent sub-problems.

***

### COMP_x instances

The COMP_x Benchmark instances are created based on UA and PA matrices, that range from 1000 to 10000 users, 400 to 3500 roles and from 2000 to 20000 permissions. An overview on the specific instances, the underlying UA and PA densities and the actual density of the resulting UPA matrix are given in the following Table:

| Benchmark Instance|   #Users  | #Permissions | #Roles  | #Components  | sigma_UA |   sigma_PA  | rho_UPA  |  
| ----------------- |:---------:|:------------:|:-------:|:-------:|:------:|:---------:|:--------:|
| **COMP_01.1.rmp** |      1000 |          2000 |    400 |    5    |  0.0   |    0.0    |   0.0246 |
| **COMP_01.2.rmp** |      1000 |          2000 |    400 |    5    |  0.005 |    0.0    |   0.0303 |
| **COMP_01.3.rmp** |      1000 |          2000 |    400 |    5    |  0.0   |    0.001  |   0.0285 |
| **COMP_01.4.rmp** |      1000 |          2000 |    400 |    5    |  0.005 |    0.001  |   0.0351 |
| **COMP_02.1.rmp** |      5000 |         10000 |   2000 |    7    |  0.0   |    0.0    |   0.0056 |
| **COMP_02.2.rmp** |      5000 |         10000 |   2000 |    7    |  0.001 |    0.0    |   0.0067 |
| **COMP_02.3.rmp** |      5000 |         10000 |   2000 |    7    |  0.0   |    0.0005 |   0.0082 |
| **COMP_02.4.rmp** |      5000 |         10000 |   2000 |    7    |  0.001 |    0.0005 |   0.0099 |
| **COMP_03.1.rmp** |     10000 |         10000 |   3000 |   10    |  0.0   |    0.0    |   0.0065 |
| **COMP_03.2.rmp** |     10000 |         10000 |   3000 |   10    |  0.001 |    0.0    |   0.0081 |
| **COMP_03.3.rmp** |     10000 |         10000 |   3000 |   10    |  0.0   |    0.0005 |   0.0105 |
| **COMP_03.4.rmp** |     10000 |         10000 |   3000 |   10    |  0.001 |    0.0005 |   0.0133 |
| **COMP_04.1.rmp** |     10000 |         20000 |   3500 |   10    |  0.5   |    0.0    |   0.0029 |
| **COMP_04.2.rmp** |     10000 |         20000 |   3500 |   10    |  0.0005|    0.0    |   0.0033 |
| **COMP_04.3.rmp** |     10000 |         20000 |   3500 |   10    |  0.5   |    0.0001 |   0.0036 |
| **COMP_04.4.rmp** |     10000 |         20000 |   3500 |   10    |  0.0005|    0.0001 |   0.0042 |



***

### Results after Pre-Processing

To evaluate the created benchmark instances, four pre-processing steps, in which redundant information is removed from the UPA matrix of the benchmark instance, are conducted to reduce the problem size. Subsequently, the optimization gap Delta, which denotes the difference between the minimum of the two trivial solutions of the Role Mining Problem (which equal the number of roles and the number of permissions after reduction) and the role bound (given by the underlying number of roles used for the creation of the benchmark instance, which serves as an natural upper bound to the minimum number of roles), is calculated. The results are presented in this Table:

| Benchmark Instance     |     #Users| #Permissions | rho_UPA | Role Bound | Delta |    
| ---------------------- |:---------:|:------------:|:-------:|:----------:|:-----:|
|   **COMP_01.1.rmp**    |       991 |         1353 |  0.0332 |        400 |   591 |
|   **COMP_01.2.rmp**    |       999 |         1353 |  0.0406 |        400 |   599 |
|   **COMP_01.3.rmp**    |       991 |         1491 |  0.0359 |        400 |   591 |
|   **COMP_01.4.rmp**    |       999 |         1491 |  0.0439 |        400 |   599 |
|   **COMP_02.1.rmp**    |      4957 |         5804 |  0.0084 |       2000 |  2957 |
|   **COMP_02.2.rmp**    |      4997 |         5804 |  0.0100 |       2000 |  2997 |
|   **COMP_02.3.rmp**    |      4961 |         7801 |  0.0101 |       2000 |  2961 |
|   **COMP_02.4.rmp**    |      4997 |         7801 |  0.0120 |       2000 |  2997 |
|   **COMP_03.1.rmp**    |      9935 |         6827 |  0.0088 |       3000 |  3827 |
|   **COMP_03.2.rmp**    |      9998 |         6827 |  0.0110 |       3000 |  3827 |
|   **COMP_03.3.rmp**    |      9940 |         9110 |  0.0115 |       3000 |  6110 |
|   **COMP_03.4.rmp**    |      9998 |         9110 |  0.0144 |       3000 |  6110 |
|   **COMP_04.1.rmp**    |      9969 |         8790 |  0.0052 |       3500 |  5290 |
|   **COMP_04.2.rmp**    |      9997 |         8790 |  0.0061 |       3500 |  5290 |
|   **COMP_04.3.rmp**    |      9971 |        10844 |  0.0057 |       3500 |  6471 |
|   **COMP_04.4.rmp**    |      9997 |        10844 |  0.0067 |       3500 |  6471 |

***
### COMP_01.x.rmp

| Component       |     #Users| #Permissions | #Roles |  rho_{UA,c_i} | rho_{PA,c_i} |   
| --------------- |:---------:|:------------:|:------:|:-------------:|:------------:|
|  _Component 1_  |       500 |        1,000 |    200 |         0.025 |        0.01  |
|  _Component 2_  |       200 |          400 |     80 |         0.05  |        0.02  |
|  _Component 3_  |       150 |          300 |     60 |         0.1   |        0.025 |
|  _Component 4_  |       100 |          200 |     40 |         0.1   |        0.05  |
|  _Component 5_  |        40 |          100 |     20 |         0.2   |        0.05  |
|  _Admin Users_  |        10 |              |        |         0.3   |              |

***
