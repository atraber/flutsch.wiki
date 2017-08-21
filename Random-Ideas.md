Here we collect random ideas that may become part of the language at some point, but are not considered ripe yet.

# Everything as struct (including modules, interfaces, normal structs)
Everything is a struct.
A module is simply a struct which contains other structs and may implement something.
An interface is a reference to a struct that may be passed along port lists.
Normal structs as used in SystemVerilog and VHDL behave also like a struct

# Documentation Features
I like the idea of self-documenting code a lot. Especially if you are developing with people which do not enjoy writing documentation. So some Rust like documentation features with `//!`, `///` would be certainly something good. Although this is something not so fundamental. But maybe we can play some other tricks on properly rendering documentation (e.g.: circuit diagram, etc.).

# Meta-Data Annotation
Annotating meta data directly in the language may bring some very nice side effects. Imagine a complex micro-processor system with lots of components and peripherals. In Linux for example, a device tree is used to tell the kernel about the system that it deals with. It would be very nice if such a device tree can be generated automatically be the annotated meta data.