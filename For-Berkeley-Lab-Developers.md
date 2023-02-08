About
-----
This page provides a list of helpful links to reference during the development process.


Helpful References
----------------------
[LLVM-Project Project List: Flang features to be implemented](https://github.com/orgs/llvm/projects/12/views/1)

[Caffeine post on LLVM Discourse](https://discourse.llvm.org/t/rfc-caffeine-parallel-runtime-library/66750)

[Guidelines for creating design documents](https://github.com/llvm/llvm-project/blob/main/flang/docs/DesignGuideline.md)

After the above guidelines for creating design documents were established, here are some examples of design documents or design document review processes:

[Example of review process for a design document](https://reviews.llvm.org/D134285)

[Example of a simple design doc](https://github.com/llvm/llvm-project/blob/main/flang/docs/AliasingAnalysisFIR.md) and the [review process for the code that implements this design](https://reviews.llvm.org/D136889).

[Draft for Coarray Fortran Runtime Design Doc](https://github.com/BerkeleyLab/flang-testing-project/blob/caffeine-design-doc/flang/docs/CoarrayFortranRuntime.md)

MLIR Tutorials:

[MLIR Documentation: Creating a Dialect](https://mlir.llvm.org/docs/Tutorials/CreatingADialect/)

[MLIR Tutorial: Building a Compiler with MLIR](https://llvm.org/devmtg/2019-04/slides/Tutorial-AminiVasilacheZinenko-MLIR.pdf)

### Videos

[How to lower a Fortran intrinsic in LLVM/Flang](https://www.youtube.com/watch?v=Np7Fy2F71lU)

[2019 EuroLLVM Developers’ Meeting: T. Shpeisman & C. Lattner “MLIR: Multi-Level Intermediate Representation Compiler Infrastructure”](https://www.youtube.com/watch?v=qzljG6DKgic)

[2019 LLVM Developers’ Meeting: E. Schweitz “An MLIR Dialect for High-Level Optimization of Fortran”](https://www.youtube.com/watch?v=ff3ngdvUang)

[2020 LLVM Developers’ Meeting: M. Amini & R. Riddle “MLIR Tutorial”](https://www.youtube.com/watch?v=Y4SvqTtOIDk)

[2020 LLVM Developers’ Meeting: “Common MLIR Dialect for C/C++ and Fortran”](https://www.youtube.com/watch?v=3gcw-8C9UbA)

[SC20 - LLVM in HPC Workshop: Keynote: MLIR: an Agile Infrastructure for Building a Compiler Ecosystem](https://www.youtube.com/watch?v=0bxyZDGs-aA)

[2021 LLVM Developers’ Meeting: “Introduction to the Flang Frontend”](https://www.youtube.com/watch?v=0eAOKA_GnS0)

[2022 LLVM Performance Workshop at CGO - A walk through Flang OpenMP lowering: From FIR to LLVMIR](https://www.youtube.com/watch?v=rp-N-8_hktk)

[2022 LLVM Performance Workshop at CGO - Compiling, running and benchmarking SNAP with LLVM Flang - experiences with a new compiler](https://www.youtube.com/watch?v=hlBOFmFHfhw)

[2022 LLVM Performance Workshop at CGO - A walk through Flang OpenMP lowering: From FIR to LLVMIR](https://www.youtube.com/watch?v=rp-N-8_hktk)

[2022 EuroLLVM Developers’ Meeting: “How to write a new compiler driver? The LLVM Flang perspective.”](https://www.youtube.com/watch?v=OvTiKWfhaho)

### Flang Status and Test Documents

* [f18 project NCAR Kernels testing](https://github.com/flang-compiler/f18-llvm-project/issues/1456)
* [NCAR Climate/Weather Kernels](https://github.com/NCAR/kernelOptimization)
* [Gary Klimowicz Fortran examples](https://github.com/gklimowicz/fortran-examples)
* [F18 "not yet implemented" spreadsheet](https://docs.google.com/spreadsheets/d/1yXo4A8fnvlsnOSPjuPkeRacu-85lxXBigL-3IIU68wY/edit#gid=0)
* [LLVM Project Boards](https://github.com/orgs/llvm/projects?query=is%3Aopen)

List of sections of Fortran standard that discuss relevant topics
-----------
`11.6.1` (Fortran 2018) Image control statements (Fortran 2023 `11.7.1`)

`18.3.5` (Fortran 2018)
```
1 A Fortran variable that is a named array is interoperable if and only if its type and type parameters are interoperable, it is not a coarray, it is of explicit shape or assumed size, and if it is of type character its length is not assumed or declared by an expression that is not a constant expression.
```

`7.5.6.3` (Fortran 2018) When finalization occurs

`C.11.1.1` (Fortran 2018) Relaxed memory model