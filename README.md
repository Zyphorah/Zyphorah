<div align="center">
  <img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="">
</div>

# Raphael Arseneault

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/renard-repos.png">
  <img align="right" width="105" height="68" src="assets/renard.gif" alt="A little sleeping pixel-art fox">
</picture>

I study computer science at UQAR. What I like most is low-level programming and figuring out what the machine actually does with the code I write.

<p>
  <img src="assets/CPP.svg" width="31" height="31" alt="C++">
  &nbsp;
  <img src="assets/C.svg" width="31" height="31" alt="C">
  &nbsp;
  <a href="https://llvm.org/"><img src="assets/LLVM.png" width="31" height="31" alt="LLVM"></a>
  &nbsp;
  <img src="assets/ASM.svg" width="31" height="31" alt="Assembly">
</p>

## Prysma

I started [Prysma](https://github.com/prysma-llvm/prysma) to get better at low-level programming by building a language and a compiler myself. I’m the lead maintainer, and I develop it with other contributors. It compiles to LLVM IR.

I like experimenting with SIMD and branchless code, and looking at what actually runs on the hot path. I use compile-time tables where they help. The trade-off I care about is keeping the code easy to change without adding work to the parts that run the most.

Prysma uses LLVM’s thread pool to compile multiple source files in parallel. I generate the C++ AST nodes and visitor interfaces from YAML. Visitor keeps the compiler passes separate from the nodes, and I use C++ template specializations to define how the AST data is stored.

[Fibonacci demo](https://youtu.be/0pbe04c52Qw) · [Language docs](https://prysma-llvm.github.io/prysma/) · [AST generator](https://github.com/prysma-llvm/prysma/blob/main/generation/generator_ast.py)

I also like applying math to code. In [VectorSnake3D](https://github.com/Zyphorah/VectorSnake3D), I used linear algebra to implement the 3D rotations and projection myself.

## Infrastructure & Tooling

<div align="left">
  <img src="https://skillicons.dev/icons?i=linux,git,docker,vscode" />
  <img src="https://img.shields.io/badge/OpenGL-5586A4?style=for-the-badge&logo=opengl&logoColor=white" height="48">
  <img src="https://img.shields.io/badge/SDL2-35495E?style=for-the-badge&logo=sdl&logoColor=white" height="48">
</div>

## Contact

<p align="left">
  <b>Email:</b> <a href="mailto:zyphorah.zen@gmail.com">zyphorah.zen@gmail.com</a><br>
  <b>Discord:</b> <code>Zyphorahh</code>
</p>

<div align="center">
  <img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="">
</div>
