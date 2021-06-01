All files contained in RMPlib are divided into two sections. The meta-section and the data-section. The meta-section is introduced by a # as first character in each line. The data-section contains the explicit benchmark instance data.

***

***.rmp Files***

.rmp files constitute the main files of RMPlib. The meta-section of .rmp-files includes the name of the benchmark instance, copyright terms, a short description of the syntax of the data part as well as the number of users, permissions and the underlying number of roles used for the creation of the benchmark instance, which gives an upper bound for the minimum number of roles. The data-section of .rmp files contains the user-permission assignment 𝑈𝑃𝐴, as input to role mining algorithms. Each line of the data-section represents one user 𝑢<sub>i</sub> followed by the permissions 𝑝<sub>j</sub> assigned to this user. An example of the structure of .rmp files is given in Figure 1.

![1](https://user-images.githubusercontent.com/79702835/115737040-1354b700-a38c-11eb-8788-40a6f8cb519f.JPG)

![rmp_fileformatexample](https://user-images.githubusercontent.com/79702835/120310855-2043bf00-c2d7-11eb-8d44-69fa43a0ae09.JPG)


Figure 1: .rmp file format (example).

***

***.cmpl Files***

.cmpl files extend the user-permission assignments obtained from the .rmp files by a set of compliance conflicts. At this, .rmp and .cmpl files can be combined if they coincide considering the number of permissions. An example of a .cmpl. file, is given in Figure 2. 

![2](https://user-images.githubusercontent.com/79702835/115738111-07b5c000-a38d-11eb-899a-26a95a1504e0.JPG)

Figure 2: .cmpl file format (example).

Again, the meta-section of the .cmpl-files informs about the name of the compliance file and copyright terms and gives a short description of the syntax of the data-section as well as the number of permissions and the number of compliance conflicts and severeness classes. The data-section first assigns weights to each severeness class 𝑆𝐶. In this way, weights are defined centrally and can easily be modified, if needed. Subsequently, all compliance conflicts 𝑆𝑜𝐷𝑖 are listed. Each line represents one compliance conflict, the corresponding severeness class and the concerned permissions. Compliance conflict 𝑆𝑜𝐷0 in Figure 2, for example, is assigned to severeness class 𝑆𝐶3, thus has a weight of 8, and comprises permissions 𝑝0, 𝑝4 and 𝑝6.

***

***.lic Files***

.lic files extend the user-permission assignments obtained from the .rmp files by license costs. Again, .rmp and .lic files can be combined if they coincide considering the number of permissions. An example of a .lic file is given in Figure 3.

![3](https://user-images.githubusercontent.com/79702835/115739180-fcaf5f80-a38d-11eb-8813-a5899a1e59e7.JPG)

Figure 3: .lic file format (example).

At this, the meta-section of .lic-files contains the name of the license costs file, copyright terms, a short description of the syntax of the data-section as well as the number of permissions and the number of different license categories. The data-section first assigns different prices to each license category LC. Subsequently, each permission is assigned to one license category.