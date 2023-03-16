# How to talk to computers

## Introduction to QFN-48 Package, chip, pads, core, die and IPs

A typical board can be depicted using below image. The main Processor/SoC coordinates with other peripheries around it, like, JTAG-UART, ROM, ADC, SDRAM etc.

![image](https://user-images.githubusercontent.com/39756072/225568304-c7ae4b6d-3925-4f4f-9a27-c9a792f514d3.png)

A typical package with chip at it's center is shown below. the connections from chip to the periphery package pins are done by wirebonds. Therefore, this is a wirebond type of board.

![image](https://user-images.githubusercontent.com/39756072/225573653-f6788a6f-b5d1-41b9-a047-e985aaea36ad.png)

Some important terminologies for chip components:
1. Pads: Through which you can transfer the signal in/out of chip.
2. Core: Core of chip where all logic are placed.
3. Foundary IPs (Intellectual Properties): Like SRAM, DAC, ADC, PIL etc.
4. Macros: These are digital logics.
5. Die: Size of the whole chip.

If we zoom in the chip in previous image, it will look something like this

![image](https://user-images.githubusercontent.com/39756072/225574319-93e4b3d7-5332-440c-b030-80ce78ba4223.png)

Example of a sample RISC-V chip with all the components in core placed.

![image](https://user-images.githubusercontent.com/39756072/225575153-f53b6ed4-39fe-47d2-827c-0fa3da93b55e.png)

In above image, ADC, DAC, PIL and SRAM are all IPs. Whereas SPI and RISC SOC are macros.




## Introduction to RISC-V

RISC-V is an open instruction set architecture (ISA). We can communicate with the computer through this.


A computer code (C-code generally) is first converted to corresponding assembly language code, i.e, Hexadecimal code conversion. Which in turn converted to Machine Language, that is, language of 0's and 1's. This digital language of 0.s and 1.s is understood by the computer.


A hardware descriptive language (HDL) or RTL code (Generally in VHDL or verilog code) act as an intermediate step between this conversion. THis HDL/verilog code implements the RISC-V architecture, from which we can create a corresponding Layout.

![image](https://user-images.githubusercontent.com/39756072/225578077-05d32846-3084-4fcf-918d-b79953f8d97c.png)


So, in simple terms it is basically Architecture --> RTL --> Layout