# 2.1 Chip Floor planning considerations

## 2.1.1 Utilization factor and aspect ratio

First step of physical design is define width and height of die, that is, dimensions of the die.

![image](https://user-images.githubusercontent.com/39756072/225806947-09a469ae-6c8d-4ff1-b831-223f80184bb7.png)

Suppose there is a netlist as shown below, that is, 2 flops and 2 logic gates only.

![image](https://user-images.githubusercontent.com/39756072/225807025-d6855e8b-e8e4-43b4-9461-dfb23f9a9427.png)

Now each of the cell can be represented in square dimension for ease of calculating the width and height of each cell.

![image](https://user-images.githubusercontent.com/39756072/225807203-6c3a8ea2-adfe-4b2d-93aa-11c665750f67.png)

Give rough dimensions to each of the cell and calculate the dimension of netlist

![image](https://user-images.githubusercontent.com/39756072/225807341-4dd403b2-a2c0-491a-86a9-b34f4ef3e53e.png)

![image](https://user-images.githubusercontent.com/39756072/225807422-f857cbc2-b06d-4432-ba8c-7d584f6abdb6.png)

Now imagine a silicon wafer with many dies. Die has core inside it which contains all the logic. Die is a silicon material on which fabrication happens.

![image](https://user-images.githubusercontent.com/39756072/225807576-904a876f-cf4e-4bc1-8d1d-450e1d9df671.png)

If all the cells in core takes up all the available space, then that is 100% utilization and utilization factor becomes 1.

![image](https://user-images.githubusercontent.com/39756072/225807743-7046a343-e0e3-4494-8d93-7ef7c7fd14d7.png)

Here is the formula of utilization factor:

![image](https://user-images.githubusercontent.com/39756072/225807853-efb97ebf-3564-4669-9fbf-de45f1bdda56.png)

And aspect ratio can be calculated using this: 

![image](https://user-images.githubusercontent.com/39756072/225807910-d3a12df2-11f5-4176-9d15-99d8aa23bf0d.png)


***


## 2.1.2 Concept of pre-placed cells

Pre-placed cells --> If there is large combinational circuit within our complete chip, like circuit of 50k - 100k gates, we can implement that separately as a different module and then re-use it in our chip multiple times if needed. Or we can break that circuit further into sub circuits and create small blocks of it and use them separately. Using the periphery pins of these modules we can make the connections.

![image](https://user-images.githubusercontent.com/39756072/225808693-3458a1e3-6e79-4580-b69a-32bb575eff8b.png)

![image](https://user-images.githubusercontent.com/39756072/225808740-18c43b62-045d-4a41-8fac-43e82c796f00.png)

* Similarly there are certain IP's available, like, memory, clock-gating cell, comparator, mux etc.

* The arrangement of these IP's in a chip is referred to as floorplanning.

* These IP's/blocks have user-defined locations, and hence are placed in chip before automated PnR and are called as pre-placed cells.

* Automated PnR tools places the remaining logic cells in the design onto chip.

* Locations of these pre-placed cells have to be very well defined as cannot be changed later.


***


## 2.1.3 De-coupling capacitor

Now suppose if we have these 3 pre-placed cells, these are placed based on the IO placement of the chip

![image](https://user-images.githubusercontent.com/39756072/225809948-7d873ae5-5122-4a8e-bc33-cdc65c2f82b1.png)

Once position of these cells are fixed, they are then surrounded bu decoupling capacitor.

Why do we need decoupling capacitor near them?

Now suppose whenever a cell switches that is goes from 0 -> 1 or 1 -> 0 it needs to charge or discharge of internal capacitor respectively. VDD supplies the charge for the charging of internal capacitors whereas VSS takes up the charge for discharging of capacitors. But due to voltage drop across power grid this charging and discharging doesn't happen completely to 1 and 0 respectively. We want the charging and discharging to be within the noise margin so as to intepret the logic correctly as 1 and 0 respectively.

![image](https://user-images.githubusercontent.com/39756072/225810298-4180b5e2-ed3c-4a7d-9ad7-5875d52f9c73.png)

Noise Margin --> If we refer to the below image, we say that for any signal to be treated as 1 or 0 it should be in the NMh and NMl ranges respectively. These undefined ranges are known as noise margins.

![image](https://user-images.githubusercontent.com/39756072/225811126-83a1626e-cc23-4971-88a4-b3fccfdeda26.png)

Now decoupling capacitors are bug capacitors sitting next to our cell, these are charged to full VDD initially, when nearby circuit switches it takes the required charge from this decoupling capacitor, similarly it can load off it's charge to this decoupling capacitor in case of 1 -> 0 switching. Therefore we surround the pre-placed cells with decoupling capacitors.

![image](https://user-images.githubusercontent.com/39756072/225811793-3b336798-0e2c-47de-b2ca-8ea79267df7b.png)

![image](https://user-images.githubusercontent.com/39756072/225811822-a4333f6e-8fb1-4a8e-bdf2-765d59e4cf68.png)


***


## 2.1.4 Power planning

Decoupling Capacitors takes care of local (nearby) communication. Power planning is needed for global communication.

Let's suppose there is a 16-bit bus, connected to an inverter. Now we need to make sure that each of the bit is transferred properly from startpoint to endpoint.

![image](https://user-images.githubusercontent.com/39756072/225812112-5483c42e-a6bd-4608-8254-b0585ac0f679.png)

This means all cap which were charged to 'V' volts will have to discharge to '0' volts through single 'ground' tap point. This will cause a bump in 'ground' tap point which is known as ground  bounce. Similarly, all cap which were '0' volts will have to charge to 'V' volts through single 'Vdd' tap point. This will cause lowering of voltage at 'Vdd' tap point which is known as voltage droop.

![image](https://user-images.githubusercontent.com/39756072/225812622-52551f9a-54eb-4f4d-8f8e-3e2ebbf32c6c.png)

![image](https://user-images.githubusercontent.com/39756072/225812655-22d68864-cfe5-4575-bacd-8cce9c2245c9.png)

To tackle this what we can do is that instead of single power supply, we have multiple Vdd and Vss supplies (Multiple power supply ports). Therefore, lots of power meshes.

![image](https://user-images.githubusercontent.com/39756072/225812772-0aa8ef2a-3499-45a9-b0b4-d7a548a0cb4e.png)

![image](https://user-images.githubusercontent.com/39756072/225812822-6e8e2268-bbe8-47da-bc34-afa5bb61926b.png)


***


## 2.1.5 Pin placement and logical cell placement blockage

Suppose we are trying to do placement of the following complete design as shown in the image. Here, Block a, b and c are pre-placed cells.

![image](https://user-images.githubusercontent.com/39756072/225813344-41310351-3f2c-4d3e-9fbf-86da0cf04e39.png)

After pre-placing cell a, b and c and adding decoupling capacitor. Next step is to create power mesh. After that we need to place the pins. We placed the pins as shown in the figure on the periphery. Clock pins are big in size because we need least resistance path for them as they drive the whole circuit. Therefore, we need clock signals to move as fast as possible.

![image](https://user-images.githubusercontent.com/39756072/225813639-338fa2d5-3b6e-4665-8d9f-ae2bfcfc89a5.png)

Areas which are reserved for pin locations act as logical blockage for cell placement.

![image](https://user-images.githubusercontent.com/39756072/225813711-316d64da-59a2-4e37-965d-150d91d32a28.png)


***

## 2.1.6 Steps to run Floorplanning using OpenLANE

There is a readme file (openlane/configuration) which contains all the variables used in different steps in the flow and their usage.

![image](https://user-images.githubusercontent.com/39756072/225813820-a2d94c24-eb63-48ab-bb1a-889d9f95196a.png)

The values of these variables which are given in the run can be seen from floorplan.tcl

![image](https://user-images.githubusercontent.com/39756072/225814368-c286a807-adf2-4a85-872f-d2b9ce6f375c.png)

Highest priority is given to this configuration file:

![image](https://user-images.githubusercontent.com/39756072/225814735-924cd0bf-5bed-4c47-acc7-bbce5ad04c5a.png)

Run the floorplan after synthesis step is done using "run_floorplan".

![image](https://user-images.githubusercontent.com/39756072/225814799-7dbedd53-b675-439e-9cae-daf6e9dcff2f.png)

![image](https://user-images.githubusercontent.com/39756072/225814818-0a3ec3af-c1e3-4dba-87b9-e07d298e7e87.png)

Here PDN gets generated with floorplan only.


***

## 2.1.7 Review floorplan files and steps to view floorplan

![image](https://user-images.githubusercontent.com/39756072/225815039-e6b5ef36-eecc-4593-b3ea-d0de6eed692b.png)

DEF is generated in results directory

![image](https://user-images.githubusercontent.com/39756072/225815120-b3455b28-5a4c-42c6-9146-df342935a5a5.png)

Snapshot of def file:

![image](https://user-images.githubusercontent.com/39756072/225815184-9d763752-63b5-4b92-a8b7-75c5f9e6db06.png)

Variables used for floorplan can be seen like this

![image](https://user-images.githubusercontent.com/39756072/225815620-2b4ea874-a589-4fc2-923e-e94ee870c7f3.png)


***

## 2.1.8 Review floorplan layout in Magic

Use following commands to invoke the Magic tool.

![image](https://user-images.githubusercontent.com/39756072/225815776-6c2c122a-0807-40d2-a5b4-1571f4460c50.png)

Floorplan look like this

![image](https://user-images.githubusercontent.com/39756072/225815865-27b61ed1-f224-4823-9e3a-6f0ffd82c25e.png)

Zoomed in version is like this:

![image](https://user-images.githubusercontent.com/39756072/225815938-8e32f8bb-ec19-451e-8a10-d0c71427a8ad.png)

In the bottom left you can see all the standard cells stacked up, as standard cells are not placed during floorplan.

![image](https://user-images.githubusercontent.com/39756072/225815952-05e84f91-4287-4032-bf72-d447cd3a05c1.png)

You can select any cell/layer in the design and do "what" to get it's information

![image](https://user-images.githubusercontent.com/39756072/225816095-07983c83-68a9-4b90-aaf8-7323184b0fd2.png)

![image](https://user-images.githubusercontent.com/39756072/225816132-ab9ad682-d9ad-48ff-9524-35d7ab9d2ab3.png)


***

# 2.2 Library Binding and Placement

## 2.2.1 Netlist binding and initial place design

**Bind netlist with physical cells**

    > Library will have useful information for each cell like:

        1. width and height

        2. Delay (used for timing)

        3. Condition (when conditions)

    > Library have different flavors (based on siez, drive strength Vt, delay etc.) of each cell

![image](https://user-images.githubusercontent.com/39756072/225817374-4b6bbfa1-55d2-43db-bda8-6bc3751f4f02.png)

After shape and size of each particular cell is defined we go to do placement. Placement is done in such a fashion that pre-placed cells are not disturbed. Cells interacting with IO ports are placed close to them. Cells interacting with each other are placed close to each other.

![image](https://user-images.githubusercontent.com/39756072/225817819-d9bdc1f5-4289-487d-bf84-7bb58bc4704a.png)

***

## 2.2.2 Optimize placement using estimated wire-length and capacitance

After roughly placing all the cells in the netlist on floorplan and honoring blockages, at this stage, we estimate wire length and capacitance and, based on that, insert repeaters.

Here Di1 to Dout1 won't need any repeaters as cells are placed at nominal distance.

![image](https://user-images.githubusercontent.com/39756072/225818159-b0a8efe5-180d-45eb-80ee-873657ce0e78.png)

But for Din2 to Dout2, the distance is huge between Din2 and FF1. So, there would be loss of signal. We need repeaters between Din2 to FF1 to remove any loss of signal. Whatever is told by driver, is been successfully retained by the receiver is called signal integrity. So, to maintain signal integrity over large distance, we need repeater buffers. Repeaters are placed as shown.

![image](https://user-images.githubusercontent.com/39756072/225818269-74639370-c659-4350-9cb6-929b49d9a1ee.png)

Repeater insertion will impact area.

***

## 2.2.3 Final placement optimization

We can do abutment of certain cells, it is done for cells which work on high frequency generally. We do this so as to not to waste any delays on wire and pack the logic together in placement.

If there is criss-corss during routing, we do routing with the help of different metal layers.

The final placement of our block looks like this:

![image](https://user-images.githubusercontent.com/39756072/225818787-88ffe006-73a8-4413-8bb0-d5abca3d21d6.png)

Now we do timing analysis at this stage. STA is cleaned before routing because routing will increase the delays and worsens the timing. We check only setup time as no point in doing hold analysis without CTS (0 delay clock path).

***

## 2.2.4 Need for libraries and characterization

A design cycle goes like this: 

1. Logic synthesis

2. Floorplan

3. Placement

4. CTS

5. Routing

6. STA signoff

A common thing across all these steps are gates/cells. And library contain all these cells and their required properties. So, library characterization is done.

***

## 2.2.5 Congestion aware placement using RePlace

After floorplan we run run_placement command.

![image](https://user-images.githubusercontent.com/39756072/225819710-d4166083-c116-4e9a-b0fb-be7ce0dc2851.png)

![image](https://user-images.githubusercontent.com/39756072/225819725-1916b392-fceb-4751-8085-1d5dfdfe1bb6.png)

Log files for placement are created here: 

![image](https://user-images.githubusercontent.com/39756072/225819784-28c109a0-03c4-4e73-b8cf-78807507d08f.png)

A placement DEF is generated in results:

![image](https://user-images.githubusercontent.com/39756072/225819840-e5a728a3-4b1f-47eb-8b06-ff75def14e2c.png)

After placement, we again open magic using placement DEF, and now std cells are placed.

![image](https://user-images.githubusercontent.com/39756072/225819971-2a7b0017-e036-4460-9519-47cd42bd329b.png)

We can zoom in to see:

![image](https://user-images.githubusercontent.com/39756072/225819992-f5dc72b7-2ff4-4a14-a66b-e33bb157d518.png)

![image](https://user-images.githubusercontent.com/39756072/225820017-e90deeb8-305c-4d32-9dba-b00ed750a840.png)


***

# 2.3 Cell design and characterization flows

## 2.3.1 Inputs for cell design flow

In typical IC design flow, we  call the buffers,  flip flops, other logic cells as standard cells. All the standard cells are present in libraries. Library also contain same functionality cell with different sizes and delay specifications and different Vt also. This helps in leakage recovery.

![image](https://user-images.githubusercontent.com/39756072/225822674-62b76a3d-f18a-421b-a145-4cc97a4714b1.png)

**Inputs to cell design flow**

1. Process design kits (PDKs) by foundary --> It includes DRC and LVS rules. (tech file have rules like lambda based rules)

![image](https://user-images.githubusercontent.com/39756072/225823298-d1626fd8-db5d-4d2a-afc1-1821fab5f197.png)

2. SPICE models (threshold voltage equations, SPICE model parameters etc.)

![image](https://user-images.githubusercontent.com/39756072/225823357-16fc2265-f762-4e1a-84b3-a204ed52b125.png)

3. Library and user-defined specs like cell height, supply voltage, metal layers, pin location, drawn gate-length etc.

***

## 2.3.2 Circuit design step and 2.3.3 Layout design step

**Design steps**

1. Circuit design

    > Implement the function using transistor/gates.

    > Model the transistors such a way to meet library requirements. (mostly based on SPICE simulation)

    > Output of circuit design --> CDL (circuit descriptive language)

![image](https://user-images.githubusercontent.com/39756072/225823591-41d40d4a-3e26-426b-92f1-604b7c9933c4.png)

2. Layout design

    > Once you know W/L values of pmos and nmos, next step is to implement these values in layout.

    > Derive pmos and nmos network graph.

![image](https://user-images.githubusercontent.com/39756072/225824083-b6333de0-7b9f-4899-a985-868e309b6173.png)

    > Get the euler's path for the graph

![image](https://user-images.githubusercontent.com/39756072/225824894-844478fb-f624-45d0-a7b9-f59a370967bb.png)

    > After getting the euler's path create stick diagram.

    > Convert the stick diagram to layout while we adhere to the rules given by foundary.

![image](https://user-images.githubusercontent.com/39756072/225824981-28bec1fb-960d-44f8-b6c3-eba71e6c7c10.png)

![image](https://user-images.githubusercontent.com/39756072/225825102-ad280757-ef06-415a-a89e-a5d50812267f.png)

    > Output of this step are:

        1. GDSII --> Layout file

        2. LEF --> width and height of cell

        3. Extracted SPICE netlist (.cir) --> Have parasitics (R and C) of each element

***

## 2.3.4 Typical characterization flow

**Characterization**

> Characterization helps to get timing, noise and power information.

> Outputs of this steps are timing, noise and power.libs, and functions.

> Steps include:
    
    1. Read the models.

    2. Read the extracted SPCIE netlist
 
    3. Define/recognize behavior of your cell

    4. Read sub-circuit used in making cell

    5. Attach necessary power sources

    6. Apply stimulus

    7. Necessary output capacitance

    8. Provide necessary simulation command (like .trans .dc .ac etc.)

***

# 2.4 General timing characterization parameters

## 2.4.1 Timing threshold definitions

We will define some variables which are used. These are based on input and output waveform. Let's take inverter waveform.

![image](https://user-images.githubusercontent.com/39756072/225828033-14564398-5970-4716-a252-30cc8a245174.png)

* slew_low_rise_thr --> 20% from 0 for rising

* slew_high_rise_thr --> 20% from 1 that is 80% from 0 for rising

* slew_low_fall_thr --> 20% from 0 for falling

* Slew_high_fall_thr --> 20% from 1 that is 80% from 0 for falling

All 4 are used to calculate slew. Rise variables use to calculate rise slew and fall for fall slew.

Now let's assume another waveform of buffer, red is input and blue is output

![image](https://user-images.githubusercontent.com/39756072/225828333-b17d723d-c429-4a14-bad0-1c1b4e92f1e8.png)

* in_rise_thr --> generally 50%.

* out_rise_thr --> generally 50%

Now consider fall waverofrm

![image](https://user-images.githubusercontent.com/39756072/225828601-26f8e7b0-a6fa-4b1d-ae45-e1ab33da4004.png)

* in_fall_thr --> generally 50%

* out_fall_thr --> generally 50%

All 4 are used to calculate delay. Rise variables use to calculate rise delay and fall for fall delay.

***

## 2.4.2 Propagation delay and transition time

In case we have negative delay coming, it is because of wrong threshold pick. So, picking right value of threshold is necessary (Not always 50%).

Another reason for negative delay is, if you have huge wire delays, so output waveform curve will be very odd. It can lead to negative slew.

***

***
