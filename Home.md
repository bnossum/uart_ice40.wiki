## uart_ice40

The iCE40 FPGAs are small, with 1k and 10k 4-input LUTs. Hence the implementation size of constructions really matters. This project is a minimal UART specifically written for iCE40. 

### Status
* Compilation: Code compiles using Lattice Icecube2/Synplify. Compiles with Yosys (contribution by gthommasen).
* Simulation: Thought to be complete.
* Hardware: 115200 tested on iCEstick.
* Documentation, see [main documentation file](../tree/master/doc/uartICE40.pdf)

### Plans
* Several old files should be deleted from the project. For the time being, consult directories src and doc.
