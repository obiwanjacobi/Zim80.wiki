# Welcome

Welcome to the Symmetry project - a Z80 CPU simulator specifically for unit testing.

The Symmetry (Zim80) project is a general purpose simulation tool that ships with a Z80 simulator by default. The Simulation takes place on the digital level. That means that all digital signals are expressed and can be simulated. That also means that it is very easy to add your custom 'hardware' to the simulation, just by writing some classes. Connect all the digital signals following the schematic and let it rip. You now can write unit tests that test a specific case of your Z80 software using your own simulated hardware. This is great for home-brew Z80 computers that are built from the ground up and require a lot of software (operating system or bios) to start working.

The Zim80 comes with the following components:
- A Z80 Cpu - the Z80 CPU.
- Rom (max 64k) - general purpose memory.
- Ram (max 64k) - general purpose memory.
- ClockGen - generates clock pulses.

How the name came about:
Z80 Simulation => Sim Z80 => Zim80
Zim80 => Sim-Eighty - add an 'r' => Symmetry.
