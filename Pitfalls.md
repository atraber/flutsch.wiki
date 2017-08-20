Popular hardware description languages like VHDL, Verilog and SystemVerilog have certain drawbacks and pitfalls that should be avoided in Flutsch.
This page is a collection of the problems identified in those languages.

# SystemVerilog

## Weak Type System
A weak type system is a big drawback in HDL as problems may only surface very late in the simulation or synthesis flow.

## Dependency on 32-bit
In Verilog and SystemVerilog there are a lot of implicit dependencies on 32-bit integer values. Those dependencies are a legacy of software programming languages and make no sense in hardware, as integers can have any width.

## Packed and unpacked array dimensions
The concept of packed and unpacked arrays makes no sense in hardware and is a pure software simulation construct. As it has no impact on the synthesized hardware, it should not matter for a designer what dimension he or she chooses.