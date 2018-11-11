# Week 6 Synopsis

## Simulation of TCP Hybla over Dumbbell Topology
## Trial and error approach

### Approach 5

The following results are obtained over dumbbell topology with five nodes on either side of the routers with parameters set as shown and running the simulation for 100s.

* Bandwidth between node and router : 150 Mbps
* Bandwidth between router and router : 150 Mbps
* Delay between two routers : 0.00075ms
* Delay between node A and router : 0.00025ms
* Delay between node B and router : 0.00010ms
* Delay between node C and router : 0.00005ms
* Delay between node D and router : 0.00025ms
* Delay between node E and router : 0.00005ms
* Initial congestion window size : nil

This time the initial congestion window is allowed to calculate on its own by TCP Hybla and some necessary constraints are changed in the source code of ns3 version of TCP hybla.
Building dce again after changes in source code the following results are obtained.

Also during simulation ECN is disabled.
With enabling Prr the graphs obtained are shown below.

### cwndA
[[https://github.com/siddeshlc8/cn-dce-tcp-hybla/blob/master/Results/100%20sec/CwndA.png|alt=octocat]]
<br>
### cwndB 
[[https://github.com/siddeshlc8/cn-dce-tcp-hybla/blob/master/Results/100%20sec/CwndB.png|alt=octocat]]
<br>
### cwndC 
[[https://github.com/siddeshlc8/cn-dce-tcp-hybla/blob/master/Results/100%20sec/CwndC.png|alt=octocat]]
<br>
### cwndD 
[[https://github.com/siddeshlc8/cn-dce-tcp-hybla/blob/master/Results/100%20sec/CwndD.png|alt=octocat]]
<br>
### cwndE 
[[https://github.com/siddeshlc8/cn-dce-tcp-hybla/blob/master/Results/100%20sec/CwndE.png|alt=octocat]]
<br>
### Queue 
[[https://github.com/siddeshlc8/cn-dce-tcp-hybla/blob/master/Results/100%20sec/Queue.png|alt=octocat]]
<br>


