!!! Currently under construction !!!   

Role Based Access Control is a widely spread concept in cyber security. Thus, the (NP-complete) Role Mining Problem (RMP), which consists of finding an optimal set of roles and a corresponding assignment of those roles to users, is of great scientific interest. Over the last years, different algorithms have been developed to search for good solutions to the RMP. However, conclusive benchmarks for thorough comparison of the developed methods are rarely known. This platform is a library for the Role Mining Problem, containing a set of new industry-oriented benchmark instances partly taken from real-world use cases, partly created synthetically.

This platform introduces the RMP as binary matrix decomposition problem, using the following definitions:

• 𝑈 = {𝑢<sub>1</sub>, 𝑢2, ..., 𝑢𝑚} a set of 𝑚 = |𝑈 | users
• 𝑃 = {𝑝1, 𝑝2, ..., 𝑝𝑛} a set of 𝑛 = |𝑃 | permissions
• 𝑅 = {𝑟1, 𝑟2, ..., 𝑟𝑘 } a set of 𝑘 = |𝑅| roles
• 𝑈 𝑃𝐴 ∈ {0, 1} 𝑚×𝑛 the user-permission assignment matrix, where 𝑈 𝑃𝐴𝑖𝑗 = 1 implies, that permission 𝑝𝑗 is assigned to user 𝑢𝑖
• 𝑈𝐴 ∈ {0, 1} 𝑚×𝑘 the user-role assignment matrix, where 𝑈𝐴𝑖𝑗 = 1 implies, that role 𝑟𝑗 is assigned to user 𝑢𝑖
• 𝑃𝐴 ∈ {0, 1} 𝑘×𝑛 the role-permission assignment matrix, where 𝑃𝐴𝑖𝑗 = 1 implies, that role 𝑟𝑖 contains permission 𝑝𝑗
.



***

This work is currently undergoing a double-blind review process. Therefore, all information linking to persons or organizations are anonymized at present, but will be updated at the end of the review process.

***