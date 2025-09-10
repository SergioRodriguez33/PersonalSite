# Configuring A VLAN using ROAS, Access Ports, and Trunk Ports


## Lab Purpose

In this lab, I will demonstrate how to configure VLANs on Cisco Routers and Switches using access ports and trunk ports for inter-VLAN routing.

## Lab Setup

![VLAN Topology](../../images/VLANS_1/ss1.png)

I will separate this lab into 3 parts as follows:

1. Set up the connections from all PC's to use access ports on the switches they are connected to

2. Configure the connection between the two switches as a trunk connection and allow only the necessary VLANs

3. Configure the connection to the router using ROAS (Router on a Stick)


## TLDR:
This lab works by separating the broadcast domains into 3 separate VLANs. PCs that want to communicate with other PCs in different VLANs will have their traffic routed through the router. This helps reduce network congestion by reducing the amount of hosts on the netowrk that recieve broadcast frames, such as those in ARP requests. In an enterprise environment, this is crucial to network performance. 





## Setting Up Access Ports

![VLAN Topology](../../images/VLANS_1/ss2.png)

Here, I logged into SW1's terminal and configured 2 different VLANs in accordance with the network diagram shown at the start of this page. I did the same for SW2 by creating VLAN 20 and another set of connections for VLAN 10.

![VLAN Topology](../../images/VLANS_1/ss3.png)

## Setting Up Trunk Link

Next, I begin creating the trunk link between the switches. A trunk link is useful because it eliminates the need to use one physical interface for each connected between hosts. Here, if we used access ports, we would need 3 separate connections between the two switches. 

As an alternative, we set up both ends to be using a trunk link and configure the appropriate VLANs. On SW2, we set up the allowed VLANs to be 10 and 30. We exclude 20 because network traffic does not cross the trunk link tagged in VLAN 20.

## ROAS Setup - SW2 interface
![VLAN Topology](../../images/VLANS_1/ss4.png)

Finally, we must begin the ROAS setup by setting up the trunk port in SW2. This trunk port connects to a physical interface on a router that will have virtual sub-interfaces, each of which is assocaiated with a corresponding trunk connection on the switch

In the screenshot above, I created VLAN 30 so that I could then allow traffic from VLANs 10,20, and 30 to pass through this connection. 

I went ahead and allowed all 3 VLANs to pass through the G0/2 interface of SW2, which is behaving as the trunk connection to the router:

![VLAN Topology](../../images/VLANS_1/ss5.png)

Finally, I need to create the sub-interfaces on the router. They will be 0.10, 0.20, and 0.30 and be assigned the last usable IP addresses of the subnets they belong to. 

## ROAS Setup - Router Interface

Lastly, I went into the router's interface and created 3 sub-interfaces that will act as the default gateways of the pc's in the corresponding VLANs. 

So, if a PC in VLAN 10 wants to talk to a PC in VLAN 30, its traffic will be routed to the g0/0.10 sub=interface with the dot1q tag in vlan10, and out of the g0/0.30 sub-interface with the dot1q tag of vlan 30. The configuration is shown below

![VLAN Topology](../../images/VLANS_1/ss6.png)

