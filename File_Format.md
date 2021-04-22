All files contained in RMPlib are divided into two sections. The meta-section and the data-section. The meta-section is introduced by a # as first character in each line. The data-section contains the explicit benchmark instance data.

***

***.rmp Files***

.rmp files constitute the main files of RMPlib. The meta-section of .rmp-files includes the name of the benchmark instance, copyright terms, a short description of the syntax of the data part as well as the number of users, permissions and the underlying number of roles used for the creation of the benchmark instance, which gives an upper bound for the minimum number of roles. The data-section of .rmp files contains the user-permission assignment 𝑈𝑃𝐴, as input to role mining algorithms. Each line of the data-section represents one user 𝑢𝑖 followed by the permissions 𝑝𝑗 assigned to this user. An example of the structure of .rmp files is given in Figure 1.

![1](https://user-images.githubusercontent.com/79702835/115737040-1354b700-a38c-11eb-8788-40a6f8cb519f.JPG)

Figure 1: .rmp file format (example).

***

***.cmpl Files***

.cmpl files extend the user-permission assignments obtained from the .rmp files by a set of compliance conflicts. At this, .rmp and .cmpl files can be combined if they coincide considering the number of permissions. An example of a .cmpl. file, which corresponds to the conflict matrix 𝐶 and the weight vector 𝑤 introduced in Equation (4) (see Section 6.1), is given in Figure 2. Again, the meta-section of the .cmpl-files informs about the name of the compliance file and copyright terms and gives a short description of the syntax of the data-section as well as the number of permissions and the number of compliance conflicts and severeness classes. The data-section first assigns weights to each severeness.

![2](https://user-images.githubusercontent.com/79702835/115738111-07b5c000-a38d-11eb-899a-26a95a1504e0.JPG)

Figure 2: .cmpl file format (example).

