Welcome to the Biscuit Language wiki page.

## Introduction

The Biscuit Language is a simple compiled programming language using LLVM backend implemented in C. Language syntax and all it's features are still in development and not ready for "real" use yet.
Biscuit is designed to be *simple*, *fast* and *explicit*.

### Goals
- manual memory management
- pointers
- no exceptions
- no symbol visibility (public/private)
- fast compilation
- compile-time execution
- no OOP 

## Instalation from source code

### Requirements
* git
* CMake
* LLVM
* [bobject](https://github.com/travisdoor/bobject)
* GCC/CLANG/Visual Studio compiler

### MacOS and Linux
1) Install bobject from [here](https://github.com/travisdoor/bobject).
2) Install LLVM dev packages.
3) Download and compile bl.

```bash
git clone https://github.com/travisdoor/bl.git
cd bl
mkdir build
cd build
cmake ..
make
```

4) Add `bl/api` and `bl/bin` into the system PATH.

### Windows
1) Install bobject from [here](https://github.com/travisdoor/bobject).
2) Compile LLVM ([instructions](https://llvm.org/docs/GettingStartedVS.html)).
3) Download and compile bl.

```batch
git clone https://github.com/travisdoor/bl.git
cd bl
mkdir build
cd build
cmake .. -G "Visual Studio 15 Win64" -DLLVM_PATH:STRING="path/to/LLVM"
cmake --build . --config Release
```

4) Add `bl/api` and `bl/bin/Release` into the system PATH.

## Syntax highlighting
### Emacs
Emacs mode for biscuit can be found in `syntax/bl-mode.el`.

Instalation:
1) Copy `syntax/bl-mode.el` into `~/.emacs.d/biscuit` folder
2) Add following lines into your Emacs config file.
```lisp
(add-to-list 'load-path "~/.emacs.d/biscuit")
(require 'bl-mode)
```

## Road map
* 0.3.2 
  - full support of one dimensional arrays
  - #run directive (execution in compile time)
  - for loops and ranged loops
  - better error reporting

## Change log
* 0.3.1 - fixed checker bugs, improved api with platform depend scripts
* 0.3.0 - syntax changes
* 0.2.0 - pre alpha basic language with lot of bugs :)

