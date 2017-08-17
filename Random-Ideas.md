Here we collect random ideas that may become part of the language at some point, but are not considered ripe yet.

# Everything as struct (including modules, interfaces, normal structs)
Everything is a struct.
A module is simply a struct which contains other structs and may implement something.
An interface is a reference to a struct that may be passed along port lists.
Normal structs as used in SystemVerilog and VHDL behave also like a struct