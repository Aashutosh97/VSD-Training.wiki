# 1.1 How to talk to computers

## 1.1.1 Introduction to QFN-48 Package, chip, pads, core, die and IPs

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


***



## 1.1.2 Introduction to RISC-V

RISC-V is an open instruction set architecture (ISA). We can communicate with the computer through this.


A computer code (C-code generally) is first converted to corresponding assembly language code, i.e, Hexadecimal code conversion. Which in turn converted to Machine Language, that is, language of 0's and 1's. This digital language of 0's and 1's is understood by the computer.


A hardware descriptive language (HDL) or RTL code (Generally in VHDL or verilog code) act as an intermediate step between this conversion. This HDL/verilog code implements the RISC-V architecture, from which we can create a corresponding Layout.

![image](https://user-images.githubusercontent.com/39756072/225578077-05d32846-3084-4fcf-918d-b79953f8d97c.png)


So, in simple terms it is basically Architecture --> RTL --> Layout

***



## 1.1.3 From Software Applications to Hardware

The software applications in our computer are actually implemented by the hardware sitting in our CPUs.

The system software converts the application commands into binary language which are to be read by our hardware.

There are 3 main components of system software:
1. OS
    > Handles IO operation.

    > Allocate memory for the task.

    > It converts application software to assembly language program and finally to binary language program

    > Low level functions in C/C++ are output of this.
2. Compiler
    > The low level functions are input to compiler.

    > Compiler converts these codes into instructions (.exe file).

    > Depending on the hardware, suitable language is used in instructions.
3. Assembler
    > Converts instructions to binary language, which is then given to hardware.

    > Architecture is converted to HDL/verilog after assembler.

    > We get RTL at this stage

    > After synthesis, we get synthesized netlist and do PnR to get layout.

![image](https://user-images.githubusercontent.com/39756072/225591483-0a3e3715-a2d0-4ba2-b812-f337f06e4bf1.png)


***

***

# 1.2 SoC design and OpenLANE

## 1.2.1 Introduction to all components of open-source digital ASIC design

ASIC design stands for Application specific integrated circuit. Various components of ASIC design are:
1. HDL: It is the RTL code in VHDL/verilog language. It contains functionality of the design.
2. EDA tools: CAD tools used for Electronic Design Automation (EDA). Consists of simulation softwares.
3. PDK data: Process Design Kits. Contains information to manufacture correct technology.

**PDK (Process Design Kits)**

    > These act as interface between FAB and the designers.

    > PDKs are collection of files used to model a fabrication process for the EDA tools used to design an IC.

    > It contains different types of information like:

        > 1. Process design rules (DRC, LVS, PEX)

        > 2. Device models

        > 3. Standard cell libraries

        > 4. I/O libraries etc.

So are the 3 major components of ASIC design open source?

![image](https://user-images.githubusercontent.com/39756072/225598143-38f63bae-6039-4739-8843-fd289368664f.png)

Well earlier only 2 components used to be opensource, and PDKs are not used to be open sourced.

In 2020, Skywater 130nm open-pdk was introduced by Google and skywater, enabling complete ASIC design process to be open-source. One famous example of 130nm chip is Intel pentium 4.

Though 130nm is old technology, but it is still used because of two main reasons:

1. Several applications don't need faster, advanced nodes.

2. Cheap fabrication process for 130nm.

ASIC flow objective is conversion of RTL to GDSII. Also, called as automated PnR and/or physical implementation.


***

## 1.2.2 Simplified RTL2GDS flow

Main steps in basic RTL2GDS flow are given below:

1. Synthesis

2. Floor/Power planning

3. Placement

4. CTS

5. Routing

6. Signoff

GSDII format is needed for tapeout by foundaries.

![image](https://user-images.githubusercontent.com/39756072/225603644-78d5222b-ea8f-4bd2-8c4f-ac5c2f83b150.png)

Let's discuss each of these steps in detail:

**1. Synthesis**

* Converts RTL to a circuit out of components from the standard cell library (SCL).

* Synthesized (gate level) netlist is functionally equivalent to RTL.

![image](https://user-images.githubusercontent.com/39756072/225605343-5b476c2e-3ced-4b3f-9ad8-c92c2a9767f7.png)

* 'Standard Cells' have regular layout.

* Different views and models of standard cells are:

    > Electrical --> Contain delay and power models (liberty view)

    > HDL --> Behavioral view

    > SPICE --> CDL view of cells

    > Detailed view --> GDS view

    > Abstract view --> LEF view

![image](https://user-images.githubusercontent.com/39756072/225605456-da762325-9441-43b9-b585-67ea43a61c6b.png)



**2. Floor and Power Planning**

* Objective of this step is to plan the silicon area and create robust power distribution network.

* Chip floor planning --> Partition the chip die between different system building blocks and place the I/O pads.

![image](https://user-images.githubusercontent.com/39756072/225608659-62d588db-769b-4b1b-be44-24c1f1c328d6.png)

* Macro floor planning --> Definitions of dimensions, pin, locations and rows.

![image](https://user-images.githubusercontent.com/39756072/225608744-6c7eb831-530a-4729-8f08-7e37f9ba615e.png)

* Power planning --> Power network constructed. Typically multiple VDD and GND pins.

* Power pins are connected to all components through power rings, power straps (horizontal and vertical). Such structures of power rings and power straps are meant to reduce resistance, hence IR drop. Also they help to address EM problem.

![image](https://user-images.githubusercontent.com/39756072/225608850-91855924-12bc-423e-9ecc-df369471ba58.png)

* Typically, power distribution network uses upper metal layers as they are thicker and offer lower resistance.



**3. Placement**

* Place the cells on floorplan rows, aligned with the sites.

![image](https://user-images.githubusercontent.com/39756072/225609634-b48da714-7853-43f1-b8e5-0b585391ba8b.png)

* Placement happens in 2 steps, first global placement takes place and then detailed placement take place.

* Global placement --> It tries to find optimal placement for all the cells. Such positions are not necessarily legal (so cells may overlap or go off rows).

![image](https://user-images.githubusercontent.com/39756072/225609848-c8ebf491-a273-456e-aa3c-a455a45e77ac.png)

* Detailed placement --> Position obtained from global placement are altered to make them legal.

![image](https://user-images.githubusercontent.com/39756072/225609955-6d8f2f3e-9d2c-4d9c-a3d8-983e86627a3b.png)



**4. Clock tree Synthesis (CTS)**

* Clock tree routing before signal routing is done.

* It is done to deliver the clock to all sequential elements with minimum skew (ideally zero but it is hard to achieve). [Note: Skew is arrival of clock at different components at different time]

* Usually a H-tree, X-tree or fish-bone structure.

![image](https://user-images.githubusercontent.com/39756072/225618233-88532721-8636-44d7-be86-75ee3fe49bf0.png)



**5. Routing**

* Implement the interconnect using the available metal layers.

* Uses available metal layers defined in PDK.

* For each metal layer, PDK defines thickness, pitch, vias, minimum length etc.

![image](https://user-images.githubusercontent.com/39756072/225619278-d904b45c-6abd-4aa0-91cb-7387646464c4.png)

* Lowest layer --> used for local interconnect layer

* Metal tracks form a routing grid which is very huge, so it is done in 2 steps, i.e, Global routing and Detailed routing.

* Global routing --> Generates routing guides. It uses coarse grain grids.

* Detailed routing --> Uses fine grain girds. It uses the routing guides to implement the actual wiring.



**6. SignOff**

* It have 2 different types of verification process, i.e, Physical verification and Timing verification

* Physical Verification

    > Design Rule Checking (DRC) --> We check that design honors all design rules.

    > Layout vs. Schematic (LVS) --> Make sure that final layout matches the gate level netlist.

* Timing Verification

    > Static Timing Analysis (STA) --> To make sure all timing constraints are met and signal will run at designated clock frequency.


***

## 1.2.3 Introduction to OpenLANE and strive chipset

There are certain challenges when using open source EDA tools such as, tool qualification, tool calibration or missing tools for some of the intermediate steps.

OpenLANE tool tackles the above problem as it provides a streamline flow for open source tapeout experiment.

striVe is an example of open everything SoCs, i.w, open PDK, open EDA and open RTL.

![image](https://user-images.githubusercontent.com/39756072/225621759-2103c912-2acc-4601-9d5f-ddb7067f89b7.png)

![image](https://user-images.githubusercontent.com/39756072/225621866-226b546e-58db-448b-92f1-a91b73bd5c08.png)

In the above image we can see different chips in striVe family and their features.

Main goal of an open source ASIC FLow is to produce a clean GDSII with no human intervention.

By clean we mean that:

   > No LVS Violations

   > No DRC Violations

   > No Timing Violations


***

## 1.2.4 Introduction to OpenLANE detailed ASIC design flow

OpenLANE contains many open source tools such as yosys, ABC, openROAD, KLayout, QFlow etc.

![image](https://user-images.githubusercontent.com/39756072/225636080-b7849208-df62-41a7-9035-e6156e4e71f6.png)

RTL synthesis step done by Yosys. In this step Yosys transform the HDL/verilog code into logic circuit which in turn converted to standard cells by ABC.

**Synthesis Exploration** --> It is used to generate reports and plots to see how different synthesis strategy can affect delay and area of the designs.

![image](https://user-images.githubusercontent.com/39756072/225633288-f8fc48d3-8e15-4382-874a-542f98bc6dbd.png)

**Design exploration** --> Used to generate reports that gives multiple metrics and also tells the total violations. This utility also used in running regressions on multiple designs and then compare the results with best known results.

![image](https://user-images.githubusercontent.com/39756072/225634325-f166f9e8-6bff-42fb-abcd-782a68fefa69.png)

**Design for test (DFT)** --> We insert scan chains so that it can be used for testing after fabrication. It is done by fault tool inside OpenLANE.

![image](https://user-images.githubusercontent.com/39756072/225634784-06e7eac1-dfaa-4a20-8c08-ac03c5f1a06b.png)

**Physical Implementation** --> Also called as automated PnR (Place and Route). It includes:
    
    > Floor/Power Planning

    > End Decoupling Capacitors and Tap cell insertion

    > Placement : Global and Detailed

    > Post placement Optimization

    > Clock Tree Synthesis (CTS)

    > Routing : Global and Detailed.

**Logic Equivalence Check** --> Every time a netlist is modified (example by CTS or post route optimization), it must be checked for functionality against the gate level netlist post synthesis.

**Dealing with Antenna Rules Violation**

When a metal wire segment is fabricated and it is long enough, it can act as antenna. If charge gets accumulated on it, it can damage our transistor during fabrication. So, length of wire must be limited, this is the job of router. 

![image](https://user-images.githubusercontent.com/39756072/225639132-370eb8e9-c898-4309-85db-90eef1cfdd6a.png)

If the router fails to do so, there are two solutions :

    1. Bridging : Attaches a higher layer intermediary.
        
![image](https://user-images.githubusercontent.com/39756072/225639629-43bc7b86-b5ea-49b3-881e-38827b64bc08.png)

    2. Adding Antenna diode next to this affected long wire, these usually take away the charges.

![image](https://user-images.githubusercontent.com/39756072/225639809-3fa8f242-d156-4161-85b7-6061ad637b09.png)

OpenLANE adds a fake antenna diode next to all cells after placement. Antenna checks are done routed layout using Magic (another tool in OpenLANE). Fake antenna cells are replaced with real antenna cells for cells next to antenna violation pin from the SCL (standard cell library).

![image](https://user-images.githubusercontent.com/39756072/225640635-0b5311a5-2633-4e8e-bdf4-7019dacd116f.png)

**SignOff** --> It includes:

    1. STA --> First RC extraction is done to generate SPEF file from DEF. Then STA is run using OpenSTA (tool in OpenLANE)

    2. DRC checks --> By Magic

    3. LVS checks --> By Magic and Netgen


***

***

# 1.3 Get familiar to open-source EDA tools

## 1.3.1 OpenLANE Directory structure in detail

Directory structure:

![image](https://user-images.githubusercontent.com/39756072/225644215-e539bed6-e94f-4ba4-b9b8-517f42f7b807.png)

Invoke the tool always in openlane directory only.

pdk directory contain all pdk files.

![image](https://user-images.githubusercontent.com/39756072/225644502-a3fec0a7-2317-4676-ace9-a3724f3bc9df.png)

## 1.3.2 Design preparation step

Invoke the tool in following directory using following steps:

    1. docker

    2. ./flow.tcl -interactive

    3. package require openlane 0.9

    4. prep -design picorv32a

        > This step will prep your design picorv32a and read it's config file and keep it ready.

![image](https://user-images.githubusercontent.com/39756072/225645638-fe6a501c-2265-4bb7-a448-53de53157039.png)

Design directory:

![image](https://user-images.githubusercontent.com/39756072/225642885-088201dd-1782-400b-a183-fc92b523ccd8.png)

Run directory (after doing design prep step):

![image](https://user-images.githubusercontent.com/39756072/225642944-9dbc42ac-ba68-4a45-b21e-039bdcd6cb2f.png)

## 1.3.3 Review files after design prep and run synthesis

![image](https://user-images.githubusercontent.com/39756072/225646752-f160f9a8-8ce2-4bfa-a23e-41124a98157e.png)

This contain merged.lef file.

config.tcl contains all the settings applied to current run.

![image](https://user-images.githubusercontent.com/39756072/225647833-a5fbc27e-44be-4aea-a82e-dd7489afe189.png)

**Running synthesis** --> After preparing the design type the command "run_synthesis" to run the synthesis.

## 1.3.5 Steps to characterize synthesis results

Output synthesis netlist can be seen in following directory:

![image](https://user-images.githubusercontent.com/39756072/225648637-a61fc39b-1149-4e57-8bc9-76c01eb3ce74.png)

Snippet of netlist:

![image](https://user-images.githubusercontent.com/39756072/225648722-63be7a4d-88bb-4c81-b13d-65f50b9cd8ae.png)

Reports directory structure inside your run directory looks like this: 

![image](https://user-images.githubusercontent.com/39756072/225648860-93733acd-649a-4679-b578-0191f73df7d6.png)

It has separate directory for each run step. We will now look into synthesis results.

![image](https://user-images.githubusercontent.com/39756072/225648999-6d92e15e-9228-4397-9e52-a9e877a0e68a.png)

If we look inside 1-yosys_pre.stat

Cell stats after yosys but before ABC, it will not ahve cell selection and only have models of cell like "$_AND_", indicating that an AND cell will be picked for this.

![image](https://user-images.githubusercontent.com/39756072/225649442-135196d2-8d19-4aee-a255-ee4196f8f687.png)

After ABC is done the cell stats look like this, with actual liberty cell names and area is printed in the end:

![image](https://user-images.githubusercontent.com/39756072/225650873-84e44a94-89af-47f6-8efd-9e80315f210e.png)

STA check after synthesis:

![image](https://user-images.githubusercontent.com/39756072/225650122-700f642e-fe81-46c2-a408-786fb3214135.png)

Here tns and wns are very negative.

When we go and check actual STA reports it was seen that all 67 paths are failing in the report.

![image](https://user-images.githubusercontent.com/39756072/225650310-b9a24fc6-97ff-4c8f-9e83-f2051fba9ddf.png)
