## uart_ice40

The iCE40 FPGAs are small, with 1k and 10k 4-input LUTs. Hence the implementation size of constructions really matters. This project is a minimal UART specifically written for iCE40. 

### Status
* Compilation: Code compiles using Lattice Icecube2/Synplify
* Simulation: Incomplete. One simulation [done](https:blob/master/doc/1st_simsuccess.png). Sends and receives a 'B', and then a 'N' at several different baudrates and phasing combinations between rx and tx. What is needed now is a suite of regression tests.
* Hardware: Not tested

### Plans
* Must increase simulation coverage
* Documentation
* Test on iceStick
* Nothing much can be expected to happen until around 10th June.



