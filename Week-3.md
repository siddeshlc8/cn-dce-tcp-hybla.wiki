# Week 3 Synopsis
## Creating Dumbbell Topology

The traffic description is done via standard input. Each line represents one flow and the dumbbell will be created such that it has as many clients on each side as there are flows. Each flow will originate from a unique node N on the left side of the dumbbell and reach node N on the right side of the dumbbell.

![Dumbbell Topology](https://www.researchgate.net/profile/Meriel_Huggard/publication/2874411/figure/fig1/AS:341777484664861@1458497510737/Dumbbell-Topology.png)

The topology for simulation is as follows. Its time to create nodes and router as per configuration.
The toplology designed consists of 2 intermediate routers connected via a point to point link and 5 nodes on either side of the routers.

We use DCE to run both kernel version of TCP Hybla and ns3 version of TCP hybla and generate graphs of Congestion window of end nodes and Queue of intermediate routers. 

## Simulation of TCP Hybla over Dumbbell Topology

The following results are obtained over dumbbell topology with five nodes on either side of the routers with parameters set as shown.
* Bandwidth between node and router : 150 Mbps
* Bandwidth between router and router : 150 Mbps
* Delay between two routers : 0.00075ms
* Delay between node A and router : 0.00025ms
* Delay between node B and router : 0.00010ms
* Delay between node C and router : 0.00005ms
* Delay between node D and router : 0.00025ms
* Delay between node E and router : 0.00005ms

Also during simulation ECN is disabled.
With enabling Prr the graphs obtained are shown below.
### Linux

Using Linux Stack, the congestion window and queue graphs are as follows.

### cwndA
[[https://github.com/siddeshlc8/cn-dce-tcp-hybla/blob/master/Results/images/CwndA.png|alt=octocat]]
<br>
### cwndB 
[[https://github.com/siddeshlc8/cn-dce-tcp-hybla/blob/master/Results/images/CwndB.png|alt=octocat]]
<br>
### cwndC 
[[https://github.com/siddeshlc8/cn-dce-tcp-hybla/blob/master/Results/images/CwndC.png|alt=octocat]]
<br>
### cwndD 
[[https://github.com/siddeshlc8/cn-dce-tcp-hybla/blob/master/Results/images/CwndD.png|alt=octocat]]
<br>
### cwndE 
[[https://github.com/siddeshlc8/cn-dce-tcp-hybla/blob/master/Results/images/CwndE.png|alt=octocat]]
<br>
### Queue 
[[https://github.com/siddeshlc8/cn-dce-tcp-hybla/blob/master/Results/images/Queue.png|alt=octocat]]
<br>

### ns3
Using ns3 stack, the congestion window and queue graphs are as shown below.

### cwndA
[[https://github.com/siddeshlc8/cn-dce-tcp-hybla/blob/master/Results/images/ns3/CwndA.png|alt=octocat]]
<br>
### cwndB 
[[https://github.com/siddeshlc8/cn-dce-tcp-hybla/blob/master/Results/images/ns3/CwndB.png|alt=octocat]]
<br>
### cwndC 
[[https://github.com/siddeshlc8/cn-dce-tcp-hybla/blob/master/Results/images/ns3/CwndC.png|alt=octocat]]
<br>
### cwndD 
[[https://github.com/siddeshlc8/cn-dce-tcp-hybla/blob/master/Results/images/ns3/CwndD.png|alt=octocat]]
<br>
### cwndE 
[[https://github.com/siddeshlc8/cn-dce-tcp-hybla/blob/master/Results/images/ns3/CwndE.png|alt=octocat]]
<br>
### Queue 
[[https://github.com/siddeshlc8/cn-dce-tcp-hybla/blob/master/Results/images/ns3/Queue.png|alt=octocat]]
<br>
