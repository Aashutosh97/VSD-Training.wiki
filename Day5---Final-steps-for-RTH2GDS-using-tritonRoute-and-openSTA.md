# 5.1 Routing and design rule check (DRC)

## 5.1.1 Introduction to Maze Routing Lee's algorithm and it's conclusion

Any routing algorithm aims to connect 2 points in best possible way.

One such routing algorithm is maze routing (lee's algorithm)

First a grid is created. Then source and destination cells are marked. We start from source give a number "1" to each adjacent cell. Now cells adjacent to all number "1" cells are marked as "2". This process keeps on going until we reach destination. After reaching destination it seens which is the smallest path with least number of twist and turns reaching the destination and chose that. One thing to note is that hard macros act as blockages.

![image](https://user-images.githubusercontent.com/39756072/225891531-559b8e46-3441-4371-bf31-52b48e608a80.png)

![image](https://user-images.githubusercontent.com/39756072/225891630-60cb4b7c-253b-48ff-95f8-3816bf3dfc72.png)

![image](https://user-images.githubusercontent.com/39756072/225892773-9e0aeaff-f75a-4f07-8a6f-a514f2b6b0a4.png)

Possibility 1

![image](https://user-images.githubusercontent.com/39756072/225892844-9fb1276d-e886-4dd4-b60c-37a00890dd1a.png)

Possibility 2

![image](https://user-images.githubusercontent.com/39756072/225892925-43323841-5c22-484d-993b-ad7b4e108421.png)

We chose Possibility2 because less turns.

Limitations --> It is very time and memory consuming process.

***

## 5.1.2 Design rule check

There can be several DRC checks during routing. Few common DRC checks are mentioned below:

    > Minimum Width of the Wire for a layer

![image](https://user-images.githubusercontent.com/39756072/225895432-261e6a56-e5b9-4414-b732-98d89ccd8762.png)

    > Optimal Wire Pitch between two adjacent parallel wires.

![image](https://user-images.githubusercontent.com/39756072/225895391-bcc21cb0-c21c-4b5f-ab90-d53dc072d031.png)

    > Minimum Wire Spacing

![image](https://user-images.githubusercontent.com/39756072/225895349-30bc7f6d-0445-443f-8625-f3e1601635e8.png)

    > Via width

![image](https://user-images.githubusercontent.com/39756072/225895488-c6f743cb-a378-4597-919e-27d25dc8506f.png)

    > Via spacing

![image](https://user-images.githubusercontent.com/39756072/225895574-aab0856c-22c3-4f64-83d1-20f3d5d7051a.png)

***

***

# 5.2 Power Distribution Network and routing

## 5.2.1 Lab steps to build power distribution network

PDN already created during floorplan step.

![image](https://user-images.githubusercontent.com/39756072/225895959-9791850e-d4ce-4d7c-a6e6-9749ef40e64c.png)

Here pitch is 2.72. This is the reason we want height of our standard cell in the multiples of 2.72, so that it can have proper connections.

***

## 5.2.2 Lab steps from power straps to std cell power

Power is supplied in the following fashion:

From outside ----> PAD ----> RING ----> STRAP ----> STD CELL ROWS.

![image](https://user-images.githubusercontent.com/39756072/225896456-30f88c64-2abc-45db-baca-495c40e43c81.png)

## 5.2.3 Basics of global and detail routing and configure TritonRoute

Look at routing variables in readme file.

![image](https://user-images.githubusercontent.com/39756072/225896803-8efe36a0-dbfe-4d48-810f-c807e3f014ad.png)

And do run_routing step.

![image](https://user-images.githubusercontent.com/39756072/225896903-5308d899-9198-4b16-9816-c1138df0f759.png)


***

***

# 5.3 TritonRoute Features

## 5.3.1 TritonRoute feature 1 - Honors pre-processed route guides

In real life scenario, routing process is very complex. That's why TritonRoute divide the routing process in 2 different steps, that are, fast route and detail route.

![image](https://user-images.githubusercontent.com/39756072/225899254-05c8d9d9-9f03-4f52-8cf6-13601132c095.png)

Fast Route – It is coarse global route in which the whole die is divided into smaller blocks and very basic routing is performed. Output of Fast Route is routing guide and is basically fed to Detail route. It only creates grid cells and tiles in which the TritonRoute will use its algorithm for having the best routing with least twists and turns.

Detail Route – This is a more detailed routing as compared to fast route. For each net and cell. In our case this is performed by TritonRoute.

Some features of detail routes are:

1. Performs initial detailed route.

2. Honours the pre-processed routed guides from Fastroute.

3. Assumes route guides for each net satisfy inter-guide connectivity.

4. Works on MILP (mixed integer linear programming) based panel routing scheme with Intra-Layer parallel and inter-layer sequential routing framework. It means that first M1 routing will happen and after that only it will go to M2. But in same layer, routing happens parallel.

Figure below shows how transitioning happens from FastRoute to Triton Route. Initially 4 metal structures, but it will post process it finally so that each metal layers is consistent i.e. M1 is in vertical direction and M2 is in Horizontal direction which should be orthogonal to each other.

![image](https://user-images.githubusercontent.com/39756072/225902993-fad5fcd1-3cb6-4289-9fa9-81bfb5631064.png)

## 5.3.2 TritonRoute Feature 2 & 3 - Inter-guide connectivity and intra-&inter-layer routing

Two guides are connected if:

    1. they are on same metal layer with touching edges

    2. they are on neighboring metal layers with a non zero vertically overlapped area

Each unconnected terminal (pin of a standard cell instance) should have it's pin shape overlapped by route guide.

In the same layer say metal 1, routing happens parallely. But metal 2 routing will start only and only when metal 1 routing is completed.

![image](https://user-images.githubusercontent.com/39756072/225904298-73e42a1f-9d04-479e-9167-0f4f7215d7f6.png)

## 5.3.3 TritonRoute method to handle connectivity

Input needed by TritonRoute are LEF, DEF and Pre-processed route guides. Output is detailed routing solution with minimum wire length. It must follow DRC, connectivity constraints and routing guides.

Routing algorithm:

![image](https://user-images.githubusercontent.com/39756072/225905952-d8771ee2-9993-4e88-a053-5c81ebebdc7f.png)

## 5.3.4 Routing topology algorithm and final files list post-route

Routing is finished and at the end total violations turn to 0.

Number of iterations run are 57.

![image](https://user-images.githubusercontent.com/39756072/225896967-21bf88e0-1d7a-4124-92ba-8eb726f6090e.png)

Time taken by routing step can be seen here:

![image](https://user-images.githubusercontent.com/39756072/225906219-a409f88f-2479-4513-8fcd-b093509dea6b.png)

Here is tmp directory of routing. in this routing guides can be seen.

![image](https://user-images.githubusercontent.com/39756072/225906278-94b42d18-435b-4694-9ff4-1b43b71fcf49.png)

Here is image of routing guides.

![image](https://user-images.githubusercontent.com/39756072/225906395-3e8b217e-ca63-4a75-b402-4c4b4ede4b1f.png)

SPEF is automatically generated along with routing.

![image](https://user-images.githubusercontent.com/39756072/225906446-b292a378-08ac-490e-bce1-0775b097a4b0.png)

The final netlist is created in synthesis directory.

![image](https://user-images.githubusercontent.com/39756072/225906544-e0808034-43bc-459e-aac4-b384180b725b.png)

Now we can run STA standalone on this final netlist. Make following changes to STA conf file, to change netlist and add spef. In timing file we can see that slacks are met.

![image](https://user-images.githubusercontent.com/39756072/225906657-741fb72a-a4de-49aa-b648-3cfd8579c4f9.png)

![image](https://user-images.githubusercontent.com/39756072/225906679-4e87dda5-90e4-4158-8114-32689511aff5.png)

![image](https://user-images.githubusercontent.com/39756072/225906694-190a4657-649a-4f5d-b74a-01d76c2db620.png)

***

***
