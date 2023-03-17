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

**STEP 3: N-well and P-well formation**

Both well cannot be created at the same time. Protect one region while creating the other one. Allow photoresist to all and mast one region to protect.

![image](https://user-images.githubusercontent.com/39756072/225850005-7c73f030-35c2-4fbe-b88d-47ee574b3d4c.png)

No remove mask. Create p-well. We use Boron (p-type) for p-well using ion implantation. Oxide layer gets slightly damaged by ion implantation.

![image](https://user-images.githubusercontent.com/39756072/225850310-858b881c-81f3-4579-850f-e0d46c130cf0.png)

![image](https://user-images.githubusercontent.com/39756072/225850457-c42800fd-2bb6-480d-bc10-0420d1790591.png)

Now, similarly create N-well using Phosphorus (N-type). This is at 400keV instead of 200keV because P is heavier than B.

![image](https://user-images.githubusercontent.com/39756072/225850641-81c619ca-73ff-4af7-9b5f-f023878860cb.png)

![image](https://user-images.githubusercontent.com/39756072/225850770-54736cd7-2e1e-48c0-851d-a0e6b85725d7.png)

Put it in high temperature furnace to drive in the substrate.

![image](https://user-images.githubusercontent.com/39756072/225851004-cc83ebaf-3102-4377-abb0-c9b94ea555ab.png)

![image](https://user-images.githubusercontent.com/39756072/225851110-19e8a6af-1c69-4944-bae2-8cc1ad133784.png)

***

## 3.2.3 Formation of gate terminal

**STEP 4: Formation of Gate**

At gate terminal we control threshold voltage. So it is very important as Vt is turning on voltage. Vt dependent on doping concentration and oxide capacitance. These are 2 important parameters during fabrication. Their dependency can be seen in below snippet:

![image](https://user-images.githubusercontent.com/39756072/225851764-321bd16d-4a91-4587-bfa3-be529c53133f.png)

Add photoresist and mask over N-well. Dose of Boron with 60KeV (low energy because we want on surface only). Dose of Boron is maintained in such a fashion that we attain required doping concentration which depend on Vt.

![image](https://user-images.githubusercontent.com/39756072/225852303-4d6bff3c-2230-460e-a685-43cb181272ba.png)

![image](https://user-images.githubusercontent.com/39756072/225852426-2cafd5e5-6c43-494b-a653-2bb753f5a903.png)

Repeat same step with Arsenic on other half also.

![image](https://user-images.githubusercontent.com/39756072/225852510-c7003306-5823-46b7-a2c1-0de5c2746ef6.png)

![image](https://user-images.githubusercontent.com/39756072/225852624-aeea5f18-624f-4536-9175-75cffb8b9503.png)

Now since our oxide layer gets damaged over the process. So, how to restore it?

Remove oxide layer using HF acid. Then re-grow oxide layer again to give high quality oxide layer. (Around 10nm thick)

![image](https://user-images.githubusercontent.com/39756072/225852987-8b815120-0999-4d81-9095-f10f93da2a65.png)

Oxide cap controlled by oxide thickness. (So, another parameter crucial for Vt).

Now, grow thick polysilicon layer over whole substrate (Around 400nm thick)

![image](https://user-images.githubusercontent.com/39756072/225853059-808b3e77-ce20-46eb-bbd1-d7cb29696c5f.png)

For low resistance, we implant N-type ion (Arsenic or Phosphorus) over whole thing.

![image](https://user-images.githubusercontent.com/39756072/225853330-8a59f3da-fe4a-43b4-a265-0e17a8f388c2.png)

Apply mask and photoresistive where gate needs to be formed.

![image](https://user-images.githubusercontent.com/39756072/225853405-c9be4719-d15e-4e7e-acdc-0198359825ce.png)

Remove mask and excess polysilicon layer.

![image](https://user-images.githubusercontent.com/39756072/225853826-66723031-c293-44cd-a024-8c98c4ef7ab2.png)

Remove photoresistive layer.

![image](https://user-images.githubusercontent.com/39756072/225853894-e1de122e-8867-47d7-b484-641147843c65.png)

***

## 3.2.4 Lightly doped drain (LDD) formation

**STEP 5: Lightly doped drain (LDD) formation**

We need P+ P- N for constructing PMOS and similarly N+ N- P for NMOS. The P- and N- are called LDD. Whereas P+ and N+ are source and drain.

There are 2 reasons that we need LDD (P- and N-):
    1. Hot electron effect
        > When device size reduces --> electric field increases.
        > High energy carriers break Si-Si bonds.
        > Energy becomes so high that it break 3.2eV barrier between SiO2 conduction band.-Si bonds.

    2. Short channel effect
        > For short channels, drain fields penetrates channel
        > Thus, it becomes very difficult for gate to control drain and source current.

Create mask and photoresistive layer over n-well. Add Phosphorus (n-type) over p-well.

![image](https://user-images.githubusercontent.com/39756072/225856422-57227fda-0bdd-42b6-943c-9a2d709d5391.png)

![image](https://user-images.githubusercontent.com/39756072/225856493-838f512d-95c6-4839-bc1c-f82eae3917f5.png)

Do same step over n-well as well using Boron.

![image](https://user-images.githubusercontent.com/39756072/225856552-b679c5a2-7d93-4265-9cb9-e85b8b5f31f4.png)

![image](https://user-images.githubusercontent.com/39756072/225856596-b132a6e5-72c3-4a9d-a23c-2827a6f8f5b8.png)

To protect these regions when we will create actual drain and source regions, we need some spacers. To create spacer deposit thick Si3N4 or SiO2 layer over whole substrate.

![image](https://user-images.githubusercontent.com/39756072/225856863-6a9b5bc3-7e4f-45a7-8a44-1c0f405624f5.png)

Do plasma anisotropic etching to remove Si3N4 or SiO2 layer from around gate. These green are side spacers use to protect LDD from drain or source.

![image](https://user-images.githubusercontent.com/39756072/225857009-e5441a5a-0fb4-4267-ab91-2a519ea6a243.png)

***

## 3.2.5 Source and drain formation

**STEP 6: Source and Drain formation**

Add small layer of SiO2 to avoid channeling issue.

Channeling issue --> When you do too much ion implantation, if vector velocity of ion matches with that of crystaline structure of p-type susbtrate, ion might go deep to p-substrate.

![image](https://user-images.githubusercontent.com/39756072/225857542-91c2b1cf-0d2e-480f-bc10-cc31ad3b3767.png)

Add photoresist and mask over N-well. Remove mask and implant Arsenic at 75keV.

![image](https://user-images.githubusercontent.com/39756072/225858017-5e3a8162-17b7-4d58-90df-70f9962ca061.png)

![image](https://user-images.githubusercontent.com/39756072/225858337-4a90ae61-6401-4b0b-8657-30f50a43b9c3.png)

Repeat same steps on other side with Boron at 50keV.

![image](https://user-images.githubusercontent.com/39756072/225858394-52385157-0be8-4611-a933-b82567bb7464.png)

![image](https://user-images.githubusercontent.com/39756072/225858429-fdd09b16-73b9-408b-a365-881f166a7377.png)

Put this in high temperature furnace to drive in these layers. This is called high temperature annealing.

![image](https://user-images.githubusercontent.com/39756072/225858631-7a04830b-3db5-4329-b5e6-1d8a29173d3d.png)

***

## 3.2.6 Local interconnect formation

**STEP 7: Steps to form contacts and interconnects (local)**

Remove thin oxide layer we deposit earlier using HF.

![image](https://user-images.githubusercontent.com/39756072/225859625-0a058668-44af-4070-baa1-8727d663e95e.png)

We deposit Titanium (Ti) (very low resistivity) on wafer surface using sputtering.

Sputtering --> Argon gas is bombarded on Titanium metal. Therefore, Ti atoms sputter and deposit on substrate.

![image](https://user-images.githubusercontent.com/39756072/225860121-6877baaf-64f3-49ec-b994-f7b07600e0e2.png)

![image](https://user-images.githubusercontent.com/39756072/225860151-89b7b2c3-78e9-478a-86d3-4110b18e147e.png)

Wafer heated at about 650 - 700 degree celsius in N2 ambient for 60 sec. This is done so that titanium react with drain, source and gate. It results in TiSi2 low resistant layer.

![image](https://user-images.githubusercontent.com/39756072/225860505-92fdf52a-1efe-4c5a-984f-be9b6f928108.png)

![image](https://user-images.githubusercontent.com/39756072/225860756-ce52f3cb-7471-4ab5-a694-866bf5f52895.png)

Add mask and photoresistive layer over region where we want pins/contacts.

![image](https://user-images.githubusercontent.com/39756072/225861157-40b1a2ef-8c8d-4b44-b24f-49ad0ea4f566.png)

Remove mask. TiN is etched using RCA cleaning.

RCA solution made of:

    > 5 parts de-ionised water (H2O)

    > 1 part Ammonium hydroxide (NH4OH)

    > 1 part Hydrogen Peroxide (H2O2)

![image](https://user-images.githubusercontent.com/39756072/225861676-093f1d69-4cd5-4566-bfab-c12f0d05f58c.png)

Remove photoresist layer.

![image](https://user-images.githubusercontent.com/39756072/225862052-20131589-91de-4362-acd1-f47731d30e61.png)

***

## 3.2.7 Higher level metal formation

**STEP 8: Higher level metal formation**

Our surface is non linear so first we will make it plane. 1um SiO2 layer doped with P or B (Known as phosphosilicate glass or borophosphosilicate glass) deposited on wafer surface. (P used because it takes care of Na+ which float in SiO2 and B used because it helps to reduce temperature).

![image](https://user-images.githubusercontent.com/39756072/225863279-24582d9f-ee57-4751-aa48-7af94653b1b3.png)

Polish the surface to get flat surface. This is called chemical mechanical polishing (CMP).

![image](https://user-images.githubusercontent.com/39756072/225863384-4215f13c-e7c5-45f6-9b32-2b67d16c7360.png)

Add mask and photoresistive layer

![image](https://user-images.githubusercontent.com/39756072/225863857-2c4f99f4-0291-43ee-a2d5-1c842a90ab37.png)

Remove mask and etch of SiO2. Remove photoresistive layer.

![image](https://user-images.githubusercontent.com/39756072/225864501-d7414a32-c368-4dcc-b339-2570d217073e.png)

Add thin layer of TiN. Because it act as very good addition to SiO2 and good barrier between bottom interconnect and top interconnect.

![image](https://user-images.githubusercontent.com/39756072/225864835-3a2099f1-7aa4-495c-85c3-f74ed4d8ecf1.png)

Add tungsten layer. And again do CMP for polishing.

![image](https://user-images.githubusercontent.com/39756072/225865169-cc728f82-e16a-455e-ab7a-83195f15504e.png)

![image](https://user-images.githubusercontent.com/39756072/225865314-bf17da62-c463-4df8-b74a-ba1da5a1c32c.png)

Add aluminum (Al) layer

![image](https://user-images.githubusercontent.com/39756072/225865423-72e08055-75a8-4889-97a4-dfddb4e8bb33.png)

Add mask and photoresistive layer.

![image](https://user-images.githubusercontent.com/39756072/225865621-5fd11892-bab5-41f0-aa9b-29738597b325.png)

Remove mask and etch off the Al layer.

![image](https://user-images.githubusercontent.com/39756072/225865686-428f3018-664d-4f90-99b1-e44383edc2e1.png)

Remove photoresistive layer.

![image](https://user-images.githubusercontent.com/39756072/225865814-1437f73e-afb2-4ed3-8b49-030740f31b75.png)

Do SiO2 deposition and CMP.

![image](https://user-images.githubusercontent.com/39756072/225865875-ca83f683-8ac9-446a-8938-d372ab131488.png)

Use mask to define contact holes.

![image](https://user-images.githubusercontent.com/39756072/225866100-43af39a2-718d-42e0-bf07-f9b75dd5ce5e.png)

Deposit a thin TiN layer and tungsten contacts.

![image](https://user-images.githubusercontent.com/39756072/225866177-4d082838-92d3-40fe-9dad-3df8de32c792.png)

![image](https://user-images.githubusercontent.com/39756072/225866341-af3be8b4-c4ec-4d95-b378-225c42a300ae.png)

Use a mask to define following pattern.

![image](https://user-images.githubusercontent.com/39756072/225866409-de3102ca-ed44-4ff5-9412-6bb754df03b7.png)

Add a layer of dielectric Si3N4 to protect the chip.

![image](https://user-images.githubusercontent.com/39756072/225866679-207e9d45-132e-46b1-85ef-6026c93057c6.png)

Use final mask to open contact holes in this layer.

![image](https://user-images.githubusercontent.com/39756072/225866877-92bc27db-f97e-420a-be06-511500721d17.png)

Total 16 times mask are used so the whole process is called 16-Mask process.

***

## 3.2.8 Lab introduction to Sky130 basic layers layout and LEF using inverter

Selecting pmos and nmos layer.

![image](https://user-images.githubusercontent.com/39756072/225843472-63b49121-9ac4-4184-81fd-f53f6c22165d.png)

![image](https://user-images.githubusercontent.com/39756072/225843482-054786f9-a6cf-4490-96d6-2fa6b92c031a.png)

***

## 3.2.9 Lab steps to create std cell layout and extract spice netlist

Do extract all to dump out SPICE file

![image](https://user-images.githubusercontent.com/39756072/225869925-a0773dc1-f66e-440d-956c-a99d2145dd7f.png)

![image](https://user-images.githubusercontent.com/39756072/225870092-1a96c627-bb00-4a53-a533-971cc0151fcb.png)

A spice file is dumped out

![image](https://user-images.githubusercontent.com/39756072/225868986-2263441d-d0ca-4414-9eed-af86ff51d07a.png)

SPICE file sample

![image](https://user-images.githubusercontent.com/39756072/225869012-a3a72f1e-1c7c-469a-b1d4-1ca02db50a89.png)

***

***

# 3.3 Sky130 Tech File Labs

## 3.3.1 Lab steps to create final SPICE deck using Sky130 tech

![image](https://user-images.githubusercontent.com/39756072/225880629-a9d7352e-7de8-46bb-9c7e-5a4d683cdaee.png)

Above is the original SPICE deck dumped out.

We need to make some modifications to the above SPICE deck and create it like below:

![image](https://user-images.githubusercontent.com/39756072/225880816-d1c37ffe-c65f-41c6-88cb-0425657bc93d.png)

***

## 3.3.2 Lab steps to characterize inverter using sky130 model files

Now with the updated SPICE deck we will do simulation

SPICE file:

![image](https://user-images.githubusercontent.com/39756072/225843659-9c0c346f-96ac-4ae5-b0ea-dde93c321f50.png)

Earlier load was 0.24fF, so there were some spikes.

![image](https://user-images.githubusercontent.com/39756072/225843833-316efe2c-9f48-43ab-92f3-85e70a6d8192.png)

Changing the load to 2fF. Now waveform more crisp.

![image](https://user-images.githubusercontent.com/39756072/225843917-dcb919d8-f0aa-4d16-a4b9-5b1fcd1ae6b4.png)

Now, we will calculate rise time.

![image](https://user-images.githubusercontent.com/39756072/225882003-216d11bf-4caf-4881-b153-b8045fe27264.png)

![image](https://user-images.githubusercontent.com/39756072/225882023-1d02e2f1-f4f1-4001-aaeb-22274c71d2e9.png)

![image](https://user-images.githubusercontent.com/39756072/225882038-fdf9b834-e4b2-42f6-9866-ba521c3b28fc.png)

![image](https://user-images.githubusercontent.com/39756072/225882256-e34e92ef-ec20-497c-9c72-4ea99c06fee6.png)

![image](https://user-images.githubusercontent.com/39756072/225882444-354df486-4664-4cfb-a480-ec4545dd6495.png)

![image](https://user-images.githubusercontent.com/39756072/225882475-14e38d3a-a5f4-4a9d-a20e-d5dec7ff8c39.png)

RISE DELAY = 0.06ns

![image](https://user-images.githubusercontent.com/39756072/225882503-dc3d8ec5-fd5c-4519-aac3-679c0fbbd530.png)

FALL DELAY = 0.06ns

***

## 3.3.3 Lab introduction to Sky130 pdk's and steps to download labs

![image](https://user-images.githubusercontent.com/39756072/225882826-2e704fab-6b75-4f07-b9a1-0708aeeedd75.png)

![image](https://user-images.githubusercontent.com/39756072/225882903-a3e39b6d-5a60-4d64-b8c7-bbdb2ead7cab.png)

![image](https://user-images.githubusercontent.com/39756072/225882926-f91d43c9-10f3-472e-a31a-6989e235b32f.png)

***

## 3.3.4 Lab introduction to Magic and steps to load Sky130 tech-rules

![image](https://user-images.githubusercontent.com/39756072/225882956-3610dd94-68af-4878-b0d5-3bcd9fb836cd.png)

![image](https://user-images.githubusercontent.com/39756072/225882975-c9e73ac1-6f4c-428f-9216-bd979e327f51.png)

![image](https://user-images.githubusercontent.com/39756072/225882990-ec635507-16ab-430e-b033-a0e57b4f80f5.png)

![image](https://user-images.githubusercontent.com/39756072/225883748-c64bcdcd-ad10-4b13-b934-cfde3f0c7aa2.png)

![image](https://user-images.githubusercontent.com/39756072/225883816-936b1766-9dad-4b38-8695-356e6bf4faec.png)

![image](https://user-images.githubusercontent.com/39756072/225883916-d4b04548-c03d-4f37-97a3-f230bd9da869.png)

![image](https://user-images.githubusercontent.com/39756072/225883943-a7c3f226-87ce-45ac-b9d2-71b7156dc5b9.png)

***

## 3.3.5 Lab exercise to fix poly.9 error in Sky130 tech-file and to implement poly resistor spacing to diff and tap

![image](https://user-images.githubusercontent.com/39756072/225884076-d9ace072-2aaf-4d1e-9eac-f8fdc0d93e7b.png)

![image](https://user-images.githubusercontent.com/39756072/225884113-c37c0894-e881-476c-95d4-758f2055b22f.png)

![image](https://user-images.githubusercontent.com/39756072/225884134-6aa64b87-5052-4055-932d-8ad997d58026.png)

![image](https://user-images.githubusercontent.com/39756072/225884167-c10a12d6-aa4a-4035-a8f0-7a05e1d82a3c.png)

![image](https://user-images.githubusercontent.com/39756072/225884193-9b28b8be-5017-4cc1-a921-ddee0c88610a.png)

![image](https://user-images.githubusercontent.com/39756072/225884214-13272ee9-e8a7-4514-8323-51c6fd1d649b.png)

![image](https://user-images.githubusercontent.com/39756072/225884238-36fa83af-e282-4a11-b708-530a3a7117b9.png)

It is not showing DRC rule violation though it should as 0.21um > 0.15um. So, we will check tech file.

![image](https://user-images.githubusercontent.com/39756072/225884750-38040c81-2db7-40e3-b5e3-44d42dc904fc.png)

We made some changes in tech file

![image](https://user-images.githubusercontent.com/39756072/225884806-8bd63592-ab0a-4b85-96da-4e39f7f4a333.png)

![image](https://user-images.githubusercontent.com/39756072/225885101-2c45d426-dfea-472a-b366-450dbfc8d972.png)

***

## 3.3.6 Lab challenge exercise to describe DRC error as geometrical construct

Open nwell.mag

![image](https://user-images.githubusercontent.com/39756072/225885577-8bc745ac-819c-4f6f-b35d-bd6feca55a70.png)

![image](https://user-images.githubusercontent.com/39756072/225885599-fce6cf50-0bc2-435f-b5eb-f039653f4014.png)

![image](https://user-images.githubusercontent.com/39756072/225885727-fab561c7-26ce-4101-8b0c-4d550d8e3f5a.png)

![image](https://user-images.githubusercontent.com/39756072/225885756-b7c7d471-0a13-4b09-8524-80627c90ed7e.png)

![image](https://user-images.githubusercontent.com/39756072/225885764-e755b5aa-9084-4263-9c9c-e83ee57fc5ad.png)

![image](https://user-images.githubusercontent.com/39756072/225885798-f657f3de-dd1d-45f4-8239-5670571abf64.png)

![image](https://user-images.githubusercontent.com/39756072/225885807-fafa079b-c3ad-453c-a91a-2a449e5f9f1c.png)

![image](https://user-images.githubusercontent.com/39756072/225885847-6bab93ed-1310-4076-91c9-f552823be807.png)

![image](https://user-images.githubusercontent.com/39756072/225885864-215b5397-de0f-4baf-9355-5bdf7144044e.png)

![image](https://user-images.githubusercontent.com/39756072/225885886-b0808f7b-ef00-4ba3-a353-036b17d6e616.png)

![image](https://user-images.githubusercontent.com/39756072/225885898-d7faa0df-0e0d-412a-a0e3-84a65adbef67.png)

***

## 3.3.7 Lab challenge to find missing or incorrect rules and fix them

N-well should have n-contact, if not then it should give error. Here error is not coming. So, we will edit tech file and produce the error.

Add following lines to tech file:

![image](https://user-images.githubusercontent.com/39756072/225886326-ca00bc4f-bb5a-4857-8e3a-212b9906e064.png)

Also, make following edits to tech file:

![image](https://user-images.githubusercontent.com/39756072/225886452-6582c9df-41f3-461e-a8d8-33a739687ed3.png)

Now, all Nwell without N-contact are highlighted.

![image](https://user-images.githubusercontent.com/39756072/225887239-0f384966-2076-4d7c-b092-103190cadcd6.png)

Now, we will add ncontact to one of the n well and see that it is no longer highlighted.

![image](https://user-images.githubusercontent.com/39756072/225887326-9e681668-7586-4416-aa48-c96e067eed08.png)

***

***
