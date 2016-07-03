## uart_ice40

The iCE40 FPGAs are small, with 1k and 10k 4-input LUTs. Hence the implementation size of constructions really matters. This project is a minimal UART specifically written for iCE40. 

### Status
* Compilation: Code compiles using Lattice Icecube2/Synplify. Compiles with Yosys (contribution by gthommasen).
* Simulation: Incomplete. One simulation [done](https:blob/master/doc/1st_simsuccess.png). Sends and receives a 'B', and then a 'N' at several different baudrates and phasing combinations between rx and tx. What is needed now is a suite of regression tests.
* Hardware: 115200 tested on iCEstick.

### Plans
* Must increase simulation coverage
* Documentation
* Code will be refactured, the prescaler will be removed from the uart proper.
* The parallel register will be removed from the uart proper, it is trivial to add it external to the uart.
* A behavioural, higher level, description will be made.
* All of this must wait for the summer holidays.



