# Week 4 Synopsis

## Simulation of TCP Hybla over Dumbbell Topology
## Trial and error approach

### Approach 1
The following results are obtained over dumbbell topology with two nodes on either side of the routers with parameters set as shown.

* Bandwidth between node and router : 10 Mbps
* Bandwidth between router and router : 1 Mbps
* Delay between two routers : 50ms
* Delay between node A and router : 5ms
* Delay between node B and router : 5ms

Also during simulation ECN is disabled.
With enabling Prr the graphs obtained are shown below.

Using Linux and ns3 Stack, the congestion window and queue graphs are as follows.

### cwndA
[[https://github.com/siddeshlc8/cn-dce-tcp-hybla/blob/master/Results/2%20nodes/CwndA.png|alt=octocat]]
<br>
### cwndB 
[[https://github.com/siddeshlc8/cn-dce-tcp-hybla/blob/master/Results/2%20nodes/CwndB.png|alt=octocat]]
<br>

### Queue 
[[https://github.com/siddeshlc8/cn-dce-tcp-hybla/blob/master/Results/2%20nodes/Queue.png|alt=octocat]]
<br>

### Result:
The graphs seems to be overly deviating with the reduction of Bandwidth and increasing Delay between nodes.
Hence for TCP Hybla higher bandwidth is necessary.

### Approach 2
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

Using Linux and ns3 Stack, the congestion window and queue graphs are as follows.

### cwndA
[[https://github.com/siddeshlc8/cn-dce-tcp-hybla/blob/master/Results/cwnd/CwndA.png|alt=octocat]]
<br>
### cwndB 
[[https://github.com/siddeshlc8/cn-dce-tcp-hybla/blob/master/Results/cwnd/CwndB.png|alt=octocat]]
<br>
### cwndC 
[[https://github.com/siddeshlc8/cn-dce-tcp-hybla/blob/master/Results/cwnd/CwndC.png|alt=octocat]]
<br>
### cwndD 
[[https://github.com/siddeshlc8/cn-dce-tcp-hybla/blob/master/Results/cwnd/CwndD.png|alt=octocat]]
<br>
### cwndE 
[[https://github.com/siddeshlc8/cn-dce-tcp-hybla/blob/master/Results/cwnd/CwndE.png|alt=octocat]]
<br>
### Queue 
[[https://github.com/siddeshlc8/cn-dce-tcp-hybla/blob/master/Results/cwnd/Queue.png|alt=octocat]]
<br>


