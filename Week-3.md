# Week 3 Synopsis
## Creating Dumbbell Topology

The traffic description is done via standard input. Each line represents one flow and the dumbbell will be created such that it has as many clients on each side as there are flows. Each flow will originate from a unique node N on the left side of the dumbbell and reach node N on the right side of the dumbbell.

![Dumbbell Topology](https://www.researchgate.net/profile/Meriel_Huggard/publication/2874411/figure/fig1/AS:341777484664861@1458497510737/Dumbbell-Topology.png)

The topology for simulation is as follows. Its time to create nodes and router as per configuration.
The toplology designed consists of 2 intermediate routers connected via a point to point link and 5 nodes on either side of the routers.

We use DCE to run both kernel version of TCP Hybla and ns3 version of TCP hybla and generate graphs of Congestion window of end nodes and Queue of intermediate routers. 

## Simulation of TCP Hybla over Dumbbell Topology
### Linux
Using Linux Stack, the congestion window and queue graphs are as follows.

### ns3
Using ns3 stack, the congestion window and queue graphs are as shown below.





