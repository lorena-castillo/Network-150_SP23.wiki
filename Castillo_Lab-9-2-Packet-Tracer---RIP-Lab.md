Lab 9-2 Packet Tracer - RIP Lab
RIP version 2 in this lab we will configure a basic lab topology, enable RIPv2 on the routers and configure them to advertise their networks


Review basic router and switch configuration                  | Enable RIPv2 on a router.
Advertise networks using RIPv2.                               |Observe and inspect RIPv2 Packets


Routing Information Protocol (RIP-
 oldest distance-vector routing protocols, which uses the hop count as a routing metric
avoids routing loops by employing a limit on the number of hops permitted in a path from the source to a destination
The maximum number of hops permitted for RIP is 15
 infinite distance, in other words, the route is considered unreachable - such as hop #16 
To use RIPv2, you must use the ver 2 command in RIP Router Configuration Mode.


## LAB:
1. Configuring RIP involves 
Enabling it on the router
and, declaring which of the directly connected networks should be advertised


1. Here is the configuration for R2 in our example:
From "config" mode type:
router rip
This will now put you in "router config mode"
Then specify the version with
version 2
And then specify the networks directly connected to Router 2
network 192.168.30.0
network 10.10.20.0
Thats it!

1. Repeat Step 2 for R1 and R3
Make sure to update the network statements to specify the correct networks for those routers!

1. If it is working, all PC's should now be able to ping one another

1. Go to R2, exit "config" mode, and type "show ip route".  
You should see all of the networks in the table. Post Screenshot
1. Repeat Step 4 for R1 and R3.   Post Screenshots



## Inspect RIP Activity

* In Packet Tracer - switch to "Simulation Mode" (Stopwatch icon in Lower Left)

Under Event List Filters - Visible Event - Click Show All/None
	
Then click Edit Filters - and Select RIP

* Click the "Capture/Forward" button in the lower center of the screen repeatedly. You should see RIP packets traversing the network.
	
In the upper right Event List - find a packet for RIPv2 from R1 to R2

Click the colored "info" box to display the packet details.
Click the Inbound PDU Details tab
	
* Scroll down to RIP v2 section
Post Screenshot

Answer: Describe what is included in the packet details for the RIP v2 protocol section
> For the router v2 we have the # Metric , the address in which it will/has hoped . As well as having the network addresses + Subnet Mask . 

For the router v2 we have the # Metric , the address in which it will/has hoped . As well as having the network addresses + Subnet Mask . 
Repeat 5-8 for a RIP packet from R3 to R1
Post and Answer

Add Tech Journal Link:  Lab Doc --> https://docs.google.com/document/d/1JboVtnWeQTVTPjmaJtOEmevzxrgZBkVM4KLu8yopCTk/edit?usp=sharing

