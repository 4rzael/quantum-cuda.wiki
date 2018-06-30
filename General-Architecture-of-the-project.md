# General architecture

This project's goal is to simulate quantum systemsm by taking as input a quantum circuit, and computing measurements.

In order to do so, the project is composed of multiple parts, as seen in the following picture, representing the project's architecture:

![](https://docs.google.com/drawings/d/e/2PACX-1vTdUAW3kJ-x7HsDz9DY8TAw5BWFIHOEn3y4uFPv-CzK8ZQVTK3XlQLMjtn4BKMHBlplsDyquvZvjB4l/pub?w=480&h=360)


## AST Generator

This part of the project takes as input an openQASM file, and generates an AST, representing the code. It uses the library boost spirit x3 that generates an LL parser from a grammar, during the compilation.

The grammar and AST Generator can be found in the file [src/Parser/ASTGenerator.cpp](https://github.com/4rzael/quantum-cuda/blob/master/src/Parser/ASTGenerator.cpp), and the AST in [include/Parser/AST.hpp](https://github.com/4rzael/quantum-cuda/blob/master/include/Parser/AST.hpp).

## Circuit Builder

The circuit builder takes as input an AST, and outputs a circuit, representing the list of declared registers and a list of steps, each containing quantum gates to apply. This part also perform checks on the validity of the program, that couldn't be done by the parser, such as checking that variables/gates are defined before being used, etc... Note, however, that the circuit builder generates very unoptimized circuits, that will later be improved by adding optimisation blocks before the execution.

The circuit builder can be found in the file [include/Parser/CircuitBuilder.hpp](https://github.com/4rzael/quantum-cuda/blob/master/include/Parser/CircuitBuilder.hpp) and the generated circuit in [include/Circuit.hpp](https://github.com/4rzael/quantum-cuda/blob/master/include/Circuit.hpp).

## Simulator

This part is the core of the project. It takes a circuit, performs the computations and outputs the measurements. To do so, it reads the circuit, generates matrices for each step and apply them to the quantum (vector) state. The simulator can be found in [include/Simulator.hpp](https://github.com/4rzael/quantum-cuda/blob/master/include/Simulator.hpp), and the matrix object it works with here: [include/Matrix.hpp](https://github.com/4rzael/quantum-cuda/blob/master/include/Matrix.hpp).

The simulator, however, does not directly contains the code performing the linear algebra. In order to do so, it communicates with the Executor Manager.

## Executor Manager

The executor manager, and the executors, are the part of the code performing the linear algebra operations, such as matrix multiplications, kronecker products, etc... The executor manager can be seen as a bridge, selecting which executor to use for operations. Currently, 2 executors have been created: 

* The CPU executor ([include/CPUExecutor.hpp](https://github.com/4rzael/quantum-cuda/blob/master/include/CPUExecutor.hpp)) naively executes the linear algebra on CPU. Its goal is not to be performant, or to support large circuits, and is mostly useful for debbuging purposes, and development on computers not equipped with an cuda-compatible GPU.

* The GPU executor ([cuda_include/GPUExecutor.cuh](https://github.com/4rzael/quantum-cuda/blob/master/cuda_include/GPUExecutor.cuh)) makes use of CUDA to perform the computations faster than its CPU equivalent.