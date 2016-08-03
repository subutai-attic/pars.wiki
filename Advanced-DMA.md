Host Controller Standard Specification Version 2.00 defines the ADMA (Advanced DMA) transfer
algorithm. The DMA algorithm defined in the SD Host Controller Standard Specification Version 1.00 is
called SDMA (Single Operation DMA). SDMA had disadvantage that DMA Interrupt generated at every
page boundary disturbs CPU to reprogram the new system address. This SDMA algorithm forms a
performance bottleneck by interruption at every page boundary. ADMA adopts scatter gather DMA
algorithm so that higher data transfer speed is available. The Host Driver can program a list of data
transfers between system memory and SD card to the Descriptor Table before executing ADMA. It
enables ADMA to operate without interrupting the Host Driver. Furthermore, ADMA can support not only
32-bit system memory addressing but also 64-bit system memory addressing. The 32-bit system memory
addressing uses lower 32-bit field of 64-bit address registers. Support of SDMA and ADMA are optional
for the Host Controller