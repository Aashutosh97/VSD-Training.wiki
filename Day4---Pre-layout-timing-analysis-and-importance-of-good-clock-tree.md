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

Now the question arises can be replace the pre-existing buffers in out CTS with an AND gate for performing effective clock gating ? To answer that we need to investigate certain timing characteristics of the cell replaced and the Buffer cell.

In order to replace the cell we need to characterize them and to characterize them VLSi engineers came up with a solution called as Delay Tables.

Delay tables are nothing but delay values of the cell when the input transition time and output load are varied within certain ranges and those are then characterized and saved in the liberty.

So, if the delay tables are effectively matching with the updated cell, we can replace the current cells with new ones to which can have a variety of advantages.

***

## 4.1.5 Delay tables usage part 1



***

## 4.1.6 Delay tables usage part 2

***

## 4.1.7 Lab steps to configure synthesis settings to fix slack and include vsdinv