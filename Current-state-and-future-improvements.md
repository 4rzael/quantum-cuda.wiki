# Current state and future improvements

Currently, this project is what could be considered an MVP (minimum viable project). It is able to take a sinput a subset of the openQASM language, to perform computations, either on the CPU or on the GPU, and to return measurements.

## OpenQASM compatibility

The current state of compatibility with the openQASM specification is the following:

* [x] CREG declarations
* [x] QREG declatations
* [x] CX gates call
* [x] U gates call
* [x] User-defined gates declarations
* [x] User-defined gates call
* [x] Measurements
* [x] Comments
* [x] Include statements
* [x] Reset statements
* [x] Barrier statements
* [x] Conditional statements

## Following work

The following steps to be implemented will be:

* [ ] GPU executor benchmarking and optimization
* [ ] Cluster computing implementation
* [ ] ???