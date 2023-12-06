LLVM Flang Testing Project
==========================


Introduction
------------
The Berkeley Lab Flang team develops tests for the [LLVM-Project] Flang Fortran compiler.  Because of the paramount importance
of parallelism in high-performance computing, we are focusing on Fortran’s parallel features, commonly denoted "Coarray
Fortran."  

Activities
----------
1. We are developing what we believe are the first exhaustive, open-source tests for the static semantics of Fortran
2018 parallel features.
2. We are drafting a proposed [Coarray Fortran runtime design document].
3. A related effort involves writing runtime tests for parallel 2018 features and supporting those tests by developing a new parallel runtime library: the CoArray Fortran Framework of Efficient Interfaces to Network Environments ([Caffeine]).
4. We add static semantic checks to Flang when we are able and when our tests reveal a need for additional support.

This LLVM-Project fork serves as our staging ground for new semantics tests and our other contributions, which ultimately get reviewed on the [LLVM Phabricator] site and then pushed to the main branch of the upstream LLVM-Project repository if approved on LLVM Fabricator.

Workflow
--------

[[https://user-images.githubusercontent.com/13108868/184443427-f89b0341-063b-44fe-94bc-c915b34dc167.png|width=400px]]


Status
------
We are tracking our progress in the following GitHub pages:
1. [Semantics tests for parallel features](https://github.com/BerkeleyLab/flang-testing-project/projects/1)
2. [Semantic analysis in frontend](https://github.com/BerkeleyLab/flang-testing-project/projects/2)
3. [Semantic tests for features used by Caffeine](https://github.com/BerkeleyLab/flang-testing-project/projects/3)
4. [Runtime tests support for Fortran 2018 parallel features](https://github.com/BerkeleyLab/caffeine/tree/main/test)
5. [Runtime tests for type finalization](https://github.com/BerkeleyLab/llvm-test-suite/tree/fortran-type-finalization/Fortran/UnitTests/finalization)
6. [Coarray Fortran runtime design document]

Software Stack
--------------

[[https://user-images.githubusercontent.com/13108868/184442920-ffb3cbbb-c5eb-4f7b-bf3f-176fbe115f96.png|width=400px]]

[LLVM-Project]: https://github.com/llvm/llvm-project
[Caffeine]: https://go.lbl.gov/caffeine
[LLVM Phabricator]: https://reviews.llvm.org
[Coarray Fortran runtime design document]: https://github.com/BerkeleyLab/flang-testing-project/blob/parallel-runtime-library-design-doc/flang/docs/ParallelFortranRuntime.md
