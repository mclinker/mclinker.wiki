## CGO 2013 

#### Tutorial on MCLinker and LLVM
[CGO 2013](http://www.cgo.org/cgo2013/), February 24, Shenzhen, China 

> Abstract

The tutorial targets both researchers and students who are interested in using LLVM and MCLinker. This tutorial provides a detailed look at LLVM and MCLinker, esp., how to use them and how they work together.

> About MCLinker and LLVM

Generating a program from source code can be simply separated into two processes - compilation and linking.

LLVM is a compiler infrastructure that is designed for optimizing programs in all stages of compilation, from source code to relocatable objects. It is an integral part of Apple's development tools. It's also the core of several modern languages and compilers, such as Android Renderscript and many OpenCL JIT compilers.

MCLinker is a toolchain infrastructure for optimizing programs in all stages of linking, from relocatable objects to executable programs. It is one of the standard linkers in Google Android system since Jelly Bean. MCLinker, designed for on-device linking, is the fastest and smallest linker in the open-source area.

Combining LLVM and MCLinker, we have a versatile tool, or say a Swiss army knife. For example, compiler developers can fully control all stages of compilation and linking of a program. The other example, virtual machine developers can easily leverage operating system's loader. They do not need to handle with all details of linking and loading any more.

> Tutorial Topics

A summary of topics to be covered:
* the architecture of MCLinker and LLVM,
* the details of intermediate representations of MCLinker and LLVM, and
* the interaction between MCLinker and LLVM.

> Slides

Click [here](http://code.google.com/p/mclinker/downloads/detail?name=Tutorial-on-MCLinker-and-LLVM-cgo2013.tar&can=2&q=#makechanges) to download the slides

## BSDCan 2013
#### Using MCLinker as the system linker
[BSDCan 2013](http://www.bsdcan.org/2013/), May 17, Ottawa, Canada

> Abstract

FreeBSD has moved the toolchain forward since the 2010 BSDCan Toolchain Summit. As the clang and llvm compiler infrastructure is imported into FreeBSD, a BSD-like licensed linker is essentially needed to complete the BSD toolchain infrastructure. This talk will introduce MCLinker, the first practical BSD licensed linker, with its current status and future possibilities in BSD.

MCLinker is a toolchain infrastructure designed for optimizing programs in all stages of linking. Currently, the particular focus of MCLinker is on on-device linking. Compared to the traditional linkers (e.g., GNU ld), MCLinker performs much faster linking with lower memory usage. MCLinker has been one of the standard linkers in Android since the Jelly Bean release. We are currently working on the linking of FreeBSD based system.

> Presenter

Chinyen Chou, MediaTek Inc. <br>
One of the major developers in the MCLinker project. Chinyen Chou currently focuses on linker implementation and optimization.

## 2013 European LLVM Conference
#### MCLinker: Design and Implementation of a Fragments-based Target-independent Linker
[2013 European LLVM Conference](http://llvm.org/devmtg/2013-04/), 29-30 April, 2013

> Media

Video and slides are available on the [conference site](http://llvm.org/devmtg/2013-04/).

> Presenter

Diana Chen, MediaTek Inc. <br>
One of the major developers in the MCLinker project.

## 2012 COSCUP
#### MCLinker -- an LLVM Linker for Mobile Computing
[COSCUP 2012](http://coscup.org/2012/zh-tw/), August 18-19, 2012, Taipei, Taiwan

> Media

Video and slides are available on the [conference site](http://coscup.org/2012/zh-tw/program/)

> Presenter

Diana Chen, MediaTek Inc. <br>
One of the major developers in the MCLinker project.

