## V4

<!-- Situation -->
Large software systems rely on architectural rules, often expressed as restricting module dependencies [[Using Dependency Models to Manage Complex Software
Architecture](https://groups.csail.mit.edu/sdg/pubs/2005/oopsla05-dsm.pdf)], to enable systems to fulfil requirements, mitigate onboarding, and support system evolution[[Software Architecture in Practice, 4th Edition, Chapter 02: "Why Is Software Architecture Important"](https://learning.oreilly.com/library/view/software-architecture-in/9780136885979/ch02.xhtml#ch02)].
However, through the development process, architectures tend to drift [[Understanding software architecture erosion: A systematic
mapping study](https://pure.rug.nl/ws/portalfiles/portal/574906971/J_Software_Evolu_Process_2022_Li_Understanding_software_architecture_erosion_A_systematic_mapping_study.pdf)], creating a gap between the as-written code and its documentation, undermining confidence in the system's adherence to the intended design and making it more difficult to identify violations [[Drift and Erosion in Software Architecture: Summary andPrevention Strategies](https://www.researchgate.net/profile/Erik-Whiting/publication/339385701_Drift_and_Erosion_in_Software_Architecture_Summary_and_Prevention_Strategies/links/5e4e9ce3a6fdccd965b41e68/Drift-and-Erosion-in-Software-Architecture-Summary-and-Prevention-Strategies.pdf)].

<!-- Complication -->
Multiple architectural visualisation tools, such as Oracle's jdeps [[jdeps](https://docs.oracle.com/en/java/javase/11/tools/jdeps.html)] and JetBrains' Module Dependencies Tool [[Module Dependencies Tool](https://www.jetbrains.com/help/mps/module-dependencies-tool.html)], have attempted to bridge these issues by providing visualisation and/or enforcement of component dependencies and their restrictions. However, such tools often lack multi-level view representations, are not open source and do not provide real-time feedback.

The open-source tool ArchLens addresses several of these gaps through multi-level and real-time module dependency feedback [[ArchLens repo](https://github.com/archlens/ArchLens)].
However, similar to other dependency visualisation tools, ArchLens currently only targets a single language (Python) and assumes narrow project conventions, limiting applicability to common system stacks.

<!-- Proposal -->
Therefore, we propose to extend ArchLens by adding analysis support for extracting and visualising module dependencies in C# projects.

<!-- If adding: mapping to general -->
(If we want to add a mapping to general solutions)
While our case focuses on C#/.NET, the approach is designed to be language-agnostic and adapter-based. By documenting clear extension points, test fixtures, and an evaluation protocol, we enable other teams to add new languages and to reproduce results across repositories and environments.


## V1

<!-- Situation -->
Many large projects need some sort of architecture, described by restricting dependencies btw. different modules of the system.
In the development process, architecture is known to drift/forgotten/not prioritied, in the day-to-day development - leaving the described architecture outdated from the codebase architecture.
This makes onboading difficult, and risks that the system doesn't deliver on the designed solution/ promises made in the architecture.

<!-- Complication -->
This has been attempted to be bridged by multiple  (architectural recovery) tools, but these often lacks support for multi-level views, they are not open source and does not provide a live view of the state of the codebase.
The open source tool Archlens, was developed to mitigate these issues, providing a tool for multi-level dependecy view with live representation access in their VS-code extension or with module dependencies differences visualised at PRs.
However, Archlens has the major limitation that it only analyse python programs, with a specific project structure.

<!-- Proposal -->
We propose, to extend archlens to show module dependencies for c# projects

- we will measure
- map it to a general thing

## Whiteboard notes

![IMG_1422](https://github.com/user-attachments/assets/d5ecf0c8-8230-42c7-961f-114a9f5e9b57)

![IMG_1423](https://github.com/user-attachments/assets/aef39349-951d-49f4-9167-da5a8c070023)

![IMG_1424](https://github.com/user-attachments/assets/224d75c5-2ccf-450e-a947-dcb31be58a41)
