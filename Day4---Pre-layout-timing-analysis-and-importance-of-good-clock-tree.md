# 4.1 Timing modelling using delay tables

## 4.1.1 Lab steps to convert grid info to track info

![image](https://user-images.githubusercontent.com/39756072/225966512-8e13ed25-54f7-47c1-9863-a38aef53cab0.png)

![image](https://user-images.githubusercontent.com/39756072/225966560-89981659-efff-472f-b3e0-c0c090037149.png)

![image](https://user-images.githubusercontent.com/39756072/225966697-aa536f19-99d1-4efa-bf9c-898dcdf0124d.png)

Press "g" to switch on grid.

![image](https://user-images.githubusercontent.com/39756072/225968386-0436ac3f-9192-42e8-8686-f658c044f0ae.png)

![image](https://user-images.githubusercontent.com/39756072/225968806-7e71bd0c-8f80-4c4a-bc07-d84cb990e9a2.png)

A and Y are on intersection of grid so that means routing can reach that position.

![image](https://user-images.githubusercontent.com/39756072/225968823-b6ff486b-9a49-41f0-9b3e-aeeffdd58603.png)

***

## 4.1.2 Lab steps to convert magic layout to std cell LEF

Following are steps to set up port

![image](https://user-images.githubusercontent.com/39756072/225969728-76ceac43-70e6-49d3-8da3-e1a06c290243.png)

![image](https://user-images.githubusercontent.com/39756072/225969779-590d9e81-8985-497a-bea6-fc871481184e.png)

![image](https://user-images.githubusercontent.com/39756072/225969851-7182d755-6a56-41e3-9d9a-ec901476d925.png)

![image](https://user-images.githubusercontent.com/39756072/225969878-9a9e33b0-97c7-4f77-b0e9-9b2a77c78647.png)

Writing LEF:

![image](https://user-images.githubusercontent.com/39756072/225970457-0158c417-2908-4fd2-98db-752aa4e336bf.png)

![image](https://user-images.githubusercontent.com/39756072/225970508-a578899c-c956-48ef-8b27-47ceace814aa.png)

LEF file:

![image](https://user-images.githubusercontent.com/39756072/225971010-47d7ffac-b810-4e48-ab0e-1e0d0afd3688.png)

***

## 4.1.3 Introduction to timing libs and steps to include new cell in synthesis

![image](https://user-images.githubusercontent.com/39756072/225971648-9abd3de1-2ee3-422f-a867-b88000de0296.png)

![image](https://user-images.githubusercontent.com/39756072/225971667-ecd2d393-2525-4799-a51f-21f58659cde7.png)

![image](https://user-images.githubusercontent.com/39756072/225971719-51480f2d-c4c9-4dd0-b078-a8fecb3bff27.png)

![image](https://user-images.githubusercontent.com/39756072/225971906-494c4ef9-3128-4fd5-8dda-83ee96031bd0.png)

![image](https://user-images.githubusercontent.com/39756072/225972139-01a92d7a-035e-45a0-89cc-3bd7004f1090.png)

Adding liberties to the flow as fastest, slowest and typical. 

![image](https://user-images.githubusercontent.com/39756072/225972165-faa0b249-a646-44c9-bbe1-50b9f1878362.png)

***

## 4.1.4 Introduction to delay tables

Clock Gating – We can imagine 2 different types of clock gating one with ‘and’ and other with ‘or’. When using the ‘and’ gate ‘EN’ signal needs to be always ‘High’ whereas in ‘or’ gate the ‘EN’ signal needs to be always ‘Low’.

![image](https://user-images.githubusercontent.com/39756072/225975567-c92ed993-8c38-4042-82c3-88a229c0a179.png)

Now the question arises can be replace the pre-existing buffers in out CTS with an AND gate for performing effective clock gating ? To answer that we need to investigate certain timing characteristics of the cell replaced and the Buffer cell.

![image](https://user-images.githubusercontent.com/39756072/225975620-53ccd313-8d62-4486-9d6c-85d14836a020.png)

In order to replace the cell we need to characterize them and to characterize them VLSi engineers came up with a solution called as Delay Tables.

Delay tables are nothing but delay values of the cell when the input transition time and output load are varied within certain ranges and those are then characterized and saved in the liberty.

![image](https://user-images.githubusercontent.com/39756072/225975673-527c0b18-fd32-4987-bc94-3c5e53dc0186.png)

So, if the delay tables are effectively matching with the updated cell, we can replace the current cells with new ones to which can have a variety of advantages.


***

## 4.1.5 Lab steps to configure synthesis settings to fix slack and include vsdinv

![image](https://user-images.githubusercontent.com/39756072/225976026-b15f6280-3b93-4273-bdbc-59105bca3903.png)

![image](https://user-images.githubusercontent.com/39756072/225976047-ed6dba75-433d-4837-91c8-04304b7a832f.png)

![image](https://user-images.githubusercontent.com/39756072/225976088-1e54020c-ed5a-4a7f-b481-fa10250778ed.png)

![image](https://user-images.githubusercontent.com/39756072/225976178-e4cd2c23-177d-4912-8153-d9a46720bd9d.png)

![image](https://user-images.githubusercontent.com/39756072/225976209-57785bb9-17b6-49b6-8cc8-705dc74d1b66.png)

Area is 147950.6464 and tns is -3232.44 and wns is -26.53.

Now, we will change the synthesis strategy to "delay 1" and synthesis sizing to 1.

![image](https://user-images.githubusercontent.com/39756072/225976226-3745178b-0d5a-4281-9ea5-7112970593b2.png)

![image](https://user-images.githubusercontent.com/39756072/225976244-07aa6166-b1b3-49f9-baf2-d954cb2b63ac.png)

![image](https://user-images.githubusercontent.com/39756072/225976258-deb2c761-768e-48df-8286-7eff1d64a39b.png)

We can clearly see that slack has improved.

Merged LEF can be seen as and we can see out cell in this:

![image](https://user-images.githubusercontent.com/39756072/225977021-32e3693d-1d30-4aff-8c94-288c07917c58.png)

# 4.2 Timing Analysis with ideal clock using openSTA

## 4.2.1 Setup timing analysis and introduction to flip-flop setup time


## 4.2.2 Introduction to clock jitter and uncertainty


## 4.2.3 Lab steps to configure OpenSTA for post-synth timing analysis

![image](https://user-images.githubusercontent.com/39756072/225978781-d9e90cca-6a99-4e8b-8a8f-4f51b02da5f6.png)

![image](https://user-images.githubusercontent.com/39756072/225978800-d18dc701-f305-44d5-a23e-32ae8f6524e7.png)

Copy base.sdc and make necessary changes

![image](https://user-images.githubusercontent.com/39756072/225978843-a645abcd-8983-46e3-8c73-e19c15ad7aaa.png)

Decide synth_cap_load from lib as input pin cap of your driving cell.

![image](https://user-images.githubusercontent.com/39756072/225978913-413e6fa5-2a47-4759-8bd2-209a8a61bf6e.png)

![image](https://user-images.githubusercontent.com/39756072/225978924-0deb12cb-eed9-461f-8c7e-f0272f8eedb3.png)

Running stand alone STA

![image](https://user-images.githubusercontent.com/39756072/225979459-a29fae64-2c4c-4339-8660-8d60d6ef9ad0.png)

![image](https://user-images.githubusercontent.com/39756072/225979480-ff1b72e0-a4f9-42d9-bcd2-d876805ea457.png)

![image](https://user-images.githubusercontent.com/39756072/225979491-339db887-f81e-47ad-b5f9-a12b16be7078.png)

![image](https://user-images.githubusercontent.com/39756072/225979521-a281ef06-c859-4eea-a8de-a54924aa347c.png)

![image](https://user-images.githubusercontent.com/39756072/225979539-0756e04e-12fd-4a22-a022-bc0aea0bce51.png)

## 4.2.4 Lab steps to optimize synthesis to reduce setup violations

Since standalone STA shown 0 wns and tns, we did not do any ECO.

![image](https://user-images.githubusercontent.com/39756072/225980980-0dc2157a-602f-41bf-b46d-6a77b90d8267.png)

## 4.2.5 Lab steps to do basic timing ECO

We did not do timing ECO as our tns and wns are zero.


***

# 4.3 Clock tree synthesis TritonCTS and signal integrity.

## 4.3.3  Lab steps to run CTS using TritonCTS and verify verify CTS runs

![image](https://user-images.githubusercontent.com/39756072/225984985-6e4998a8-5946-48d1-9801-7f898c7fb4d1.png)

![image](https://user-images.githubusercontent.com/39756072/225985009-2dbcade1-a918-4a05-bf9d-eb7fd1bd74c9.png)

![image](https://user-images.githubusercontent.com/39756072/225985027-56e41b60-246b-4f7b-b1be-d0db7b648649.png)

run_cts proc looks like this:

![image](https://user-images.githubusercontent.com/39756072/225985365-8b0a192f-b5d1-421c-a06a-5f6f9d54c06c.png)

OpenROAD tool does not have syntehsis, it is done by yosys so no synthesis tcl file

![image](https://user-images.githubusercontent.com/39756072/225985534-4441a6db-036c-492b-b23a-4710a199883d.png)

![image](https://user-images.githubusercontent.com/39756072/225985577-a054498f-5a19-482f-bc87-76f0cccefdbc.png)

or_cts.tcl is in openraod directory inside scripts:

![image](https://user-images.githubusercontent.com/39756072/225985728-b335487f-27cc-4636-853e-a3d35bb25d44.png)

![image](https://user-images.githubusercontent.com/39756072/225985762-1b121396-2a74-4ddc-8cfb-3bef2fe7edcb.png)

Typical lib snapshot:

![image](https://user-images.githubusercontent.com/39756072/225985885-0114c7a7-b7ff-46f1-b889-279bbc0ed042.png)

![image](https://user-images.githubusercontent.com/39756072/225985823-6e28d089-989f-4da2-a5ea-3af1714fe697.png)

# Timing Analysis with real clocks using OpenSTA

## Lab steps to analyze timing with real clocks using oepnSTA

![image](https://user-images.githubusercontent.com/39756072/225986645-f7da3a47-ea63-439f-9d96-6caf1c864a9a.png)

![image](https://user-images.githubusercontent.com/39756072/225986661-a5c5f026-984d-4d8b-a0ee-0088a0468175.png)

![image](https://user-images.githubusercontent.com/39756072/225986704-96e50344-0ac7-4002-8813-073018fb2797.png)

![image](https://user-images.githubusercontent.com/39756072/225986744-556fa671-c681-4767-b00e-89b74349210d.png)

![image](https://user-images.githubusercontent.com/39756072/225986751-9628d80c-0546-47fa-8f64-a956544b1dee.png)

![image](https://user-images.githubusercontent.com/39756072/225986771-79bdf776-d696-4545-96a8-d752c8d25029.png)

Mostly clkbuf_1 used as clock buffers.

![image](https://user-images.githubusercontent.com/39756072/225986923-8e2a6a52-53af-473d-b70e-6fe3d0fa2531.png)

HOLD SLACK: -0.0115 slack (VIOLATED)

SETUP SLACK: 5.3783 slack (MET)

Remove the clkbuf_1 from buffer list and again rerun

![image](https://user-images.githubusercontent.com/39756072/225987128-be8965d3-064c-4653-999f-f2056625a758.png)

run_cts will error out as DEF is not changed

![image](https://user-images.githubusercontent.com/39756072/225987313-652e0219-1bc4-483a-afc1-e68820c19da7.png)

![image](https://user-images.githubusercontent.com/39756072/225987449-0f684781-bc62-4da6-b320-a95f4f653100.png)

![image](https://user-images.githubusercontent.com/39756072/225987475-2667465c-5426-4749-9a8c-33443f29d588.png)

![image](https://user-images.githubusercontent.com/39756072/225987489-92521f19-6615-4203-83c9-eb2716a4eb69.png)

![image](https://user-images.githubusercontent.com/39756072/225987501-f5175e56-0bbd-4651-b1da-c0fee50cc278.png)

Slacks are met in standalone STA run.

Now, majority of clock buffers are clkbuf_2

![image](https://user-images.githubusercontent.com/39756072/225987629-c82d2a1b-1ac3-494d-b6d4-42f099116911.png)

Skew is reported as follows:

![image](https://user-images.githubusercontent.com/39756072/225987647-26afaf03-4fd8-47d6-87c3-ea995aa994f7.png)
