# Middleware

This layer is responsible for distributing AXI stream kernels into multiple FPGAs and providing the bridging logic between them.
The user provides two files:
1. Logical File: List of all IP cores within cluster. Each instantiation is enumerated with a corresponding TDEST.
Any kernel (independent of device it is mapped to) can send a AXI stream packet to any other kernel within the cluster.
2. Map File: Indicates by TDEST the mapping of kernels to different devices. Furthermore it can specify the off-chip communication method (L2 Ethernet, TCP/IP). We can also specify any other communication bridges. An extra communication bridge transforms a normal AXI stream packet into a packet specific for a particular communication layer (e.g MPI). 

Galapagos automates the creation of bridges. Below is a figure of the bridges.
[[https://github.com/UofT-HPRC/galapagos/blob/master/fig/middleware_routers.png|alt=middleware_routers]]


These bridges work in several stages. 
1. Converts network packets into Galapagos compliant AXI stream packets. A Galapagos compliant AXI stream packet has a 16-bit TDEST field. This TDEST field is used by internal AXI stream routers to route packets between kernels within an indivdual node. The network header depends on the network protocol the user specifies to communicate between off-chip nodes. This can be specified in the Map File. Currently we provide both L2 Ethernet and TCP/IP support (UDP support to be added soon). 
This process is illustrated in the following figure:

[[https://github.com/UofT-HPRC/galapagos/blob/master/fig/middleware_bridge.png|alt=middleware_bridge]]

2. **Optional:** If the kernels are using a communication protocol (e.g HUMboldt MPI) to communicate on top AXI Stream then these packets need to be further updated. For example the HUMboldt MPI protocol uses an additional TUSER, TID field. This optional bridge can be specified in the Map File. This is done in a similar way as the above bridge. In order to remain compliant with our internal switches all protocols built on top of Galapagos needs to maintain the TDEST field. 

3. Now the packet is ready to be read by the router. The router has a local table (an example can be seen below), that is indexed by the TDEST of the packet. The table's contents are the network addresses of the network locations of the kernels. For example if kernel 2 is on the second FPGA then the network address will have the second FPGAs network address. The router can read this table and either route the packet to the local kernels (if the network addresses match) or route the packet to the network through the bridges. 
The routing table for the router is made automatically at compile time with the Galapagos Middleware.

[[https://github.com/UofT-HPRC/galapagos/blob/master/fig/middleware_routing_table.png|alt=middleware_routing_table]]



