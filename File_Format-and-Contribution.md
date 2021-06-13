### File-Format

All files contained in RMPlib are divided into two sections. The meta-section and the data-section. The meta-section is introduced by a # as first character in each line. The data-section contains the explicit benchmark instance data.

***

***.rmp Files***

.rmp files constitute the main files of RMPlib. The meta-section of .rmp-files includes the name of the benchmark instance, copyright terms, a short description of the syntax of the data part as well as the number of users, permissions and the underlying number of roles used for the creation of the benchmark instance, which gives an upper bound for the minimum number of roles. The data-section of .rmp files contains the user-permission assignment 𝑈𝑃𝐴, as input to role mining algorithms. Each line of the data-section represents one user 𝑢<sub>i</sub> followed by the permissions 𝑝<sub>j</sub> assigned to this user. An example of the structure of .rmp files is given in Figure 1.

![rmp_fileformatexample](https://user-images.githubusercontent.com/79702835/120310855-2043bf00-c2d7-11eb-8d44-69fa43a0ae09.JPG)


Figure 1: .rmp file format (example).

***

***.cmpl Files***

.cmpl files extend the user-permission assignments obtained from the .rmp files by a set of compliance conflicts. At this, .rmp and .cmpl files can be combined if they coincide considering the number of permissions. An example of a .cmpl. file, is given in Figure 2. 

![CMPL_fileformatexample](https://user-images.githubusercontent.com/79702835/120311159-74e73a00-c2d7-11eb-914e-0ab776d0d80e.JPG)

Figure 2: .cmpl file format (example).

Again, the meta-section of the .cmpl-files informs about the name of the compliance file and copyright terms and gives a short description of the syntax of the data-section as well as the number of permissions and the number of compliance conflicts and severeness classes. The data-section first assigns weights to each severeness class 𝑆𝐶. In this way, weights are defined centrally and can easily be modified, if needed. Subsequently, all compliance conflicts 𝑆𝑜𝐷<sub>0</sub> are listed. Each line represents one compliance conflict, the corresponding severeness class and the concerned permissions. Compliance conflict 𝑆𝑜𝐷<sub>0</sub> in Figure 2, for example, is assigned to severeness class 𝑆𝐶<sub>3</sub>, thus has a weight of 8, and comprises permissions 𝑝<sub>0</sub>, 𝑝<sub>4</sub> and 𝑝<sub>6</sub>.

***

***.lic Files***

.lic files extend the user-permission assignments obtained from the .rmp files by license costs. Again, .rmp and .lic files can be combined if they coincide considering the number of permissions. An example of a .lic file is given in Figure 3.

![LIC_fileformatexample](https://user-images.githubusercontent.com/79702835/120311948-6b120680-c2d8-11eb-95df-59dd4752ea84.JPG)

Figure 3: .lic file format (example).

At this, the meta-section of .lic-files contains the name of the license costs file, copyright terms, a short description of the syntax of the data-section as well as the number of permissions and the number of different license categories. The data-section first assigns different prices to each license category LC. Subsequently, each permission is assigned to one license category.

***

### Contribution

As RMPlib was designed as open access library, contributions containing new best solutions for the benchmark instances of RMPlib or contributions containing new benchmark instances, preferably taken from real-world use cases or extensions and instances applicable for other variants of the RMP are strongly encouraged. Scientists and practitioners, who want to contribute to RMPlib, are invited to review the possibilities of participation and contribution specified in the following.

As it is explained in the FAQs please contact first: xxxxxxxxxx@yyyyyyyyyy.xy if you want to contribute to the RMPlib.

***

***Upload***

First of all, you need your code as text-file or as one of the file formats which are explained above. Then there are basically two possibilities to put your own code in GitHub.
1. On the one hand you can upload it over the pull-down menu "Add file" and click then on "Upload files" as it is shown in figure 4.

![Upload](https://user-images.githubusercontent.com/79702835/121808536-419e9680-cc59-11eb-9832-e342660335fa.JPG)
Figure 4: Upload via Drag-and-Drop

After that, you put your file in the red highlighted field via Drag-and-Drop, which is shown in figure 5. You can add additional information and commit it by clicking on the green button.

![Upload_DragandDrop](https://user-images.githubusercontent.com/79702835/121809245-5f212f80-cc5c-11eb-8fab-ddf703c5edf3.JPG)
Figure 5: Upload via Drag-and-Drop


2. On the other hand, it is also possible to create a new empty folder, edit it and put the code there via Copy-and-Paste (Figure 6).

![Upload_CopyandPaste](https://user-images.githubusercontent.com/79702835/121809748-56c9f400-cc5e-11eb-8d40-9a5339469b41.JPG)
Figure 6: Upload via Copy-and-Paste

***

***Solutions***

In the following it is explained, how the uploaded solutions should look like. The UA- and PA-matrices have to be uploaded into two seperate folders. As already explained in the File-Format section, all files contained in RMPlib are divided into two sections. The meta-section and the data-section. The meta-section is introduced by a # as first character in each line. The data-section contains the explicit benchmark instance data.

In the meta-section, the name of the benchmark instance is mentioned firstly. Then there should be included copyright terms and a short description of the syntax of the data part. 

***UA-matrix***

If you upload an UA-matrix, there should also be the number of users and roles in the meta-section.
The data-section contains the user-role assignment 𝑈𝐴. The lines in this section aren't introduced by a # as first character.
Each line of the data-section represents one user 𝑢<sub>i</sub> followed by the roles r<sub>j</sub> assigned to this user. An example of the structure of this files is given in Figure 7.

![UA_example](https://user-images.githubusercontent.com/79702835/121812261-7d405d00-cc67-11eb-8119-e8709be9a28c.JPG)
Figure 7: UA-matrix (example)

***PA-matrix***

If you upload an PA-matrix, there should also be the number of permissions and roles in the meta-section.
The data-section contains the permission-role assignment P𝐴. The lines in this section aren't introduced by a # as first character.
Each line of the data-section represents one role r<sub>i</sub> followed by the permissions p<sub>j</sub> assigned to this role. An example of the structure of this files is given in Figure 8.

![PA_example](https://user-images.githubusercontent.com/79702835/121812712-44a18300-cc69-11eb-92b8-6990522c4d56.JPG)
Figure 8: PA-matrix (example)
