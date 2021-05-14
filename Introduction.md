Role Based Access Control is a widely spread concept in cyber security. Thus, the (NP-complete) Role Mining Problem (RMP), which consists of finding an optimal set of roles and a corresponding assignment of those roles to users, is of great scientific interest. Over the last years, different algorithms have been developed to search for good solutions to the RMP. However, conclusive benchmarks for thorough comparison of the developed methods are rarely known. This platform is a library for the Role Mining Problem, containing a set of new industry-oriented benchmark instances partly taken from real-world use cases, partly created synthetically.

***

***The Role Mining Problem***

This platform introduces the RMP as binary matrix decomposition problem, using the following definitions:

• 𝑈 = {𝑢<sub>1</sub>, 𝑢<sub>2</sub>, ..., 𝑢<sub>m</sub>} a set of 𝑚 = |𝑈 | users

• 𝑃 = {𝑝<sub>1</sub>, 𝑝<sub>2</sub>, ..., 𝑝<sub>n</sub>} a set of 𝑛 = |𝑃 | permissions

• 𝑅 = {𝑟<sub>1</sub>, 𝑟<sub>2</sub>, ..., 𝑟<sub>k</sub> } a set of 𝑘 = |𝑅| roles

• 𝑈 𝑃𝐴 ∈ {0, 1}<sup>mxn</sup> the user-permission assignment matrix, where 𝑈 𝑃𝐴<sub>ij</sub> = 1 implies, that permission 𝑝<sub>j</sub> is 
  assigned to user 𝑢𝑖

• 𝑈𝐴 ∈ {0, 1}<sup>mxk</sup> the user-role assignment matrix, where 𝑈𝐴<sub>ij</sub> = 1 implies, that role 𝑟<sub>j</sub> is assigned to user 
  𝑢<sub>i</sub>

• 𝑃𝐴 ∈ {0, 1}<sup>mxk</sup> the role-permission assignment matrix, where 𝑃𝐴<sub>ij</sub> = 1 implies, that role 𝑟<sub>i</sub> contains 
  permission 𝑝<sub>j</sub>.




Based on these definitions, the Basic Role Mining Problem can now be described:
Given a set of users 𝑈 , a set of permissions 𝑃 and a user-permission assignment 𝑈𝑃𝐴, find a minimal set of Roles 𝑅, a corresponding user-role assignment 𝑈𝐴 and a role-permission assignment 𝑃𝐴, such that each user has exactly the set of permissions granted by the 𝑈𝑃𝐴 matrix.

![UPA-Formel](https://user-images.githubusercontent.com/79702835/118290309-96be7f80-b4d6-11eb-9263-274bfca9d077.JPG)

where ∥.∥1 denotes the 𝐿1-norm for matrices and ⊗ the Boolean
Matrix Multiplication:

![UA_PA-Formel](https://user-images.githubusercontent.com/79702835/118290438-bb1a5c00-b4d6-11eb-90b3-8f705f080fbc.JPG)

A tuple 𝜋 := ⟨𝑅,𝑈𝐴, 𝑃𝐴⟩ can be considered one possible solution to the underlying RMP. If constraint (2) is satisfied, the corresponding RBAC solution candidate is said to be 0-consistent. In further variants of the RMP, the 0-consistency-condition is relaxed, which means that the definition of roles and their assignment to users may result in deviations compared to the original 𝑈𝑃𝐴, possibly leading to less roles. Thus, the resulting user-permission assignment 𝐷𝑈𝑃𝐴 can be defined as 𝐷𝑈𝑃𝐴 := 𝑈𝐴 ⊗ 𝑃𝐴. The number of deviations which is given by ∥𝐷𝑈𝑃𝐴 − 𝑈𝑃𝐴∥<sub>1</sub> can now be taken into account as further optimization criteria in role mining problems. From this, different variants like Edge RMP, Minimal Noise RMP or 𝛿-approx. RMP of the Role Mining Problem can be defined (see Table 1).

![Different variants of the Role Mining Problem](https://user-images.githubusercontent.com/79702835/115887876-a6582480-a452-11eb-9392-37fba6a343ac.JPG)


***

This work is currently undergoing a double-blind review process. Therefore, all information linking to persons or organizations are anonymized at present, but will be updated at the end of the review process.