# Middleware

This layer is responsible for distributing AXI stream kernels into multiple FPGAs and providing the bridging logic between them.
The user provides two files:
1. Logical File: List of all IP cores within cluster. Each instantiation is enumerated with a corresponding TDEST.
Any kernel (independent of device it is mapped to) can send a AXI stream packet to any other kernel within the cluster.
2. Mapping File: Indicates by TDEST the mapping of kernels to different devices. Furthermore it can specify the off-chip communication method (L2 Ethernet, TCP/IP). We can also specify any other communication bridges. An extra communication bridge transforms a normal AXI stream packet into a packet specific for a particular communication layer (e.g MPI). 

Galapagos automates the creation of bridges. Below is a figure of the bridges.
[[https://github.com/UofT-HPRC/galapagos/blob/master/fig/middleware_routers.png|alt=middleware_routers]]


These bridges work in several stages. 
1. Converts network packets into AXI stream packets.

