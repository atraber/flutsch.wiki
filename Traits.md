Similar to Rust, FLUTSCH shall support traits. Traits on interface allow generic implementations of peripherals.
An example is a UART peripheral that uses the read and write traits of an interface. Since read and write are very generic, any bus system can implement those traits and thus work without modifications with this UART peripheral.
Since there is no adaption layer, but rather it is built into the language, this results in more efficient and smaller hardware.

Example
```
process (all)
{
  addr : logic [32];
  wdata : logic [32];
  if (bus.write(&addr, &wdata)) {
    mem[addr] = wdata;
  }
}
```