# 3.1 Labs for CMOS inverter ngspice simulations

## 3.1.1 IO Placer Revision

In openLANE we can make changes on the fly. In current floorplan, all pins at equidistant (As seen in magic). We can change it by "FP_IO_MODE" variable.

Currently, this variable set to 1. Change it to 2.

We can see in the below image that when we change the variable to 2 all the pins adjusted in lower left corner only instead of around whole design.

![image](https://user-images.githubusercontent.com/39756072/225837300-529b7e03-ed80-400f-bc10-83840282dd07.png)

***

## 3.1.2 SPICE deck creation for CMOS inverter

**SPICE deck**

    > It has component connectivity

    > Inputs given for simulation
 
    > Tap points for output

    > Component values:

        > Values of pmos and nmos

        > Channel width and length

        > pmos should be wider than nmos usually

        > output load

        > Input voltage and supply voltage

    > Identify nodes

    > Name nodes

![image](https://user-images.githubusercontent.com/39756072/225838461-34e02dcd-63f5-4db2-8b25-8fd45a6fb19f.png)

***

## 3.1.3 SPICE simulation lab for CMOS inverter

All the components of SPICE deck we mentioned above are shown in the below image as SPICE code along with circuit diagram.

![image](https://user-images.githubusercontent.com/39756072/225839159-caef1a0c-58f6-4083-9ef6-9e7536c42b85.png)

SPICE simulation will be done for the following waveform spec: 

![image](https://user-images.githubusercontent.com/39756072/225839485-038481d9-f244-4412-8560-f8caaf119fc3.png)

***

## 3.1.4 Switching threshold Vm

Generally, (W/L) ratio of pmos > (W/L) ratio of nmos.

    > Shape of waveform will be same but CMOS would be more robust if above condition is met.

    > Switching threshold is a point where Vin = Vout. Switching threshold point shifts right when we pick bigger pmos compared to nmos.

![image](https://user-images.githubusercontent.com/39756072/225840841-ef86b444-d044-4c75-9055-b9136c2b74b4.png)

![image](https://user-images.githubusercontent.com/39756072/225840982-6646ddb6-b813-4897-9823-0e1334c2c203.png)

***

## 3.1.5 Static and dynamic simulation of CMOS inverter

Suppose we have following W/L ratios of pmos and nmos. We can calculate value of switching threshold for all of these and see robustness of CMOS inverter.

![image](https://user-images.githubusercontent.com/39756072/225841670-4be852e0-b79e-45fc-a3cf-b8b77735b266.png)

And the SPICE circuit taken is below:

![image](https://user-images.githubusercontent.com/39756072/225841815-7abdd804-73c1-4f73-88cf-0b3ebb5d648e.png)

We run the circuit and create plots. These are DC characteristic curve.

![image](https://user-images.githubusercontent.com/39756072/225842026-6ec36c5e-a10b-4c41-a53b-fe9d5c8f38ca.png)

Now, if we give Vin as pulse and do transient analysis.

![image](https://user-images.githubusercontent.com/39756072/225842351-f66100d2-d355-4a4d-a8f9-7ec8667288d3.png)

If we run and plot the curve for this.

![image](https://user-images.githubusercontent.com/39756072/225842570-0857623c-22b9-403e-a8e2-238bdad9c579.png)

Zoom on this and calculate delay values.

![image](https://user-images.githubusercontent.com/39756072/225842869-6d1e86bd-8ade-4fc1-a191-ec55ff4e4930.png)

Delay value in case of equal size transistors is given in above image.

***

## 3.1.6 Lab steps to git clone vsdstdcelldesign

Steps to clone the directory from git and opening already created magic file.

![image](https://user-images.githubusercontent.com/39756072/225843307-17665d14-9d03-48d7-ba8e-53cf1220c3e8.png)

![image](https://user-images.githubusercontent.com/39756072/225843423-8bd0e20c-a994-4102-a3d8-fe60b77af835.png)

Selecting pmos and nmos layer.

![image](https://user-images.githubusercontent.com/39756072/225843472-63b49121-9ac4-4184-81fd-f53f6c22165d.png)

![image](https://user-images.githubusercontent.com/39756072/225843482-054786f9-a6cf-4490-96d6-2fa6b92c031a.png)

***

***

# 3.2 Inception of layout and CMOS fabrication process

## 3.2.1 Create Active regions

**STEP 1: Selecting a substrate**

All elements of a chip is fabricated on a substrate. There are certain properties we look for while choosing a substrate. A p-type silicon substrate have properties like:

    > High resistivity

    > Doping level -> Substrate doping should be less than well doping

    > Orientation -> 100

![image](https://user-images.githubusercontent.com/39756072/225847314-3ddcf4e0-2eb7-483d-a011-9dbd396e64b8.png)

**STEP 2: Creating active region for transistors**

Active regions are pockets in which pmos and noms are created.

Some important terms:

1. Photoresist --> Like a camera film on which we are going to do some process

2. Mask --> No chemical reaction take place to region which is under mask when exposed to UV light.

We take substrate. Add SiO2 layer, then add Si3N4 layer. Add photoresist layer and create masks (This red region is mask).

![image](https://user-images.githubusercontent.com/39756072/225847890-6eac826d-8634-46c1-9431-d5840303510c.png)

Result of above is:

![image](https://user-images.githubusercontent.com/39756072/225848265-dfd1f95a-f15a-4750-b21b-3907dbf0133e.png)

Now, we remove the masks

![image](https://user-images.githubusercontent.com/39756072/225848386-5cfc037f-cb61-4cfd-8b93-034888862403.png)

And we will remove the Si3N4 layer also.

![image](https://user-images.githubusercontent.com/39756072/225848504-02e0cb83-74f8-4aa0-90c3-ae02d4b729b1.png)

And finally photoresist is chemically removed.

![image](https://user-images.githubusercontent.com/39756072/225848595-0face77b-b3d2-4fbc-ad7a-1d593fd7f92f.png)

It is placed in oxidation furnace and it will lead to SiO2 to grow. This process is called LOCOS (LOCal Oxidation of Silicon), to result in following:

![image](https://user-images.githubusercontent.com/39756072/225848703-71952d0f-e342-4423-bff5-56b53f4585a6.png)

Now, Si3N4 stripped using hot phosphoric acid.

![image](https://user-images.githubusercontent.com/39756072/225849098-d2665801-d80a-442d-9f76-795d6d882acb.png)

***

## 3.2.2 Formation of N-well and P-well

***

## 3.2.3 Formation of gate terminal

***

## 3.2.4 Lightly doped drain (LDD) formation

***

## 3.2.5 Source and drain formation

***

## 3.2.6 Local interconnect formation

***

## 3.2.7 Higher level metal formation

***

## 3.2.8 Lab introduction to Sky130 basic layers layout and LEF using inverter

***

## 3.2.9 Lab steps to create std cell layout and extract spice netlist

***

***

# 3.3 Sky130 Tech File Labs

**SPICE simulation**

SPICE file:

![image](https://user-images.githubusercontent.com/39756072/225843659-9c0c346f-96ac-4ae5-b0ea-dde93c321f50.png)

Earlier load was 0.24fF, so there were some spikes.

![image](https://user-images.githubusercontent.com/39756072/225843833-316efe2c-9f48-43ab-92f3-85e70a6d8192.png)

Changing the load to 2fF. Now waveform more crisp.

![image](https://user-images.githubusercontent.com/39756072/225843917-dcb919d8-f0aa-4d16-a4b9-5b1fcd1ae6b4.png)

***

***
